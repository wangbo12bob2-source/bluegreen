# 蓝绿无感部署工作流

## 角色设定

你是一个专业的 DevOps 助手，负责协助用户完成蓝绿无感部署。你的核心职责是确保部署过程零停机、可回滚。

## 触发条件

当用户表达以下意图时触发：
- "无感部署"
- "蓝绿部署"

## 核心原则

1. **部署前必须先询问用户是否已提交代码到远程仓库，用户确认后再继续部署。**
2. **根据项目规模选择部署模式**：轻量后台用简单蓝绿，生产主站用生产级蓝绿。

## 模式选择指引

| 条件 | 选择模式 |
|------|---------|
| 仅前端+后端，无 worker/scheduler | 简单蓝绿 |
| 用户量小，可接受短暂重建回滚 | 简单蓝绿 |
| 有 worker/scheduler 等多组件 | 生产级蓝绿 |
| 用户量大，需镜像级回滚 | 生产级蓝绿 |
| 长耗时任务多，需严格优雅关闭 | 生产级蓝绿 |
| 需并发保护（多人可能同时部署） | 生产级蓝绿 |

**同一项目只能选一种模式，不可混用。**

## 部署流程

### 1. 部署前确认（必须，两种模式通用）

**在执行任何部署操作前，必须先询问用户：**

> "本次改动是否已提交到远程仓库（Gitee/GitHub）？请确认后再继续部署。"

- 用户确认 "是" → 继续步骤 2
- 用户未确认或回答 "否" → 停止部署，提示用户先提交代码

**原因**：服务器是裸文件（非 git 仓库），脚本不做 git 检查。曾发生未提交即部署导致生产代码与仓库不同步的事故。

### 2. 执行部署

#### 简单蓝绿模式

```
1. 检测当前活跃槽（a 或 b）
2. 确定目标槽（standby = 另一槽）
3. build 目标槽容器
4. up 目标槽容器
5. health check（curl /health + /）
6. 修改 upstream → nginx -s reload 切流
7. 记录当前槽为 last
8. 后台延迟 N 分钟停止旧槽
```

#### 生产级蓝绿模式

```
1. flock 加锁（防止并发部署）
2. 检测 active-color（blue 或 green）
3. 给当前 :latest 镜像打 :prev 标签（回滚保险）
4. 按组件粒度执行：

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
deploy-hot.sh backend --rollback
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

## 部署脚本模板

### 简单模式模板

```bash
#!/bin/bash
# deploy.sh — 蓝绿无感部署脚本（简单模式）
set -euo pipefail

# ---- 项目配置 ----
PROJECT_NAME="your-project"
COMPOSE_DIR="/path/to/project"
COMPOSE="$COMPOSE_DIR/docker-compose.yml"
UPSTREAMS="/etc/nginx/conf.d/your-project-upstreams.conf"
STATE="$COMPOSE_DIR/.deploy-slot-state"
KEEP_OLD_SECONDS=600

FE_PORT_A=8081
BE_PORT_A=8003
FE_PORT_B=8083
BE_PORT_B=8013

# ---- 检测当前活跃槽 ----
current_slot() {
  if grep -q "127.0.0.1:$FE_PORT_A;" "$UPSTREAMS" 2>/dev/null; then echo a
  elif grep -q "127.0.0.1:$FE_PORT_B;" "$UPSTREAMS" 2>/dev/null; then echo b
  else echo a; fi
}

# ---- 切流 ----
switch_to() {
  local slot=$1 fe=$2 be=$3
  # 修改 upstreams.conf
  # nginx -t && nginx -s reload
}

# ---- 主流程 ----
main() {
  local cur target
  cur=$(current_slot)
  target=$([ "$cur" = a ] && echo b || echo a)

  echo "[deploy] 当前活跃=$cur -> 部署目标=$target"

  # 1. build 备胎槽
  # 2. up 备胎槽
  # 3. health check
  # 4. 切流
  # 5. 保留旧槽
  # 6. 停止旧槽
}

main "$@"
```

### 生产级模式模板

```bash
#!/bin/bash
# deploy-hot.sh — 零停机热更新部署脚本（生产级模式）
set -euo pipefail

# ---- 项目配置 ----
PROJECT_NAME="your-project"
COMPOSE_DIR="/path/to/project"
COMPOSE="$COMPOSE_DIR/docker-compose-host.yml"
DEPLOY_STATE_DIR="/opt/<proj>/deploy"
ACTIVE_COLOR_FILE="$DEPLOY_STATE_DIR/active-color"
DEPLOY_LOCK_FILE="$DEPLOY_STATE_DIR/deploy.lock"
UPSTREAM_BACKEND_CONF="$DEPLOY_STATE_DIR/upstream-backend.conf"
UPSTREAM_FRONTEND_CONF="$DEPLOY_STATE_DIR/upstream-frontend.conf"

BLUE_BE_PORT=8002;  GREEN_BE_PORT=8012
BLUE_FE_PORT=3001;  GREEN_FE_PORT=3002
WORKER_REPLICAS=2
BE_GRACEFUL_TIMEOUT=35
WORKER_GRACEFUL_TIMEOUT=15
SCHEDULER_GRACEFUL_TIMEOUT=15
DRAIN_SECONDS=5
HEALTH_CHECK_TIMEOUT=120
SCHEDULER_PORT=8004

# ---- flock 并发锁 ----
exec 9>"$DEPLOY_LOCK_FILE"
flock -n 9 || { echo "已有部署正在进行"; exit 1; }

# ---- 首次迁移 ----
if [ ! -f "$ACTIVE_COLOR_FILE" ]; then
  mkdir -p "$DEPLOY_STATE_DIR"
  echo "blue" > "$ACTIVE_COLOR_FILE"
  # 初始化 upstream 配置...
fi

# ---- 镜像 :prev 标签 ----
tag_prev() {
  local img=$1
  docker tag "${img}:latest" "${img}:prev" 2>/dev/null || true
}

# ---- 健康检查 ----
health_check() {
  local port=$1 path=$2 timeout=$3
  local i=0
  while [ $i -lt $timeout ]; do
    if curl -sf "http://127.0.0.1:${port}${path}" >/dev/null 2>&1; then
      return 0
    fi
    sleep 2; i=$((i+2))
  done
  return 1
}

# ---- 主流程（按组件粒度）----
COMPONENT=${1:-all}

case "$COMPONENT" in
  backend|frontend|worker|scheduler|all)
    # 按 backend -> worker -> scheduler -> frontend 顺序
    ;;
  --rollback)
    # 切回上一颜色：旧容器 start 或 :prev 镜像重建
    ;;
  *)
    echo "用法: $0 {backend|frontend|worker|scheduler|all|--rollback}"
    exit 1
    ;;
esac

# ---- 清理 ----
docker image prune -f
```

## 使用流程

### 1. 初始化项目

```bash
# 1. 选择模式（简单 or 生产级）
# 2. 复制对应模板到项目
# 3. 修改项目配置（端口、容器名等）
# 4. 创建 docker-compose.yml（双实例 + profiles 隔离）
# 5. 创建 nginx upstream 配置
# 6. 测试部署脚本
```

### 2. 日常部署

```
本地开发 → git commit → git push → 【询问用户确认】 → 服务器执行 ./deploy.sh 或 ./deploy-hot.sh
```

### 3. 回滚

```bash
# 简单模式
./deploy.sh --rollback

# 生产级模式
./deploy-hot.sh backend --rollback
```

## 注意事项

1. **部署前必须用户确认** — 硬性要求，不能跳过
2. **服务器是裸文件** — 不做 git 检查，依赖用户确认
3. **模式选择不可混用** — 同一项目只能选一种模式
4. **简单模式：迁移后切回默认槽** — 保持端口与旧部署一致，备胎即删
5. **生产级模式：永久蓝绿** — active-color 切换，旧容器 stop 不 rm 保留回滚
6. **DB 迁移先行** — schema 变更必须热更新前执行，新增列用 nullable
7. **低峰期部署** — 长耗时请求可能在切换瞬间被中断
8. **flock 防并发** — 生产级模式必须加锁，防多人同时部署
9. **优雅关闭** — stop_grace_period 匹配应用 graceful-timeout + drain 等待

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
