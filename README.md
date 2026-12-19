# Theme Starter

Halo 2.0 的基础主题开发模板，包含了主题的基本目录结构。

主题开发文档可查阅：<https://docs.halo.run/developer-guide/theme/prepare>

## 使用 Docker Compose 启动 Halo

仓库内置 `docker-compose.yaml`，可快速拉起一个用于主题开发的 Halo 实例（H2 数据库，数据保存在 `workplace/`，已加入 `.gitignore`）。

```bash
docker compose up -d
```

首次启动后：

1. 打开 <http://localhost:8090>，完成管理员初始化。
2. 进入 Console → 主题 → 切换主题 → 「未安装」，安装 `theme-starter` 并启用。
3. 直接修改 `templates/` 下的模板与静态资源，刷新页面即可看到效果（compose 已通过 `SPRING_THYMELEAF_CACHE=false` 关闭 Thymeleaf 缓存）。

常用命令：

```bash
docker compose logs -f halo   # 查看 Halo 日志
docker compose down           # 停止并删除容器，保留 workplace/ 数据
```

彻底重置开发环境（会丢失站点内容，需要重新初始化）：

```bash
docker compose down
rm -rf workplace
```

注意事项：

- 如需修改端口，请同时调整 compose 中的 `ports` 和 `--halo.external-url`。
- 主题在容器内的目录名固定为 `theme-starter`，需与 `theme.yaml` 的 `metadata.name` 保持一致；重命名主题时也要同步修改 compose 的挂载目标。
- 该配置使用 H2 数据库，仅适合本地开发；生产环境请使用 PostgreSQL 等外部数据库。
