# TeXDock

**面向中文用户的容器化 LaTeX、TeX Live 与 ShareLaTeX 基础设施。**

TeXDock 提供公开的 Docker 镜像、Docker Compose 部署配置和镜像构建源码，用于：

* 构建可复现的 LaTeX 文档
* 运行独立的 TeX Live 环境
* 部署中文本地化的 ShareLaTeX / Overleaf Community Edition
* 自行构建和定制 ShareLaTeX、TeX Live 镜像

我们的目标很简单：

> 让 LaTeX 与 ShareLaTeX 的部署更加简单、清晰和可复现。

---

## 当前版本

| TeXDock 版本 | 对应 ShareLaTeX 版本     | 状态   |
| ---------- | -------------------- | ---- |
| **v0.2**   | **ShareLaTeX 6.2.1** | 当前版本 |
| v0.1       | ShareLaTeX 5.5.8     | 历史版本 |

新部署建议使用 **TeXDock v0.2**。

---

## 快速选择

根据你的需求选择对应入口：

| 需求                              | 推荐入口                                                                                                       |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| 直接部署 ShareLaTeX                 | [`texdock-deploy`](https://github.com/texdock/texdock-deploy)                                              |
| 自行构建或修改镜像                       | [`texdock`](https://github.com/texdock/texdock)                                                            |
| 仅使用 TeX Live 编译 LaTeX           | `texdock/texlive`                                                                                          |
| 查看 Docker Hub 镜像                | [Docker Hub：texdock](https://hub.docker.com/repositories/texdock)                                          |
| 查看 GitHub Container Registry 镜像 | [GitHub Packages：texdock-deploy](https://github.com/texdock/texdock-deploy/pkgs/container/sharelatex-full) |

---

## 镜像列表

TeXDock 当前公开以下镜像：

| 镜像                        | 用途                                       |
| ------------------------- | ---------------------------------------- |
| `texdock/texlive`         | 独立 TeX Live 环境，适合 LaTeX 构建和 CI           |
| `texdock/sharelatex-base` | ShareLaTeX 镜像的基础层                        |
| `texdock/sharelatex`      | 标准 ShareLaTeX 应用镜像                       |
| `texdock/sharelatex-web`  | ShareLaTeX Web 应用层，用于分离式或 Sandbox 部署     |
| `texdock/sharelatex-full` | 包含完整 TeX Live 环境的 ShareLaTeX 镜像，推荐用于常规部署 |

对于大多数用户：

* 部署 ShareLaTeX 时，建议使用 `sharelatex-full`
* 单独编译 LaTeX 文档时，建议使用 `texlive`
* `sharelatex-base`、`sharelatex` 和 `sharelatex-web` 主要用于镜像分层、自行构建和高级部署

---

## 镜像仓库

所有 TeXDock 镜像同时发布到：

* Docker Hub
* GitHub Container Registry

### Docker Hub

镜像命名格式：

```text
docker.io/texdock/<image>:<tag>
```

Docker 命令默认使用 Docker Hub，因此可以省略 `docker.io/`：

```text
texdock/<image>:<tag>
```

Docker Hub 命名空间：

```text
https://hub.docker.com/repositories/texdock
```

各镜像页面：

* [`texdock/texlive`](https://hub.docker.com/r/texdock/texlive)
* [`texdock/sharelatex-base`](https://hub.docker.com/r/texdock/sharelatex-base)
* [`texdock/sharelatex`](https://hub.docker.com/r/texdock/sharelatex)
* [`texdock/sharelatex-web`](https://hub.docker.com/r/texdock/sharelatex-web)
* [`texdock/sharelatex-full`](https://hub.docker.com/r/texdock/sharelatex-full)

拉取示例：

```bash
docker pull texdock/sharelatex-full:latest
docker pull texdock/texlive:2026.1
```

### GitHub Container Registry

镜像命名格式：

```text
ghcr.io/texdock/<image>:<tag>
```

各镜像的 GitHub Package 页面：

* [`ghcr.io/texdock/texlive`](https://github.com/texdock/texdock-deploy/pkgs/container/texlive)
* [`ghcr.io/texdock/sharelatex-base`](https://github.com/texdock/texdock-deploy/pkgs/container/sharelatex-base)
* [`ghcr.io/texdock/sharelatex`](https://github.com/texdock/texdock-deploy/pkgs/container/sharelatex)
* [`ghcr.io/texdock/sharelatex-web`](https://github.com/texdock/texdock-deploy/pkgs/container/sharelatex-web)
* [`ghcr.io/texdock/sharelatex-full`](https://github.com/texdock/texdock-deploy/pkgs/container/sharelatex-full)

拉取示例：

```bash
docker pull ghcr.io/texdock/sharelatex-full:latest
docker pull ghcr.io/texdock/texlive:2026.1
```

具体可用标签请查看相应的 Docker Hub 或 GitHub Package 页面。

---

## 直接部署 ShareLaTeX

普通用户建议直接使用部署仓库：

```text
https://github.com/texdock/texdock-deploy
```

该仓库提供：

* Docker Compose 配置
* 环境变量示例
* 数据目录配置
* ShareLaTeX 完整镜像部署方案
* 中文部署文档

### 快速开始

```bash
git clone https://github.com/texdock/texdock-deploy.git
cd texdock-deploy/full

cp .env.example .env
```

编辑 `.env`，配置数据目录和其他部署参数：

```bash
nano .env
```

启动服务：

```bash
docker compose --env-file .env up -d
```

查看运行状态：

```bash
docker compose --env-file .env ps
```

查看日志：

```bash
docker compose --env-file .env logs -f
```

停止服务：

```bash
docker compose --env-file .env down
```

完整部署说明请查看：

```text
https://github.com/texdock/texdock-deploy
```

---

## 使用独立 TeX Live 镜像

TeXDock 提供独立的 TeX Live 镜像，可用于：

* 本地 LaTeX 构建
* CI/CD
* 自动化文档生成
* 隔离的 LaTeX 编译环境

### 从 Docker Hub 拉取

```bash
docker pull texdock/texlive:2026.1
```

### 从 GitHub Container Registry 拉取

```bash
docker pull ghcr.io/texdock/texlive:2026.1
```

### 编译 LaTeX 项目

在 LaTeX 项目目录中运行：

```bash
docker run --rm \
  -v "$PWD:/work" \
  -w /work \
  texdock/texlive:2026.1 \
  latexmk -pdf main.tex
```

使用 GitHub Container Registry 镜像：

```bash
docker run --rm \
  -v "$PWD:/work" \
  -w /work \
  ghcr.io/texdock/texlive:2026.1 \
  latexmk -pdf main.tex
```

生成的 PDF 和其他构建文件会保存在当前项目目录中。

---

## 自行构建镜像

需要修改源码、Dockerfile 或自行构建镜像时，请使用源码仓库：

```text
https://github.com/texdock/texdock
```

克隆源码：

```bash
git clone https://github.com/texdock/texdock.git
cd texdock
```

该仓库包含：

* TeXDock 源代码
* ShareLaTeX 相关修改
* Dockerfile
* 镜像分层结构
* TeX Live 镜像构建逻辑
* CJK 字体与字体兼容配置
* 完整镜像与 Sandbox 镜像构建方案
* 自定义构建文档

请根据源码仓库中的文档完成构建。

普通部署不需要克隆源码仓库，直接使用 `texdock-deploy` 即可。

---

## 两个仓库的职责

### `texdock/texdock-deploy`

面向部署用户，负责：

* Docker Compose 文件
* `.env.example`
* 部署目录结构
* 数据持久化配置
* 启动与维护说明

仓库地址：

```text
https://github.com/texdock/texdock-deploy
```

### `texdock/texdock`

面向开发者和镜像维护者，负责：

* 项目源码
* Dockerfile
* 镜像构建逻辑
* ShareLaTeX 修改
* TeX Live 集成
* 字体与本地化配置

仓库地址：

```text
https://github.com/texdock/texdock
```

---

## 项目范围

TeXDock 主要关注：

* 可复现的 LaTeX 构建
* 容器化 TeX Live 环境
* 中文本地化的 ShareLaTeX 自托管
* Overleaf Community Edition 容器部署
* 清晰的 Docker 镜像分层
* 实用的 Docker Compose 部署配置
* CJK 字体和中文文档兼容
* 面向中文用户的部署文档

TeXDock 并不是一个新的 LaTeX 发行版。

它基于现有的 TeX Live、ShareLaTeX 和 Overleaf Community Edition 基础设施，通过容器化、中文本地化和部署配置，使这些组件更容易安装、运行和维护。

---

## 项目链接

* GitHub 组织：https://github.com/texdock
* 部署仓库：https://github.com/texdock/texdock-deploy
* 源码与构建仓库：https://github.com/texdock/texdock
* Docker Hub：https://hub.docker.com/repositories/texdock
* GHCR — `sharelatex-full`：https://github.com/texdock/texdock-deploy/pkgs/container/sharelatex-full
* GHCR — `sharelatex`：https://github.com/texdock/texdock-deploy/pkgs/container/sharelatex
* GHCR — `sharelatex-base`：https://github.com/texdock/texdock-deploy/pkgs/container/sharelatex-base
* GHCR — `sharelatex-web`：https://github.com/texdock/texdock-deploy/pkgs/container/sharelatex-web
* GHCR — `texlive`：https://github.com/texdock/texdock-deploy/pkgs/container/texlive

---

## 许可证

TeXDock 基于 Overleaf Community Edition 开发。

具体许可证信息请查看各仓库中的 `LICENSE` 文件和镜像文档。

TeXDock 是非官方项目，与 Overleaf 官方没有隶属或授权关系。
