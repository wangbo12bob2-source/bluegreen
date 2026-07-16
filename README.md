# Bluegreen Deploy

> 通用蓝绿无感部署工作流，适用于任何 Docker + nginx 项目。支持两种模式：简单蓝绿（轻量后台）和生产级蓝绿（生产主站）。

## 核心特性

### 通用特性（两种模式共享）

- **零停机部署**：蓝绿双实例切换，用户无感知
- **自动健康检查**：切流前验证服务可用性
- **快速回滚**：保留旧实例，发现问题立即 rollback
- **部署前确认**：必须确认代码已提交远程仓库，防止生产与仓库不同步
- **单层 Nginx**：API 不经前端容器，宿主机 Nginx 直接代理，流量切换只需 upstream + reload
- **多站点同步**：共享 upstream 配置，一次 reload 切换所有站点
- **首次迁移**：自动检测并初始化蓝绿状态目录和配置

### 简单蓝绿模式特性

- **端口保持一致**：迁移完成后切回默认槽，运维无困惑
- **备胎即删**：旧槽保留 N 分钟后删除，释放内存
- **容器名无后缀**：活跃槽不带后缀，备胎槽带 `-b` 后缀

### 生产级蓝绿模式特性

- **flock 并发锁**：防止两个部署同时执行
- **`:prev` 镜像标签**：构建前保存旧镜像，支持镜像级回滚
- **三层回滚**：健康检查拦截 / `--rollback` 切回旧容器 / `:prev` 镜像重建
- **组件粒度更新**：支持 backend / frontend / worker / scheduler / all 参数
- **Worker 滚动更新**：逐个重建，依赖队列重试，保持 ≥1 在线
- **Scheduler 安全重启**：stop 旧 → start 新，端口唯一无需锁
- **优雅关闭**：`stop_grace_period` 匹配 graceful-timeout + drain 等待
- **DB 迁移顺序**：schema 变更必须热更新前执行，新增列用 nullable
- **镜像清理**：成功后 `docker image prune -f`，不动 `:prev`
- **profiles 隔离**：standby 服务 `profiles:["green"]` 默认不启
- **entrypoint 动态端口**：`LISTEN_PORT` env + sed 改 nginx listen
- **健康检查多样**：后端 /ready、前端 HTTP 200、worker docker logs

## 两种模式对比

| 特征 | 简单蓝绿 | 生产级蓝绿 |
|------|---------|-----------|
| 适用场景 | 轻量后台、内部系统 | 生产主站、用户量大 |
| 容器名 | 活跃槽无后缀 | 带颜色后缀（`_blue`/`_green`） |
| 端口 | 迁移后切回原端口 | active-color 永久蓝绿 |
| 备胎 | 用完即删 | stop 不 rm，保留回滚 |
| 回滚 | 旧槽 start | 三层（健康检查/旧容器/:prev 镜像） |
| 组件 | 前端+后端 | 前端+后端+worker+scheduler |
| 并发保护 | 无 | flock 文件锁 |
| 镜像管理 | 无 | `:prev` 标签 + prune |
| 优雅关闭 | 默认超时 | stop_grace_period + drain |
| DB 迁移 | 手动 | 强制热更新前执行 |

## 快速开始

### 1. 复制模板到项目

```bash
git clone https://github.com/wangbo12bob2-source/bluegreen.git
cp bluegreen/bluegreen-deploy.md your-project/
```

### 2. 选择模式并修改配置

编辑 `bluegreen-deploy.md`，选择模式并填写项目参数：

**简单模式配置：**

| 配置项 | 说明 | 示例 |
|--------|------|------|
| `PROJECT_NAME` | 项目名称 | `zero-admin-system` |
| `FE_PORT_A` | 前端默认端口 | `8081` |
| `BE_PORT_A` | 后端默认端口 | `8003` |
| `FE_PORT_B` | 前端备胎端口 | `8083` |
| `BE_PORT_B` | 后端备胎端口 | `8013` |
| `KEEP_OLD_SECONDS` | 旧槽保留时间 | `600` |

**生产级模式额外配置：**

| 配置项 | 说明 | 示例 |
|--------|------|------|
| `DEPLOY_STATE_DIR` | 部署状态目录 | `/opt/qzwx-deploy` |
| `WORKER_REPLICAS` | Worker 实例数 | `2` |
| `BE_GRACEFUL_TIMEOUT` | 后端优雅关闭超时 | `35` |
| `DRAIN_SECONDS` | 切流后排空等待 | `5` |
| `SCHEDULER_PORT` | Scheduler 端口 | `8004` |

### 3. 部署

```bash
# 部署前确认代码已提交到远程仓库
# 简单模式
./deploy.sh

# 生产级模式（组件粒度）
./deploy-hot.sh backend    # 仅更新后端
./deploy-hot.sh all        # 全量更新

# 紧急回滚
./deploy.sh --rollback
./deploy-hot.sh backend --rollback
```

## 架构图

### 简单模式

```
用户 → nginx → upstream → 活跃槽（a 或 b）
                     ↓
              部署时：
              1. build 备胎槽
              2. up 备胎槽
              3. health check
              4. 修改 upstream → 切流
              5. 保留旧槽 N 分钟
              6. 停止并删除旧槽
              7. 迁移完成后切回 a 槽
```

### 生产级模式

```
用户 → nginx → upstream → active-color（blue 或 green）
                     ↓
              部署时：
              1. flock 加锁
              2. :prev 镜像标签
              3. build standby 颜色
              4. up standby（alternate 端口）
              5. health check（/ready 或 HTTP 200）
              6. 修改 upstream → nginx -s reload（多站点同步）
              7. drain 5s
              8. docker stop 旧容器（stop 不 rm）
              9. 更新 active-color
              10. docker image prune -f
              11. 释放锁
```

## 部署流程

### 1. 部署前确认（必须，两种模式通用）

> "本次改动是否已提交到远程仓库（Gitee/GitHub）？"

- 用户确认 → 继续部署
- 用户未确认 → 停止部署

### 2. 执行部署

详见 [bluegreen-deploy.md](bluegreen-deploy.md) 中对应模式的流程。

### 3. 回滚

- **简单模式**：切回上一活跃槽，旧槽若仍在则 `docker start`
- **生产级模式**：三层回滚（健康检查拦截 / `--rollback` / `:prev` 镜像重建）

### 4. 简单模式特有：迁移后切回原端口

首次迁移完成后，必须切回默认槽（a 槽），保持端口与旧部署一致。

### 5. 部署后验证

- 检查容器状态
- 检查 nginx upstream 配置
- 验证服务可访问

## 已落地项目

| 项目 | 模式 | 状态 | 日期 |
|------|------|------|------|
| [zero-admin-system](https://gitee.com/wangbo12bob/zero-admin-system) | 简单蓝绿 | ✅ 已落地 | 2026-07-15 |
| [qzwx-prod](https://gitee.com/wangbo12bob/qzwx-prod) | 生产级蓝绿 | ⏳ 待配置 | — |
| zcode | 待定 | ⏳ 待配置 | — |

## 注意事项

1. **部署前必须用户确认** — 硬性要求，不能跳过
2. **服务器是裸文件** — 不做 git 检查，依赖用户确认
3. **模式选择不可混用** — 同一项目只能选一种模式
4. **简单模式：迁移后切回默认槽** — 保持端口一致，备胎即删
5. **生产级模式：永久蓝绿** — active-color 切换，旧容器 stop 不 rm
6. **DB 迁移先行** — schema 变更必须热更新前执行
7. **低峰期部署** — 长耗时请求可能在切换瞬间被中断

## 扩展

- 支持多前端、多后端
- 支持 Kubernetes（用 Service + Deployment 替代 docker compose）
- 支持自定义健康检查逻辑

## License

MIT
