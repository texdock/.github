# TeXdock

**Containerized LaTeX, TeX Live, and ShareLaTeX infrastructure.**

TeXdock provides Docker images and deployment recipes for reproducible LaTeX document builds and self-hosted ShareLaTeX / Overleaf-style environments.

Our goal is simple:

> Make LaTeX deployment easier, cleaner, and more reproducible with Docker.

---

## Images

TeXdock maintains a small family of Docker images:

| Image                     | Purpose                                                          |
| ------------------------- | ---------------------------------------------------------------- |
| `texdock/texlive:2026.1`  | Standalone TeX Live image for LaTeX builds and CI                |
| `texdock/sharelatex-base` | Base layer for ShareLaTeX-related images                         |
| `texdock/sharelatex-web`  | Web application layer for ShareLaTeX / Overleaf-style deployment |
| `texdock/sharelatex`      | Standard ShareLaTeX deployment image                             |
| `texdock/sharelatex-full` | Full deployment image with a broader TeX Live environment        |

Images are intended to be available from Docker Hub and GitHub Container Registry.

---

## Main Repository

Deployment files, Dockerfiles, Compose examples, and documentation are maintained here:

```text
github.com/texdock/texdock-deploy
```

This repository is the main entry point for using TeXdock.

---

## Quick Start

Pull the standalone TeX Live image:

```bash
docker pull texdock/texlive:2026.1
```

Compile a LaTeX project:

```bash
docker run --rm \
  -v "$PWD:/work" \
  -w /work \
  texdock/texlive:2026.1 \
  latexmk -pdf main.tex
```

For ShareLaTeX / Overleaf-style deployment, use the deployment repository:

```bash
git clone https://github.com/texdock/texdock-deploy.git
cd texdock-deploy
```

---

## Project Scope

TeXdock focuses on:

* reproducible LaTeX builds
* containerized TeX Live environments
* ShareLaTeX / Overleaf-style self-hosting
* clear Docker image layering
* practical deployment documentation

TeXdock is not trying to be a new LaTeX distribution.
It packages and organizes existing LaTeX and ShareLaTeX infrastructure for easier deployment.

---

## Container Registries

Docker Hub:

```text
docker.io/texdock
```

GitHub Container Registry:

```text
ghcr.io/texdock
```

Example:

```bash
docker pull ghcr.io/texdock/texlive:2026.1
```

---

## Links

* Deployment repository: `github.com/texdock/texdock-deploy`
* Docker Hub namespace: `docker.io/texdock`
* GitHub Container Registry namespace: `ghcr.io/texdock`

---

## License

Please see the individual repository and image documentation for license details.
