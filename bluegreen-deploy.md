# bluegreen-deploy Skill

## 触发与硬规则

当用户明确提出“蓝绿部署”“无感部署”“零停机热更新”时使用本流程。

执行任何生产部署、Nginx 修改、`.env` 修改或容器重启前，必须确认：

> 本次改动是否已提交并推送到远程仓库？是否可以执行生产变更？

未得到明确“可以改”或“执行”时，只能做只读排查和代码准备，不能改生产环境。

## 统一原则

- upstream 是流量真相源；脚本必须优先从 upstream 文件判断当前活跃槽。
- `.deploy-slot-state` 记录当前槽，`.deploy-slot-state.last` 记录上一槽，仅作辅助状态。
- 简单蓝绿允许 b 槽长期活跃；不要求部署后切回 a 槽。
- 物理槽位端口不能作为服务间稳定地址；服务间调用统一走 127.0.0.1 稳定内网入口。
- 延迟停止旧槽必须记录项目内 PID 文件，不能全局 `pgrep -f "sleep 600"`。

## 稳定内网入口

生产宿主机 Nginx 需安装 `qzwx-stable-internal-nginx.conf`，并确保仅监听 `127.0.0.1`。

| 入口 | 代理到 | 健康检查 |
|---|---|---|
| `http://127.0.0.1:18002` | `qzwx_backend` | `/ready` |
| `http://127.0.0.1:18003` | `za_backend` | `/health` |
| `http://127.0.0.1:18005` | `edu_gateway` | `/health` |
| `http://127.0.0.1:13010` | `edu_oct_engine` | `/openapi.json` |
| `http://127.0.0.1:18000` | `zcode_backend` | `/health` |

## 简单蓝绿模式

适用：`zero-admin-system`、`eduqzwx`、`zcode`。

流程：

1. `current_slot()` 从 upstream 读取当前槽。
2. 目标槽为另一槽。
3. 构建并启动目标槽。
4. 健康检查目标槽全部服务。
5. 写入 `.deploy-slot-state.last=<旧槽>`。
6. 备份 upstream，写入目标槽端口，`nginx -t` 通过后 reload。
7. 写入 `.deploy-slot-state=<目标槽>`。
8. 旧槽延迟停止，PID 写入 `.deploy-stop-old.pid`。

失败处理：

- 健康检查失败：停止目标槽，不切流。
- `nginx -t` 失败：恢复 upstream 备份，不 reload。
- 回滚：读取 `.deploy-slot-state.last`，启动上一槽，健康检查后切回。

## 生产级蓝绿模式

适用：`qzwx-prod`。

流程：

1. 使用 `flock` 防止并发部署。
2. backend 当前颜色从 `/opt/qzwx-deploy/upstream-backend.conf` 推导。
3. frontend 当前颜色从 `/opt/qzwx-deploy/upstream-frontend.conf` 推导。
4. 旧 `/opt/qzwx-deploy/active-color` 只作兼容 fallback，不再作为唯一状态。
5. backend 成功切流后写 `backend-active-color`；frontend 成功切流后写 `frontend-active-color`。
6. 切流后只验证稳定入口，不修改其他项目 `.env`，不重启其他项目容器。

## QZWX 生产端口

| 项目 | a/blue | b/green |
|---|---|---|
| qzwx backend | `8002` | `8012` |
| qzwx frontend | `3001` | `3002` |
| zero-admin backend/frontend | `8003` / `8081` | `8013` / `8083` |
| edu gateway/frontend/oct | `8005` / `8082` / `3010` | `8006` / `8084` / `3011` |
| zcode backend/frontend | `8000` / `8008` | `8001` / `8009` |

## 环境变量约定

```bash
# qzwx-prod
ADMIN_SERVICE_URL=http://127.0.0.1:18003

# zero-admin-system
QZWX_PROD_URL=http://127.0.0.1:18002

# eduqzwx / edu-gateway
OCT_URL=http://127.0.0.1:13010
ZCODE_BASE_URL=http://127.0.0.1:18000
```

## 验证

```bash
nginx -t
curl -sf http://127.0.0.1:18002/ready
curl -sf http://127.0.0.1:18003/health
curl -sf http://127.0.0.1:18005/health
curl -sf http://127.0.0.1:13010/openapi.json
curl -sf http://127.0.0.1:18000/health
```
