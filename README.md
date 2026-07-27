# Bluegreen Deploy

通用 Docker + 宿主 Nginx 蓝绿部署工作流，适用于 QZWX 工作区的 `qzwx-prod`、`zero-admin-system`、`eduqzwx`、`zcode`。

## 核心规则

- **Nginx upstream 是流量真相源**：部署脚本必须从 upstream 配置判断当前活跃槽位；`.deploy-slot-state` 只作辅助记录。
- **物理端口只代表槽位，不代表稳定服务地址**：服务间调用必须走稳定内网入口，禁止把 `8003/8013`、`8002/8012` 等槽位端口写成长期依赖。
- **简单蓝绿允许 b 槽长期活跃**：不再要求部署或演练后切回 a 槽；只要 upstream 指向正确，a/b 都可以是当前生产槽。
- **生产级蓝绿按组件独立状态**：后端和前端可以分别处于 blue/green，不能共用一个 `active-color` 判断所有组件。
- **生产操作先确认**：改 `.env`、Nginx、容器重启/部署前，必须确认代码已 commit + push，并获得用户明确“可以改/执行”。

## 稳定内网入口

生产宿主机应增加仅监听 `127.0.0.1` 的稳定入口，模板见 [`qzwx-stable-internal-nginx.conf`](qzwx-stable-internal-nginx.conf)。

| 稳定入口 | upstream | 用途 |
|---|---|---|
| `127.0.0.1:18002` | `qzwx_backend` | zero-admin 调用 qzwx-prod |
| `127.0.0.1:18003` | `za_backend` | qzwx-prod 调用 zero-admin |
| `127.0.0.1:18005` | `edu_gateway` | edu-gateway 稳定访问入口 |
| `127.0.0.1:13010` | `edu_oct_engine` | edu-gateway 调用 OCT engine |
| `127.0.0.1:18000` | `zcode_backend` | edu-gateway 调用 zcode/ComfyUI |

## QZWX 端口表

| 项目 | 模式 | a/blue | b/green | 状态文件 |
|---|---|---|---|---|
| `qzwx-prod` backend | 生产级 | `8002` | `8012` | `/opt/qzwx-deploy/backend-active-color` |
| `qzwx-prod` frontend | 生产级 | `3001` | `3002` | `/opt/qzwx-deploy/frontend-active-color` |
| `zero-admin-system` backend/frontend | 简单 | `8003` / `8081` | `8013` / `8083` | `.deploy-slot-state` + `.last` |
| `eduqzwx` gateway/frontend/oct | 简单 | `8005` / `8082` / `3010` | `8006` / `8084` / `3011` | `.deploy-slot-state` + `.last` |
| `zcode` backend/frontend | 简单 | `8000` / `8008` | `8001` / `8009` | `.deploy-slot-state` + `.last` |

## 部署流程

### 简单蓝绿

1. 从 upstream 读取当前活跃槽 `a` 或 `b`。
2. 选择另一槽作为目标槽，构建并启动目标槽容器。
3. 健康检查目标槽后端和前端。
4. 备份 upstream，写入目标槽端口，执行 `nginx -t && nginx -s reload`。
5. 写入 `.deploy-slot-state.last=<旧槽>`，`.deploy-slot-state=<目标槽>`。
6. 旧槽保留 `KEEP_OLD_SECONDS` 后停止；延迟停止进程必须用项目内 PID 文件记录。

### 生产级蓝绿

1. 用 `flock` 防止并发部署。
2. 后端从 `upstream-backend.conf` 推导当前颜色，前端从 `upstream-frontend.conf` 推导当前颜色。
3. 构建并启动 inactive 颜色容器。
4. 健康检查通过后切 upstream 并 reload Nginx。
5. 分组件写入状态文件，旧容器 stop 但不 rm，保留回滚。
6. 切后验证稳定内网入口，不修改其他项目 `.env`，不重启其他项目容器。

## 回滚

- 简单模式：读取 `.deploy-slot-state.last`，启动上一槽并健康检查，通过后切回 upstream。
- 生产级模式：按组件回滚 backend 或 frontend，切回上一颜色或使用 `:prev` 镜像重建。

## 已落地项目

| 项目 | 模式 | 状态 | 日期 |
|---|---|---|---|
| [zero-admin-system](https://gitee.com/lilo-l/zero-admin-system) | 简单蓝绿 | 已落地 | 2026-07-15 |
| [qzwx-prod](https://gitee.com/lilo-l/qzwx-prod) | 生产级蓝绿 | 已落地 | 2026-07 |
| zcode | 简单蓝绿 | 已落地 | 2026-07 |
| eduqzwx | 简单蓝绿 | 已落地 | 2026-07 |

## 验证命令

```bash
bash -n bin/deploy-hot.sh
bash -n deploy/deploy-zero-admin.sh
bash -n deploy-edu.sh
bash -n deploy.sh

curl -sf http://127.0.0.1:18002/ready
curl -sf http://127.0.0.1:18003/health
curl -sf http://127.0.0.1:18005/health
curl -sf http://127.0.0.1:13010/openapi.json
curl -sf http://127.0.0.1:18000/health
```
