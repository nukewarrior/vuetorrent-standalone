<div align="center">
  <h1>VueTorrent Standalone</h1>
  <p>Run VueTorrent on a separate port with Docker and keep the built-in qBittorrent WebUI available.</p>
  <p><a href="#quick-start">Quick start</a> · <a href="#configuration">Configuration</a> · <a href="#troubleshooting">Troubleshooting</a> · <a href="https://hub.docker.com/r/nukecat/vuetorrent-standalone">Docker Hub</a> · <a href="README.md">中文</a></p>
</div>

The image bundles Nginx and an [official VueTorrent release](https://github.com/VueTorrent/VueTorrent/releases). You need an existing qBittorrent instance. Both interfaces manage the same torrents.

## Quick start

Enable the qBittorrent WebUI and make sure the container can reach it. This example assumes the WebUI is at `http://192.168.1.100:8080`. Adjust `QB_HOST` and `QB_PORT` to match your setup.

```bash
docker run -d \
  --name vuetorrent \
  --restart unless-stopped \
  -p 8888:80 \
  -e QB_HOST=http://192.168.1.100 \
  -e QB_PORT=8080 \
  nukecat/vuetorrent-standalone:latest
```

Open <http://localhost:8888> on the Docker host. From another device, replace `localhost` with the IP address or domain name of the Docker host. Sign in with your qBittorrent credentials and check that you see the same torrents as in the built-in WebUI.

> **Access control** — Restrict access to trusted networks. For access from the Docker host only, use `-p 127.0.0.1:8888:80`.

## Configuration

Both variables are required. The [startup command](Dockerfile) combines them into `${QB_HOST}:${QB_PORT}` and writes the result to the Nginx configuration.

| Variable | Example | What to enter |
| --- | --- | --- |
| `QB_HOST` | `http://192.168.1.100` | Scheme (HTTP or HTTPS) and hostname or IP address. Omit the port, path, and trailing slash. |
| `QB_PORT` | `8080` | Port the container uses to reach the qBittorrent WebUI. |

Your browser connects to VueTorrent on port `8888`. If that port is taken, change the number on the left of `-p 8888:80` and update the browser URL. Leave `QB_PORT` unchanged.

If both containers share a user-defined Docker network, you can use the service name. For example, if the service is named `qbittorrent` and its WebUI listens on port `8080` inside the container, set `QB_HOST=http://qbittorrent` and `QB_PORT=8080`. On the default bridge network, `localhost` refers to the VueTorrent container itself.

## Updating the image or changing settings

Pull the new image, then stop and remove the VueTorrent container from the example. Recreate it with the [quick start](#quick-start) command, keeping your port mappings, network settings, and environment variables.

```bash
docker pull nukecat/vuetorrent-standalone:latest &&
  docker stop vuetorrent &&
  docker rm vuetorrent
```

If you only need to change environment variables, skip the pull and recreate the container with the new values. Running `docker restart` alone keeps the original values.

To pin a version, replace `latest` in both the pull and run commands with a [tag available on Docker Hub](https://hub.docker.com/r/nukecat/vuetorrent-standalone/tags). For example, upstream release `v2.33.0` maps to image tag `2.33.0`.

## Request routing and security

- Browsers connect over HTTP on container port `80`. Nginx serves the frontend from `/vuetorrent/public/` and forwards `/api` requests, including sign-ins and torrent operations, to the configured qBittorrent WebUI.
- The [Nginx template](nginx.template) limits each API request body to `20M`. For torrent uploads, the limit applies to the entire request body, including form data.
- When accessing VueTorrent over an untrusted network, configure HTTPS and access controls on an external reverse proxy or Ingress. Setting `QB_HOST=https://...` affects only the connection from Nginx to qBittorrent. The template leaves upstream certificate verification disabled.
- The container prints the generated Nginx configuration to its logs at startup. Keep credentials out of `QB_HOST` and redact internal addresses before sharing logs.

## Troubleshooting

### The page loads but the torrent list does not

Nginx serves the page directly. Run `docker logs vuetorrent` to check the generated `proxy_pass` address and look for upstream connection errors. Then check container networking, the WebUI listening port, and firewall rules.

### Sign-in fails or the API returns 401

Verify your credentials in the built-in WebUI first. Then check the qBittorrent WebUI domain names, Host header validation, CSRF protection, and trusted reverse proxy settings. The image leaves these settings unchanged.

## Building and publishing

<details>
<summary>Build the image locally</summary>

Run these commands from the root of a clean checkout. You need Docker, curl, unzip, and access to GitHub Releases.

```bash
curl --fail --location --output vuetorrent.zip \
  https://github.com/VueTorrent/VueTorrent/releases/latest/download/vuetorrent.zip &&
  unzip -q vuetorrent.zip &&
  test -d vuetorrent/public &&
  docker build -t vuetorrent-standalone:local .
```

The [Dockerfile](Dockerfile) uses `nginx:1.25` and copies the extracted `vuetorrent/` directory into the image. To try it, replace the image name at the end of the quick start command with `vuetorrent-standalone:local`.

</details>

<details>
<summary>Automated publishing, supported architectures, and rebuilding older releases</summary>

The [GitHub Actions workflow](.github/workflows/docker-release.yml) checks for the latest VueTorrent release every six hours. If `vuetorrent.zip` is still unavailable after retries, the scheduled run skips the build. By default, the workflow also skips builds for version tags that already exist on Docker Hub.

For manual runs, set `version` to a release such as `v2.33.0` or `2.33.0`, or leave it blank for the latest release. Set `force` to `true` to rebuild an existing tag. It defaults to `false`.

The workflow uses Buildx to publish images for `linux/amd64` and `linux/arm64`. Check the image manifest on Docker Hub for architectures available on older tags.

> **Before publishing an older release** — Every successful push updates both the version tag and `latest`. Publishing an older release moves `latest` to that release.

</details>

## License

This project is licensed under the [GNU GPL v3.0](LICENSE). [VueTorrent](https://github.com/VueTorrent/VueTorrent) and [qBittorrent](https://github.com/qbittorrent/qBittorrent) are covered by their respective licenses.
