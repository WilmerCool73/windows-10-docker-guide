# Docker Desktop on Windows 10

A practical setup and verification guide for running Docker Desktop on Windows 10.

> **Support note:** Standard Windows 10 22H2 reached end of support on October 14, 2025. Docker supports Docker Desktop only on Windows versions still within Microsoft's servicing timeline. Before installing, check the lifecycle for your exact Windows edition (including any LTSC or ESU coverage) and the [current Docker Desktop requirements](https://docs.docker.com/desktop/setup/install/windows-install/). Do not assume an out-of-support Windows installation is supported.

## Requirements

For the WSL 2 backend on x86-64, Docker currently lists Windows 10 22H2 (build 19045), WSL 2.1.5 or later, hardware virtualization, and at least 8 GB of RAM. You also need a 64-bit processor with SLAT. Confirm current requirements in Docker's documentation before proceeding.

- Windows 10 Pro, Enterprise, or Education is needed for Windows containers. Windows Home supports Linux containers only.
- Linux containers with WSL 2 are the recommended starting point for most users.
- Windows containers require a supported edition and an all-users installation of Docker Desktop; they are not available with the per-user installation.
- Commercial use may require a paid Docker Desktop subscription. See [Docker's subscription terms](https://www.docker.com/pricing/).

## 1. Check Windows and virtualization

1. Press **Win + R**, run `winver`, and confirm your Windows version and build.
2. In Task Manager, open **Performance > CPU** and check that **Virtualization** is enabled. If it is disabled, enable Intel VT-x/AMD-V in your BIOS or UEFI settings.
3. Open PowerShell and check the installed WSL version:

   ```powershell
   wsl --version
   ```

If WSL is not installed, open PowerShell as Administrator and run:

```powershell
wsl --install
```

Restart Windows when prompted. Then update WSL and set version 2 as the default:

```powershell
wsl --update
wsl --set-default-version 2
```

If `wsl --install` is unavailable on your Windows build, follow Microsoft's [manual WSL installation instructions](https://learn.microsoft.com/windows/wsl/install-manual).

## 2. Install Docker Desktop

1. Download Docker Desktop from the [official Windows installation page](https://docs.docker.com/desktop/setup/install/windows-install/).
2. Run the installer and choose the **WSL 2** backend. For Linux containers, the recommended per-user installation is sufficient.
3. Start Docker Desktop and wait for it to report that the engine is running.
4. In Docker Desktop settings, confirm that the WSL 2 engine is enabled. If you use a Linux distribution, enable its integration under **Resources > WSL Integration**.

## 3. Verify the installation

Open PowerShell or Windows Terminal and run:

```powershell
docker --version
docker compose version
docker run --rm hello-world
```

The `hello-world` command downloads a small image, runs a container, and prints a confirmation message. If Docker cannot connect to the engine, start Docker Desktop and try again after it finishes initializing.

## Optional: run a web server

Run Nginx in the background and publish it on port 8080:

```powershell
docker run --detach --name docker-guide-nginx --publish 8080:80 nginx:alpine
```

Open <http://localhost:8080> in a browser. Stop and remove the container when finished:

```powershell
docker stop docker-guide-nginx
docker rm docker-guide-nginx
```

## Troubleshooting

- **WSL is outdated:** Run `wsl --update`, restart Windows, then restart Docker Desktop.
- **Virtualization error:** Enable hardware virtualization in BIOS/UEFI and verify it is enabled in Task Manager.
- **Docker engine is not running:** Start Docker Desktop and wait for initialization; check its Troubleshoot panel for diagnostics.
- **Port 8080 is already in use:** Replace the first `8080` in `--publish 8080:80` with another unused port, such as `8081`, then visit that port locally.
- **Need Windows containers:** Confirm your Windows edition, installation mode, and current Docker requirements. Switch container mode from Docker Desktop's tray menu only when your setup supports it.

## References

- [Docker Desktop installation for Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
- [Docker Desktop with WSL](https://docs.docker.com/desktop/features/wsl/)
- [Microsoft: Install WSL](https://learn.microsoft.com/windows/wsl/install)
- [Microsoft Windows lifecycle](https://learn.microsoft.com/lifecycle/products/windows-10-home-and-pro)
