# Bluegreen Deploy

> 通用蓝绿无感部署工作流，适用于任何 Docker + nginx 项目。

## 核心特性

- **零停机部署**：蓝绿双实例切换，用户无感知
- **自动健康检查**：切流前验证服务可用性
- **快速回滚**：保留旧槽 10 分钟，发现问题立即 rollback
- **端口保持一致**：迁移完成后切回默认槽，运维无困惑

## 快速开始

### 1. 复制模板到项目

```bash
git clone https://github.com/wangbo12bob2-source/bluegreen.git
cp bluegreen/bluegreen-deploy.md your-project/
```

### 2. 修改项目配置

编辑 `bluegreen-deploy.md`，填写你的项目参数：

| 配置项 | 说明 | 示例 |
|--------|------|------|
| `PROJECT_NAME` | 项目名称 | `zero-admin-system` |
| `FE_PORT_A` | 前端默认端口 | `8081` |
| `BE_PORT_A` | 后端默认端口 | `8003` |
| `FE_PORT_B` | 前端备胎端口 | `8083` |
| `BE_PORT_B` | 后端备胎端口 | `8013` |

### 3. 部署

```bash
# 部署前确认代码已提交到远程仓库
./deploy.sh

# 紧急回滚
./deploy.sh --rollback
```

## 架构图

```
用户 → nginx → upstream → 活跃槽（a 或 b）
                     ↓
              部署时：
              1. build 备胎槽
              2. up 备胎槽
              3. health check
              4. 修改 upstream → 切流
              5. 保留旧槽 10 分钟
              6. 停止旧槽
```

## 部署流程

### 1. 部署前确认（必须）

> "本次改动是否已提交到远程仓库（Gitee）？"

- 用户确认 → 继续部署
- 用户未确认 → 停止部署

### 2. 执行部署

```
1. 检测当前活跃槽（a 或 b）
2. 确定目标槽（standby = 另一槽）
3. build 目标槽容器
4. up 目标槽容器
5. health check（curl /health + /）
6. 修改 upstream → 切流
7. 记录当前槽为 last
8. 后台延迟 10 分钟停止旧槽
```

### 3. 迁移完成后切回原端口（重要）

**首次迁移或演练完成后，必须将流量切回默认槽（a 槽）。**

```
1. 确认当前活跃槽（可能是 b）
2. 手动切回 a 槽（修改 upstreams.conf → nginx -s reload）
3. 验证 a 槽服务正常
4. 停止并删除 b 槽容器（释放内存）
5. 初始化 .deploy-slot-state.last 文件
```

**为什么必须切回：**
- 保持默认端口与旧部署一致
- 避免运维人员困惑
- 容器名保持无后缀（与旧部署一致）

## 已落地项目

| 项目 | 状态 | 日期 |
|------|------|------|
| [zero-admin-system](https://gitee.com/wangbo12bob/zero-admin-system) | ✅ 已落地 | 2026-07-15 |
| qzwx-prod | ⏳ 待配置 | — |
| zcode | ⏳ 待配置 | — |

## 注意事项

1. **部署前必须用户确认** — 硬性要求，不能跳过
2. **服务器是裸文件** — 不做 git 检查，依赖用户确认
3. **切流后保留旧槽** — 默认 10 分钟，可快速 rollback
4. **容器命名规范** — 活跃槽不带后缀，备胎槽带 `-b` 后缀
5. **迁移完成后必须切回默认槽** — 保持端口一致
6. **备胎槽用完即删** — 不要长期运行，占用内存

## 扩展

- 支持多前端、多后端
- 支持 Kubernetes（用 Service + Deployment 替代 docker compose）
- 支持自定义健康检查逻辑

## License

MIT
