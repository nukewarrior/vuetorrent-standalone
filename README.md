<div align="center">
  <h1>VueTorrent Standalone</h1>
  <p>用 Docker 为现有的 qBittorrent 增加一个独立的 VueTorrent 访问端口，保留原生 WebUI。</p>
  <p><a href="#快速开始">快速开始</a> · <a href="#配置">配置</a> · <a href="#常见问题">常见问题</a> · <a href="https://hub.docker.com/r/nukecat/vuetorrent-standalone">Docker Hub</a> · <a href="README_en.md">English</a></p>
</div>

镜像包含 Nginx 和 [VueTorrent 官方发布包](https://github.com/VueTorrent/VueTorrent/releases)，需搭配已有的 qBittorrent 实例使用。两个界面管理同一组下载任务。

## 快速开始

先启用 qBittorrent WebUI，确认容器能访问它。假设 WebUI 地址为 `http://192.168.1.100:8080`，将下面的 `QB_HOST` 和 `QB_PORT` 换成你的实际值。

```bash
docker run -d \
  --name vuetorrent \
  --restart unless-stopped \
  -p 8888:80 \
  -e QB_HOST=http://192.168.1.100 \
  -e QB_PORT=8080 \
  nukecat/vuetorrent-standalone:latest
```

在 Docker 宿主机打开 <http://localhost:8888>。从其他设备访问时，把 `localhost` 换成宿主机的 IP 或域名。使用 qBittorrent 账号登录，确认任务列表与原生 WebUI 一致。

> **访问范围** 请只向可信网络开放管理端口。仅在宿主机访问时，将映射改为 `-p 127.0.0.1:8888:80`。

## 配置

两个环境变量都需要设置。[启动命令](Dockerfile)将它们拼成 `${QB_HOST}:${QB_PORT}`，写入 Nginx 配置。

| 变量 | 示例 | 填写规则 |
| --- | --- | --- |
| `QB_HOST` | `http://192.168.1.100` | 协议（HTTP 或 HTTPS）和主机名或 IP，省略端口、路径和末尾的斜杠 |
| `QB_PORT` | `8080` | 从容器访问 qBittorrent WebUI 时使用的端口 |

`8888` 是浏览器访问 VueTorrent 的端口。若该端口已被占用，只需修改 `-p 8888:80` 左侧的数字和浏览器地址，保持 `QB_PORT` 不变。

如果两个容器在同一个自定义 Docker 网络中，可以使用服务名。例如 qBittorrent 服务名为 `qbittorrent`、容器内 WebUI 监听 `8080` 时，填写 `QB_HOST=http://qbittorrent` 和 `QB_PORT=8080`。在默认桥接网络中，`localhost` 指向 VueTorrent 容器自身。

## 更新或修改配置

更新镜像时，先拉取新版本。拉取成功后，停止并移除示例中的 VueTorrent 容器，再用[快速开始](#快速开始)中的命令重新创建。保留你实际使用的端口、网络和环境变量。

```bash
docker pull nukecat/vuetorrent-standalone:latest &&
  docker stop vuetorrent &&
  docker rm vuetorrent
```

只修改环境变量时可跳过拉取步骤，重建时传入新值即可。单独执行 `docker restart` 会沿用原有环境变量。

如需固定版本，请在拉取和启动时都将 `latest` 换成 [Docker Hub 上已有的标签](https://hub.docker.com/r/nukecat/vuetorrent-standalone/tags)。上游版本 `v2.33.0` 对应的镜像标签写作 `2.33.0`。

## 请求转发与安全

- 浏览器通过 HTTP 访问容器的 `80` 端口。Nginx 从 `/vuetorrent/public/` 提供前端文件，将 `/api` 请求（包括登录和任务操作）转发给配置的 qBittorrent WebUI。
- [Nginx 模板](nginx.template)将每个 API 请求的请求体上限设为 `20M`。上传种子文件时，整个请求都计入该限制。
- 跨不可信网络访问时，请在外层反向代理或 Ingress 配置 HTTPS 和访问控制。`QB_HOST=https://...` 只影响 Nginx 到 qBittorrent 的连接，当前模板未启用上游证书验证。
- 容器启动时会将生成的 Nginx 配置输出到日志。请勿将凭据写入 `QB_HOST`，分享日志前请隐藏内部地址。

## 常见问题

### 页面能打开，但任务列表加载失败

静态页面由 Nginx 直接提供。先用 `docker logs vuetorrent` 检查生成的 `proxy_pass` 地址和上游连接错误，再核对容器网络、WebUI 监听端口和防火墙规则。

### 登录失败或 API 返回 401

先在原生 WebUI 验证账号和密码，再检查 qBittorrent 的 WebUI 域名、Host Header 校验、CSRF 保护和可信反向代理设置。镜像不会自动修改这些设置。

## 构建与发布

<details>
<summary>在本地构建镜像</summary>

在干净的仓库根目录执行以下命令。需要 Docker、curl、unzip 和 GitHub Releases 访问权限。

```bash
curl --fail --location --output vuetorrent.zip \
  https://github.com/VueTorrent/VueTorrent/releases/latest/download/vuetorrent.zip &&
  unzip -q vuetorrent.zip &&
  test -d vuetorrent/public &&
  docker build -t vuetorrent-standalone:local .
```

[Dockerfile](Dockerfile) 基于 `nginx:1.25`，直接复制解压后的 `vuetorrent/` 目录。验证时将快速开始命令末尾的镜像名换成 `vuetorrent-standalone:local`。

</details>

<details>
<summary>自动发布、多架构支持与手动回填</summary>

[GitHub Actions 工作流](.github/workflows/docker-release.yml) 每 6 小时检查一次最新的 VueTorrent Release。若 `vuetorrent.zip` 重试后仍未就绪，本次定时任务会跳过构建。Docker Hub 已有对应版本标签时，默认也会跳过。

手动运行时，`version` 可填 `v2.33.0` 或 `2.33.0`，留空使用最新版本。`force` 默认为 `false`，设为 `true` 可重新构建已有标签。

工作流使用 Buildx 发布 `linux/amd64` 和 `linux/arm64` 镜像。历史标签支持的架构请查看 Docker Hub 镜像清单。

> **回填前请注意** 每次成功推送都会同时更新版本标签和 `latest`。回填旧版本会让 `latest` 指向该旧版本。

</details>

## 许可证

本项目采用 [GNU GPL v3.0](LICENSE)。[VueTorrent](https://github.com/VueTorrent/VueTorrent) 和 [qBittorrent](https://github.com/qbittorrent/qBittorrent) 分别适用各自的许可证。
