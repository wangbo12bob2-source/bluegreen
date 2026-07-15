# bluegreen-deploy Skill

## 触发条件

当用户明确表达以下意图时触发：
- "无感部署"
- "蓝绿部署"

**不触发：** "部署"、"deploy"、"发布"、"上线" 等泛化词汇

## 执行流程

### 1. 部署前确认（必须）

**在执行任何部署操作前，必须先询问用户：**

> "本次改动是否已提交到远程仓库（Gitee）？请确认后再继续部署。"

- 用户确认 "是" → 继续步骤 2
- 用户未确认或回答 "否" → 停止部署，提示用户先提交代码

### 2. 执行部署

用户确认后，按项目配置执行蓝绿部署：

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

### 3. 迁移完成后切回原端口（重要）

**首次迁移或演练完成后，必须将流量切回默认槽（a 槽），保持端口与旧部署一致。**

```
1. 确认当前活跃槽（可能是 b）
2. 手动切回 a 槽（修改 upstreams.conf → nginx -s reload）
3. 验证 a 槽服务正常
4. 停止并删除 b 槽容器（释放内存）
5. 初始化 .deploy-slot-state.last 文件（记录上一活跃槽）
```

**为什么必须切回：**
- 保持默认端口（8081/8003）与旧部署一致
- 避免运维人员困惑（端口变了不知道）
- 容器名保持无后缀（zero-frontend / zero-backend）
- 备胎槽（b）仅在部署时临时启动

### 4. 部署后验证

- 检查容器状态
- 检查 nginx upstream 配置
- 验证服务可访问

## 项目配置

每个项目需要配置以下参数：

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

## 注意事项

1. **部署前必须用户确认** — 这是硬性要求，不能跳过
2. **服务器是裸文件** — 不做 git 检查，依赖用户确认
3. **切流后保留旧槽** — 默认 10 分钟，可快速 rollback
4. **容器命名规范** — 活跃槽不带后缀，备胎槽带 `-b` 后缀
5. **迁移完成后必须切回默认槽** — 保持端口与旧部署一致，避免运维困惑
6. **备胎槽用完即删** — 不要长期运行，占用内存

## 已落地项目

- **zero-admin-system** ✅（2026-07-15）
- qzwx-prod — 待配置
- zcode — 待配置

## 扩展

- 支持多前端、多后端
- 支持 Kubernetes（用 Service + Deployment 替代 docker compose）
- 支持自定义健康检查逻辑
