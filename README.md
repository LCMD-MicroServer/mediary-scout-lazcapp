# 巡影 · Mediary Scout LZC App

把 [fancydirty/mediary-scout](https://github.com/fancydirty/mediary-scout) 的 **Docker 部署**
（web + Postgres + PanSou）打包为懒猫微服 LPK v2 应用，并参考
[lazycat-contrib/2fauth-lzcapp](https://github.com/lazycat-contrib/2fauth-lzcapp)
实现基于镜像版本的上游自动更新。

## 目录

| 文件 | 说明 |
| --- | --- |
| `package.yml` | LPK v2 包元数据、权限与多语言信息 |
| `lzc-manifest.yml` | 应用子域名、反向代理与 web / postgres / pansou 三个服务 |
| `lzc-build.yml` | 正式构建配置（不含本地镜像构建，符合 lpk 索引规范） |
| `lzc-deploy-params.yml` | 部署参数（当前为空） |
| `icon.png` | 512x512 应用图标 |
| `.github/lazycat-action.yml` | 镜像版本来源与自动更新配置 |
| `.github/workflows/lazycat.yml` | 构建上游镜像 + 发布 LPK 的 GitHub Actions |

## 上游镜像从哪里来

上游 `fancydirty/mediary-scout` 只提供源码与 `Dockerfile`，没有发布容器镜像。
因此本仓库的 `.github/workflows/lazycat.yml` 会：

1. 通过 `git ls-remote` 找到上游最新的 `vYYYY.MM.DD` 发布 tag；
2. 用上游 `Dockerfile` 构建 `linux/amd64` 镜像；
3. 推送到 `ghcr.io/lcmd-microserver/mediary-scout:<version>`（同时更新 `latest`）；
4. 交给 `ca-x/lazycat-github-action` 以 **image 版本来源** 检查新 tag、镜像到懒猫源并发布 LPK。

也就是说：上游每次发布新 tag，下一次定时任务（或手动触发）就会自动构建新镜像并
发布新的 LPK 版本，无需手改 `package.yml`。

## 自动更新怎么工作

`.github/lazycat-action.yml` 中的关键配置与 2fauth 一致：

```yaml
update:
  version_source:
    type: image
    image: mediary-scout
images:
  - id: mediary-scout
    source: ghcr.io/lcmd-microserver/mediary-scout
    channel: stable
    sort: semver
    tag_regex: '^\d+\.\d+\.\d+$'
    delivery:
      mode: mirror
      require_digest_match: false
```

- `version_source.type: image`：从镜像 tag 探测新版本；
- `sort: semver` + `tag_regex`：只接受 `x.y.z` 形式，忽略 `latest`；
- `delivery.mode: mirror`：把运行时镜像引用写成 `ghcr.1ms.run/<repo>:<tag>`
  （GHCR 的国内加速镜像），LPK 内引用该地址；
- `require_digest_match: false`：定时任务走 `check` 流程。若为 `true`，会要求
  GitHub 托管 Runner 访问 `ghcr.1ms.run` 校验 digest，而该加速站在 Runner 上
  不稳定，会导致定时自动更新在 `Run LazyCat automation` 失败
  （`MIRROR_VERIFICATION_FAILED`）。版本 tag（`x.y.z`）不可变，关闭后 `check`
  只查询 `ghcr.io`，不再依赖 Runner 触达加速站。

`lzc-manifest.yml` 里 `web.image` 使用 `ghcr.1ms.run/...`，并在其上方保留
`# upstream: ghcr.io/...` 注释；Action 依靠该注释判断上游来源，避免每次 check
都当作“镜像地址变更”重新发布。不要把该注释删掉。

## 首次发布前

1. 推送仓库到 `LCMD-MicroServer/mediary-scout-lazcapp`；
2. 打开 Actions，手动运行一次 **Build Mediary Scout LPK**，生成首个 GHCR 镜像与 LPK；
3. 因为 `delivery.mode: mirror` 通过 `ghcr.1ms.run` 匿名拉取镜像，GHCR 包必须是公开的：
   - 首次构建后在 `ghcr.io/lcmd-microserver/mediary-scout` 的包设置里改为 **Public**；
   - 或把组织的默认包可见性设为 Public；
   - 也可配置一个带 `packages: write` 权限的 `GHCR_PAT` Secret，工作流会自动把包设为 Public。

## 本地构建

```bash
lzc-cli project build
```

需要可访问 `ghcr.io/lcmd-microserver/mediary-scout` 中对应 tag 的镜像。若只想先验证
清单与元数据，可执行：

```bash
lzc-cli project lint .
```

## 运行形态

- `web`：Next.js + 进程内 worker（即上游 Docker 镜像），监听 `3000`；
- `postgres`：`postgres:16-alpine`，数据在 `/lzcapp/var/postgres`；
- `pansou`：`ghcr.io/fish2018/pansou-web:latest`，内置 115/网盘源频道；
- `web` 的持久化数据在 `/lzcapp/var/data`。

应用使用自己的账号体系对外开放（`public_path`），首次打开按应用提示连接网盘、
配置 AI 模型即可。卸载应用会删除上述数据目录，请定期备份。

## 发布到私有商店（可选）

默认只发布 GitHub Release。要发布到私有商店，在 `.github/lazycat-action.yml` 中把
`stores.private.enabled` 改为 `true`，并在仓库 Secrets 配置：

- `APPSTORE_URL`
- `APPSTORE_TOKEN`
- `APP_ID`
- `PRIVATE_STORE_GROUP_CODES`

## 来源与协议

- 上游应用：[fancydirty/mediary-scout](https://github.com/fancydirty/mediary-scout)（0BSD）
- 打包参考：[lazycat-contrib/2fauth-lzcapp](https://github.com/lazycat-contrib/2fauth-lzcapp)
