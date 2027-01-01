# Container Runtime Hardening

Nested container workflows add operational complexity. Apply these controls to reduce the impact of a compromised process and to make builds more predictable.

## Image hygiene

- Start from a maintained, minimal base image that meets the application's runtime needs.
- Pin production base images to an explicit version; use digests when strict reproducibility is required.
- Install only required packages and remove package-manager caches in the same build stage.
- Use multi-stage builds to keep compilers and build tools out of the runtime image.
- Add a .dockerignore file to avoid sending local secrets, caches, and unrelated files to the build context.
- Scan images and update vulnerable dependencies as part of the release process.

## Runtime privileges

- Run the application as a non-root user whenever possible.
- Avoid privileged containers. Grant only the specific capabilities required.
- Do not mount the host Docker socket into an application container unless the trust implications are understood; access to it can effectively grant host-level control.
- Prefer read-only root filesystems when the application supports them.
- Drop unnecessary Linux capabilities and use the runtime's default seccomp profile or a stricter tested profile.

## Resource and process limits

- Set memory and CPU limits appropriate to the workload.
- Configure process and file-descriptor limits where supported.
- Use health checks to detect an unhealthy process, but ensure the check reflects application readiness.
- Forward logs to the platform's logging system instead of relying on data stored only inside a disposable container.

## Nested container considerations

- Prefer rootless or daemonless build approaches when they meet the use case.
- If a nested Docker daemon is required, isolate it from untrusted workloads and restrict access to its socket.
- Understand the difference between sharing the host daemon and running a separate daemon inside the container.
- Avoid broad host mounts; mount only the required workspace paths.
- Keep build credentials short-lived and scoped to the minimum permissions.

## Operational verification

Before release, verify that:
- The image starts with the intended non-root user.
- The application works with configured CPU and memory limits.
- No secrets are present in image layers or build logs.
- The container can pass its health check after startup.
- The application shuts down cleanly and handles termination signals.
- The image can be rebuilt from the documented inputs.

Security controls should be tested against the actual runtime and deployment platform; a Dockerfile setting alone does not guarantee host isolation.
