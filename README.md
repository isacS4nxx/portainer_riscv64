<<<<<<< HEAD
# Portainer CE — riscv64

Unofficial build of Portainer CE for RISC-V 64-bit architecture, maintained by [@isacS4nxx](https://github.com/isacS4nxx).

Tested and running on an **Orange Pi R2S** (Ky X60, 8 cores @ 1.6GHz, 2GB RAM) — the only known public Docker image of Portainer CE for `linux/riscv64`.

---

## Quick Start

```bash
docker run -d \
  --name portainer \
  --restart unless-stopped \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  isacndevops/portainer-riscv64:latest \
  --no-setup-token
```

Access at `http://<your-device-ip>:9000`

---

## About

The official Portainer project does not ship images for `riscv64`. This fork fills that gap with a fully automated build pipeline using GitHub Actions and QEMU cross-compilation.

The frontend is compiled with webpack in production mode and the backend is cross-compiled from Go — both targeting `linux/riscv64`. The result is pushed directly to Docker Hub on every update.

---

## Tested Hardware

| Device | SoC | RAM | OS |
|---|---|---|---|
| Orange Pi R2S | Ky X60 riscv64 @ 1.6GHz, 8 cores | 2GB | Linux riscv64 |

If you run this on other riscv64 hardware, open an issue and I'll add it to the list.

---

## Requirements

- Docker installed on your riscv64 device
- At least 512MB of free RAM

To install Docker on Debian/Ubuntu riscv64:

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

---

## Keeping Up to Date

This image tracks the upstream `develop` branch of [portainer/portainer](https://github.com/portainer/portainer). To update:

```bash
docker pull isacndevops/portainer-riscv64:latest
docker stop portainer && docker rm portainer
# Re-run the docker run command above
```
=======
<p align="center">
  <img title="portainer" src='https://github.com/portainer/portainer/blob/HEAD/app/assets/images/portainer-github-banner.png?raw=true' />
</p>

**Portainer Community Edition** is a free, lightweight container management UI for Docker, Swarm, Podman, Kubernetes, and ACI environments. It is provided as-is, at no cost, for the convenience of homelab operators, hobbyists, students, and anyone experimenting with containers on their own hardware.

**Portainer Business Edition** builds on the same open-source base and adds the features, hardening, and commercial support that production and enterprise environments require (RBAC, GitOps, edge management, audit, SSO, and more).

- [Find out more about Portainer Business Edition features](https://www.portainer.io/features)
- [Take3 – get 3 free nodes of Portainer Business for as long as you want them](https://www.portainer.io/take-3)
- [Get started with Portainer BE](https://www.portainer.io/get-started)

## Intended use

Portainer CE is designed for homelabs, learning environments, personal projects, and other non-production deployments. It is not intended for, or supported in, business, production, or any other environment where uptime, security posture, or data integrity matter.

It is provided without support, without warranty (express or implied), and without any commitment as to fitness for a particular purpose. There is no SLA, no guaranteed response to issues, and no roadmap commitment. If you run Portainer CE, you are choosing to self-support, and you should be comfortable reading source, filing your own issues, and troubleshooting on your own.

If you need Portainer in a production or business-critical context, or you want commercial support, use Portainer Business Edition.

## Latest version

Portainer CE is updated periodically, with no guarantees on cadence, and is provided as-is and without support. Business Edition releases will be more frequent than Community Edition.

[![latest version](https://img.shields.io/github/v/release/portainer/portainer?color=%2344cc11&label=Latest%20release&style=for-the-badge)](https://github.com/portainer/portainer/releases/latest)

## Getting started

- [Deploy Portainer](https://docs.portainer.io/start/install-ce)
- [Documentation](https://docs.portainer.io)
- [Contribute to the project](CONTRIBUTING.md)

## Getting help

Portainer CE has no official support channel.

You may find help from other users via GitHub Issues and the community Slack, but any assistance you receive there is voluntary, best-effort, and provided by other community members rather than by Portainer. It is not a substitute for commercial support.

- Issues: https://github.com/portainer/portainer/issues
- Community: [https://www.portainer.io/join-our-community](https://www.portainer.io/join-our-community)

If you need commercial support, guaranteed response, or you are running Portainer in a production or business-critical context, buy a supported version at [portainer.io](https://www.portainer.io/).

## Reporting bugs and contributing

- Want to report a bug or request a feature? Open [an issue](https://github.com/portainer/portainer/issues/new/choose). Please note that filing an issue does not create any obligation on the project to respond, triage, or fix it.
- Want to help build **_Portainer_**? Follow our [contribution guidelines](CONTRIBUTING.md) to build it locally and open a pull request.
>>>>>>> upstream/release/2.45

A weekly sync workflow runs automatically to pull upstream changes and trigger a new build when there are updates.

---

## Building Locally

<<<<<<< HEAD
If you want to build the image yourself:

```bash
git clone https://github.com/isacS4nxx/portainer_riscv64.git
cd portainer_riscv64

docker buildx create --use
docker buildx build \
  --platform linux/riscv64 \
  --file Dockerfile.riscv64 \
  --tag portainer-riscv64:local \
  --load \
  .
```

Requires Docker with buildx and QEMU support (`docker run --privileged --rm tonistiigi/binfmt --install all`).

---

## Upstream
=======
If you are a developer, and our code in this repo makes sense to you, we would love to hear from you. We are always on the hunt for good devs, either freelance or employed. Drop us a line at contribute@portainer.io with your details, or visit our [careers page](https://apply.workable.com/portainer/).
>>>>>>> upstream/release/2.45

This project is based on [portainer/portainer](https://github.com/portainer/portainer) and licensed under the same [zlib license](LICENSE).

All credit for the original software goes to the Portainer team.
