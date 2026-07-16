# bluegreen-deploy Skill

## 触发条件

当用户明确表达以下意图时触发：
- "无感部署"
- "蓝绿部署"

**不触发：** "部署"、"deploy"、"发布"、"上线" 等泛化词汇

---

## 两种模式

本 skill 支持两种蓝绿部署模式，根据项目规模和需求选择：

### 简单蓝绿模式

适合轻量后台系统（如 zero-admin-system）。

| 特征 | 说明 |
|------|------|
| 容器名 | 活跃槽无后缀，备胎槽带 `-b` 后缀 |
| 端口 | 迁移后切回原端口（默认 a 槽），保持与旧部署一致 |
| 备胎 | 用完即删（释放内存） |
| 回滚 | 旧槽 stop 后保留 N 分钟，超时删除 |
| 组件 | 仅前端+后端，无 worker/scheduler |
| 优雅关闭 | 默认 docker stop 超时 |

**已落地**：zero-admin-system（2026-07-15）

### 生产级蓝绿模式

适合用户量大、多组件、需严格回滚的生产主站（如 qzwx-prod）。

| 特征 | 说明 |
|------|------|
| 容器名 | 带颜色后缀（`_blue`/`_green`），蓝绿期间同时存在 |
| 端口 | active-color 永久蓝绿（blue=默认端口, green=alternate 端口），不切回 |
| 备胎 | `docker stop` 不 `docker rm`，保留用于秒级回滚；下次部署时清理上上次 |
| 回滚 | 三层：健康检查拦截 / `--rollback` 切回旧容器 / `:prev` 镜像重建 |
| 组件 | backend + frontend + worker + scheduler，支持组件粒度更新 |
| 优雅关闭 | `stop_grace_period` 匹配应用 graceful-timeout + drain 等待 |
| 并发 | flock 文件锁防并发部署 |
| 镜像 | 构建前 `:prev` 标签 + 成功后 `docker image prune -f` |
| DB 迁移 | schema 变更必须热更新前执行，新增列用 nullable |

**待落地**：qzwx-prod

---

## 执行流程

### 1. 部署前确认（必须，两种模式通用）

**在执行任何部署操作前，必须先询问用户：**

> "本次改动是否已提交到远程仓库（Gitee/GitHub）？请确认后再继续部署。"

- 用户确认 "是" → 继续步骤 2
- 用户未确认或回答 "否" → 停止部署，提示用户先提交代码

**原因**：服务器是裸文件（非 git 仓库），脚本不做 git 检查。曾发生未提交即部署导致生产代码与仓库不同步的事故。

### 2. 执行部署

#### 简单模式流程

```
1. 检测当前活跃槽（a 或 b）
2. 确定目标槽（standby = 另一槽）
3. build 目标槽容器
4. up 目标槽容器
5. health check（curl /health + /）
6. 修改 upstream → 切流
7. 记录当前槽为 last
8. 后台延迟 N 分钟停止旧槽
```

#### 生产级模式流程

```
1. flock 加锁（防止并发部署）
2. 检测 active-color（blue 或 green）
3. 给当前 :latest 镜像打 :prev 标签（回滚保险）
4. 按组件粒度执行（backend/frontend/worker/scheduler/all）：

   backend:
     a. 构建新后端镜像
     b. 在 alternate 端口启动 standby 容器
     c. 轮询 /ready 健康检查（最多 120s）
     d. 健康检查失败 → 停止 standby，保持 active 不变，退出非 0
     e. 更新 upstream 配置 → nginx -s reload（多站点同步切换）
     f. drain 5s 等待旧连接排空
     g. docker stop -t <graceful_timeout> 旧容器（stop 不 rm）
     h. 更新 active-color 文件

   frontend:
     a. 构建新前端镜像
     b. LISTEN_PORT=<alternate_port> 启动 standby 容器
     c. 轮询 HTTP 200 健康检查（最多 60s）
     d. 同 backend 步骤 d-h

   worker（滚动更新）:
     a. 逐个 docker stop -t 15 旧 worker
     b. 重建并启动新 worker
     c. docker logs 等待就绪消息（或固定 sleep）
     d. 每次保持至少 1 个 worker 在线
     e. 依赖任务队列 retry_jobs 自动重试未完成任务

   scheduler（安全重启）:
     a. docker stop -t 15 旧 scheduler
     b. 启动新 scheduler（端口唯一，无需锁）

   all: 按 backend → worker → scheduler → frontend 顺序依次执行

5. 部署成功后 docker image prune -f 清理悬空镜像
6. 释放 flock 锁
```

### 3. 回滚

#### 简单模式

```bash
# 切回上一活跃槽
修改 upstreams.conf → nginx -s reload
# 旧槽若仍在（stop 未删），直接 docker start
```

#### 生产级模式

三层回滚机制：

| 层级 | 触发条件 | 操作 |
|------|---------|------|
| 第一层 | 新实例健康检查不过 | 自动中止，旧实例继续服务 |
| 第二层 | 已切流量但业务有 bug | `--rollback` 切回旧容器（stop 未 rm，秒级恢复） |
| 第三层 | 旧容器已清理 | 使用 `:prev` 镜像重建容器 |

```bash
# 一键回滚
deploy-hot.sh backend --rollback
# 脚本自动：读取 active-color → 切回上一颜色 → 旧容器 start 或 :prev 镜像重建
```

### 4. 简单模式特有：迁移完成后切回原端口

**首次迁移或演练完成后，必须将流量切回默认槽（a 槽），保持端口与旧部署一致。**

```
1. 确认当前活跃槽（可能是 b）
2. 手动切回 a 槽（修改 upstreams.conf → nginx -s reload）
3. 验证 a 槽服务正常
4. 停止并删除 b 槽容器（释放内存）
5. 初始化 .deploy-slot-state.last 文件（记录上一活跃槽）
```

**为什么必须切回：**
- 保持默认端口与旧部署一致
- 避免运维人员困惑（端口变了不知道）
- 容器名保持无后缀
- 备胎槽仅在部署时临时启动

### 5. 部署后验证（两种模式通用）

- 检查容器状态（`docker ps`）
- 检查 nginx upstream 配置指向正确端口
- 验证服务可访问（curl /health）
- 生产级模式额外检查：active-color 文件已更新、旧容器已 stop、无悬空镜像残留

---

## 项目配置

### 简单模式配置

| 配置项 | 说明 | zero-admin-system 示例 |
|--------|------|------------------------|
| `PROJECT_NAME` | 项目名称 | `zero-admin-system` |
| `COMPOSE_DIR` | docker compose 目录 | `/root/.trae-cn-server/trae-project/zero-admin-system` |
| `UPSTREAMS` | nginx upstream 配置路径 | `/etc/nginx/conf.d/zero-admin-upstreams.conf` |
| `FE_PORT_A` | 前端 a 槽端口 | `8081` |
| `BE_PORT_A` | 后端 a 槽端口 | `8003` |
| `FE_PORT_B` | 前端 b 槽端口 | `8083` |
| `BE_PORT_B` | 后端 b 槽端口 | `8013` |
| `FE_CONTAINER_A` | 前端 a 槽容器名 | `zero-frontend` |
| `BE_CONTAINER_A` | 后端 a 槽容器名 | `zero-backend` |
| `FE_CONTAINER_B` | 前端 b 槽容器名 | `zero-frontend-b` |
| `BE_CONTAINER_B` | 后端 b 槽容器名 | `zero-backend-b` |
| `HEALTH_PATH` | 健康检查路径 | `/health` |
| `KEEP_OLD_SECONDS` | 旧槽保留时间 | `600` |

### 生产级模式配置（在简单模式基础上新增）

| 配置项 | 说明 | qzwx-prod 示例 |
|--------|------|-----------------|
| `DEPLOY_STATE_DIR` | 部署状态目录 | `/opt/qzwx-deploy` |
| `ACTIVE_COLOR_FILE` | 活跃颜色文件 | `/opt/qzwx-deploy/active-color` |
| `DEPLOY_LOCK_FILE` | flock 锁文件 | `/opt/qzwx-deploy/deploy.lock` |
| `BLUE_BE_PORT` | Blue 后端端口 | `8002` |
| `GREEN_BE_PORT` | Green 后端端口 | `8012` |
| `BLUE_FE_PORT` | Blue 前端端口 | `3001` |
| `GREEN_FE_PORT` | Green 前端端口 | `3002` |
| `WORKER_REPLICAS` | Worker 实例数 | `2` |
| `BE_GRACEFUL_TIMEOUT` | 后端优雅关闭超时 | `35` |
| `WORKER_GRACEFUL_TIMEOUT` | Worker 优雅关闭超时 | `15` |
| `SCHEDULER_GRACEFUL_TIMEOUT` | Scheduler 优雅关闭超时 | `15` |
| `DRAIN_SECONDS` | 切流后排空等待 | `5` |
| `HEALTH_CHECK_TIMEOUT` | 健康检查超时 | `120` |
| `SCHEDULER_PORT` | Scheduler 端口 | `8004` |
| `UPSTREAM_BACKEND_CONF` | 后端 upstream 配置文件 | `/opt/qzwx-deploy/upstream-backend.conf` |
| `UPSTREAM_FRONTEND_CONF` | 前端 upstream 配置文件 | `/opt/qzwx-deploy/upstream-frontend.conf` |

---

## 关键特性详解

### flock 并发锁

部署脚本启动时获取 flock 文件锁，防止两个部署同时执行。第二个脚本检测到锁后立即退出并提示"已有部署正在进行"。

```
exec 9>/opt/<proj>/deploy.lock
flock -n 9 || { echo "已有部署正在进行"; exit 1; }
```

### `:prev` 镜像标签

构建新镜像前，先给当前 `:latest` 镜像打 `:prev` 标签。回滚时可用 `:prev` 镜像重建容器。`docker image prune -f` 不清理有标签的镜像。

### 组件粒度更新

支持 `backend`/`frontend`/`worker`/`scheduler`/`all` 五种参数，仅更新变更的组件，减少不必要重启。`all` 模式按 backend → worker → scheduler → frontend 依赖顺序执行。

### Worker 滚动更新

逐个停止并重建 Worker，每次保持至少 1 个在线。依赖任务队列的 `retry_jobs` 机制自动重试被中断的任务。Worker 无 HTTP 端口，通过 `docker logs` 轮询就绪消息判断。

### Scheduler 安全重启

Scheduler 端口唯一（如 8004），物理上无法双实例运行。stop 旧 → start 新，APScheduler 自动扫描恢复中断任务。

### 优雅关闭

- 后端：`stop_grace_period` 匹配 Gunicorn `--graceful-timeout` + 5s drain
- Worker：15s stop 超时，Arq SIGTERM 处理
- 切流后 drain 等待确保旧连接排空

### DB 迁移顺序

涉及 schema 变更时，init 脚本**必须**在热更新前执行。蓝绿切换期间新旧代码短暂共存，新增列必须使用 nullable 或默认值保证向后兼容。

### 镜像清理

每次成功部署后执行 `docker image prune -f` 清理悬空镜像。`:prev` 标签镜像不被清理。

### profiles 隔离

Green/standby 服务使用 `profiles: ["green"]` 隔离，`docker compose up` 默认不启动，仅部署脚本按需 `--profile green up`。

### entrypoint 动态端口

前端容器通过 `LISTEN_PORT` 环境变量 + entrypoint 脚本动态设置 Nginx listen 端口。Blue 实例用默认端口，Green 实例用 alternate 端口。

### 健康检查多样

| 组件 | 检查方式 | 超时 |
|------|---------|------|
| 后端 | `curl /ready`（alternate 端口） | 120s |
| 前端 | `curl /` HTTP 200（alternate 端口） | 60s |
| Worker | `docker logs` 等待就绪消息 | 10s/实例 |

### 多站点同步切换

多个站点共享同一 upstream 配置文件，一次 `nginx -s reload` 同时切换所有站点流量。

### 单层 Nginx

API 请求由宿主机 Nginx 直接代理到后端，不经过前端容器。所有流量切换只需在宿主机 Nginx 层操作 upstream + reload。

### 首次迁移

检测 active-color 文件不存在时自动初始化：创建状态目录、初始化 upstream 配置指向当前活跃实例、写入初始颜色。

---

## 注意事项

1. **部署前必须用户确认** — 硬性要求，不能跳过
2. **服务器是裸文件** — 不做 git 检查，依赖用户确认
3. **模式选择不可混用** — 同一项目只能选一种模式，不可折中（规则六：显式暴露冲突）
4. **简单模式：迁移后切回默认槽** — 保持端口与旧部署一致，备胎即删
5. **生产级模式：永久蓝绿** — active-color 切换，旧容器 stop 不 rm 保留回滚
6. **DB 迁移先行** — schema 变更必须热更新前执行
7. **低峰期部署** — 长耗时请求可能在切换瞬间被中断

## 已落地项目

| 项目 | 模式 | 状态 | 日期 |
|------|------|------|------|
| zero-admin-system | 简单蓝绿 | ✅ 已落地 | 2026-07-15 |
| qzwx-prod | 生产级蓝绿 | ⏳ 待配置 | — |
| zcode | 待定 | ⏳ 待配置 | — |

## 扩展

- 支持多前端、多后端
- 支持 Kubernetes（用 Service + Deployment 替代 docker compose）
- 支持自定义健康检查逻辑
