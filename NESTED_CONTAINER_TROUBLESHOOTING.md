# Nested Container Troubleshooting Guide

Running Docker commands from inside a container introduces additional permissions, networking, and storage considerations. Choose the execution model deliberately.

## Common execution models

### Docker socket access

A container can use the host Docker daemon by mounting its Docker socket. This avoids running a second daemon, but access to the socket effectively grants powerful control over the host. Only use it for trusted workloads and tightly controlled users.

### Docker-in-Docker

A separate Docker daemon can run inside a container. This provides daemon isolation at the process level but usually requires privileged capabilities and additional storage/network configuration. Avoid privileged mode unless the environment specifically requires it and the risk is accepted.

## Diagnostic commands

Run these in the environment where the failure occurs:

```bash
docker version
docker info
docker ps -a
docker logs <container-name>
```

For a Linux host, inspect daemon service status with:

```bash
sudo systemctl status docker
```

## Symptom checklist

| Symptom | What to inspect |
| --- | --- |
| Cannot connect to daemon | Docker socket mount, daemon availability, and socket permissions |
| Permission denied | Effective user, group membership, and socket ownership |
| Image build is slow | Build context size, cache use, and storage performance |
| Container exits immediately | Container logs, entrypoint, and required environment variables |
| Port is unreachable | Published ports, host firewall, and application bind address |
| Data disappears | Whether persistent volumes are mounted at the expected path |

## Safer operating practices

- Prefer rootless Docker or a restricted build service when feasible.
- Do not expose the Docker daemon over an unauthenticated TCP endpoint.
- Avoid mounting the host root filesystem into build containers.
- Use named volumes for data that must survive container recreation.
- Pin base images to deliberate versions and scan images before deployment.
- Remove unused containers, images, and build cache only after confirming they are not needed.

## Verification after changes

After adjusting the configuration, rebuild the image, start a test container, inspect its logs, and verify the expected service from the host. Document the exact environment and command used so the issue can be reproduced.
