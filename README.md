# Linxira Packages

Signed `[linxira]` package repository for Linxira OS, served by GitHub Pages.
It hosts the first-party packages (Shelly, Calamares, the software catalog,
the transaction backend, and the desktop tools) together with detached
signatures, a signed pacman database, and a `SHA256SUMS` manifest, so Linxira
OS installations and ISO builds consume released artifacts reproducibly.

- Repository URLs:
  - `https://linxira-os.github.io/linxira-packages/x86_64`
  - `https://linxira-os.github.io/linxira-packages/aarch64`
- Signing key fingerprint: `E1A4155F457D1481CA85EE6BF9D157739534BC29`
  (signing subkey `D477286C296F1E1C35735E52B22DF3E636274191`)

## Using the repository

Install `linxira-keyring` first (it ships the signing key), then enable the
repository in `/etc/pacman.conf`:

```
[linxira]
Server = https://linxira-os.github.io/linxira-packages/$arch
SigLevel = Required DatabaseOptional
```

## Repository layout

- `x86_64/` and `aarch64/`: per-architecture pacman trees. Each contains
  `*.pkg.tar.zst` plus detached `.sig`, signed `linxira.db` / `linxira.files`
  (and `.tar.zst` variants), `linxira.gpg`, and `SHA256SUMS`.
- Both trees contain the same 21 non-Zeta packages: 17 `arch=('any')` packages
  share one artifact and 4 arch-specific packages (`calamares`,
  `linxira-bio-sdk`, `linxira-hwd-detector`, `shelly`) are built natively for
  x86_64 and aarch64.
- Zeta (`linxira-zeta*`) is x86_64-only and stays in its separate `zeta-repo`
  Release repository; it is not included in `aarch64/`.

## Publishing

`.github/workflows/pages.yml` deploys the repository to GitHub Pages on every
push to `main`. Release automation commits built packages and signatures to
this repository (`publish(sync)` commits) and the workflow publishes the tree
as-is; there is no separate build step on the Pages side. The upstream
`packages` workflow builds x86_64 and aarch64 artifacts, verifies the aarch64
repository database and dependency resolution with pacman, then updates both
architecture trees here.

## Fetching packages for ISO builds

`fetch-linxira-packages.sh` lives in
[`linxira-iso-direct`](https://github.com/Linxira-OS/linxira-iso-direct)
(`scripts/fetch-linxira-packages.sh`) and pulls the self-built package closure
from this repository, so `build-direct-iso.sh` runs reproducibly from released
artifacts instead of locally built `.pkg.tar.zst` files:

```bash
./scripts/fetch-linxira-packages.sh --output ./.linxira-packages
./build-direct-iso.sh \
  --shelly-package ./.linxira-packages/shelly-*.pkg.tar.zst \
  --calamares-package ./.linxira-packages/calamares-*.pkg.tar.zst
```

Usage: `fetch-linxira-packages.sh [--repo URL] [--arch x86_64] [--output DIR] [PKG...]`

- Default repository is this Pages URL (override with `--repo` or
  `LINXIRA_REPO_URL`; architecture via `--arch` or `LINXIRA_ARCH`).
- With no package arguments it fetches the full `build-direct-iso.sh` artifact
  set; named arguments fetch a subset.
- Each package is downloaded to `<name>.part` and verified against the
  repository database `%CSIZE%` and `%SHA256SUM%` before being moved into
  place, with retries, so a silently truncated download never pollutes a build.

---

## 简体中文

面向 Linxira OS 的签名 `[linxira]` 软件包仓库，由 GitHub Pages 托管。仓库保存
自研软件包（Shelly、Calamares、软件目录、事务后端与桌面工具），附带分离签名、
签名的 pacman 数据库与 `SHA256SUMS` 清单，使 Linxira OS 安装与 ISO 构建可以从
已发布产物可复现地获取。

- 仓库地址：
  - `https://linxira-os.github.io/linxira-packages/x86_64`
  - `https://linxira-os.github.io/linxira-packages/aarch64`
- 签名密钥指纹：`E1A4155F457D1481CA85EE6BF9D157739534BC29`
  （签名子钥 `D477286C296F1E1C35735E52B22DF3E636274191`）

## 使用本仓库

先安装 `linxira-keyring`（随包分发签名密钥），然后在 `/etc/pacman.conf` 中启用：

```
[linxira]
Server = https://linxira-os.github.io/linxira-packages/$arch
SigLevel = Required DatabaseOptional
```

## 仓库结构

- `x86_64/` 与 `aarch64/`：按架构划分的 pacman 仓库树。每个目录包含
  `*.pkg.tar.zst` 与分离签名 `.sig`、签名的 `linxira.db` / `linxira.files`
  （及其 `.tar.zst`）、`linxira.gpg` 和 `SHA256SUMS`。
- 两棵树都覆盖同样的 21 个非 Zeta 软件包：17 个 `arch=('any')` 包共享同一产物，
  4 个架构相关包（`calamares`、`linxira-bio-sdk`、`linxira-hwd-detector`、`shelly`）
  分别在 x86_64 与 aarch64 原生构建。
- Zeta（`linxira-zeta*`）仅提供 x86_64，仍在独立的 `zeta-repo` Release 仓库，
  不进入 `aarch64/`。

## 发布方式

`.github/workflows/pages.yml` 在每次推送到 `main` 时把仓库部署到 GitHub Pages。
发布自动化会把构建好的软件包与签名提交进本仓库（`publish(sync)` 提交），工作流
按原样发布整个目录树；Pages 侧没有独立构建步骤。上游 `packages` 工作流先构建
x86_64 与 aarch64 产物、用 pacman 验证 aarch64 仓库数据库与依赖解析，再同步两个
架构目录。

## 为 ISO 构建获取软件包

`fetch-linxira-packages.sh` 位于
[`linxira-iso-direct`](https://github.com/Linxira-OS/linxira-iso-direct)
（`scripts/fetch-linxira-packages.sh`），从本仓库拉取自研包闭包，使
`build-direct-iso.sh` 可以从已发布产物可复现地构建，而不依赖本地构建的
`.pkg.tar.zst`：

```bash
./scripts/fetch-linxira-packages.sh --output ./.linxira-packages
./build-direct-iso.sh \
  --shelly-package ./.linxira-packages/shelly-*.pkg.tar.zst \
  --calamares-package ./.linxira-packages/calamares-*.pkg.tar.zst
```

用法：`fetch-linxira-packages.sh [--repo URL] [--arch x86_64] [--output DIR] [PKG...]`

- 默认仓库即本 Pages 地址（可用 `--repo` 或 `LINXIRA_REPO_URL` 覆盖；架构用
  `--arch` 或 `LINXIRA_ARCH`）。
- 不带包名参数时拉取完整的 `build-direct-iso.sh` 产物集合；给定包名则只拉取子集。
- 每个包先下载为 `<name>.part`，对照仓库数据库中的 `%CSIZE%` 与 `%SHA256SUM%`
  校验通过后才移动到位，并带重试，因此静默截断的下载不会污染构建。

## License

本仓库分发二进制包，源码提供见 [`SOURCE-OFFER`](SOURCE-OFFER)，
逐镜像声明见 [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md)。
