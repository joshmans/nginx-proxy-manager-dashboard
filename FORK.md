# NPM Dashboard

This fork is [Nginx Proxy Manager](https://github.com/NginxProxyManager/nginx-proxy-manager) plus an
optional **Traffic Statistics** feature: request, status-code, bandwidth, client IP/path/country and
per-host statistics on the dashboard, built from the access logs NPM already writes.
It is off by default, so with the switch off the image behaves like upstream.

Features and settings are described in [docs/src/traffic-stats/index.md](docs/src/traffic-stats/index.md).

This project is not affiliated with the Nginx Proxy Manager project.

## Is this the right one for you?

- **You want upstream's small footprint** and just a per-host report: use the official image and follow
  the GoAccess sidecar proposal, [#6120](https://github.com/NginxProxyManager/nginx-proxy-manager/pull/6120).
  It keeps the dashboard in a separate container, which is the approach the NPM maintainer asked for.
- **You want the dashboard built into NPM**, with local history, GeoIP countries, stream hosts and an
  optional InfluxDB feed: use this. It is off by default, but its code ships in the image either way
  (about 4,500 lines, one extra dependency and three small database tables).

I proposed this as a built-in feature upstream (#5974) and closed it in favour of the sidecar approach.
This fork carries on for people who want the built-in version.

## Install

The image is published to the GitHub Container Registry for `linux/amd64` and `linux/arm64`:

```
ghcr.io/joshmans/nginx-proxy-manager-dashboard:latest
```

Use it exactly as you would use `jc21/nginx-proxy-manager`, with the same ports, volumes and environment.

### Docker Compose

```yml
services:
  app:
    image: 'ghcr.io/joshmans/nginx-proxy-manager-dashboard:latest'
    restart: unless-stopped
    ports:
      - '80:80'
      - '81:81'
      - '443:443'
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

### Unraid

Edit the NPM container and set **Repository** to `ghcr.io/joshmans/nginx-proxy-manager-dashboard:latest`.
Keep the existing paths and ports. Updating from the Docker tab then pulls this fork.

### Switching from the official image

1. **Back up** your `data` and `letsencrypt` folders first.
2. Change the image to the one above and recreate the container.

The fork adds database tables, which are created on first start. That migration is one way: going back
to the official image afterwards is untested and may be refused, so keep the backup if you want to return.

## Turn it on

Open **Settings > Traffic Statistics** as an administrator and switch on **Collect traffic statistics**.
Existing logs are imported straight away. Client countries, exact status codes, retention and an
optional InfluxDB target are in the same tab.

## Updating

`latest` follows the newest release of this fork. Releases are tagged `<upstream version>-dash-<build date>`,
for example `2.17.1-dash-20261209`: the NPM version it is built on, then the day it was built.

**Staying in step with upstream:** a weekly workflow merges upstream's `v2` into this fork's `v2` when it
merges cleanly and the tests pass, and opens an issue when it doesn't. I rebase or merge by hand when
that happens, and I release a new image after each upstream release. Nothing here is rewritten under you:
This fork's `v2` only moves forward.

### Moving from the old image name

The image was called `nginx-proxy-manager-stats`. It is still published under that name, with the same
tags, during the move, but please switch to `nginx-proxy-manager-dashboard`.

## Building it yourself

```
cd frontend && yarn install && yarn locale-compile && yarn build && cd ..
docker build -f docker/Dockerfile -t npm-dashboard .
```
