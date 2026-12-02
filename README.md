# RSSHub for TerraMaster TOS

独立应用说明与部署配置。

- 上游：https://github.com/DIYgod/RSSHub
- Docker镜像：`diygod/rsshub:2026-12-01`
- 目标架构：`linux/amd64`、`linux/arm64`

```bash
docker compose up -d
```

容器端口 `1200` 映射到示例宿主端口 `35532`，数据持久化到 `./app-data:/data`。
