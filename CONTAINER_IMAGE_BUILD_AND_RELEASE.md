# Container Image Build and Release Workflow

This workflow describes how to build, validate, tag, and publish a container image in a repeatable way.

## 1. Prepare the build context

- Keep the Dockerfile and required application files in a clearly defined context.
- Use `.dockerignore` to exclude version-control data, local caches, test output, credentials, and unrelated files.
- Review the context before building to ensure no secrets or unnecessary large files are included.
- Pin base-image versions and review updates before adopting them.

## 2. Build the image

Use a descriptive local tag during development:

```bash
docker build --pull -t example-app:dev .
```

For reproducible releases, record the source commit and use a unique immutable tag. Avoid relying on the mutable `latest` tag as the only release identifier.

## 3. Validate the image

Inspect image metadata and test the container locally:

```bash
docker image inspect example-app:dev
docker run --rm example-app:dev
```

For a long-running service, add the required port mapping and configuration in a controlled test environment. Verify:
- The process starts and remains healthy.
- The expected port is exposed by the application.
- The application runs as the intended non-root user.
- Logs are written to standard output and standard error.
- The image works within expected CPU and memory limits.
- Shutdown signals are handled cleanly.

## 4. Security checks

- Scan the image for known vulnerabilities.
- Review installed packages and remove unnecessary tools.
- Confirm no credentials, private keys, or sensitive configuration are embedded in image layers.
- Avoid privileged runtime settings and unnecessary capabilities.
- Use read-only filesystems where the application supports them.
- Keep build and registry credentials short-lived and least-privileged.

## 5. Tag and publish

Authenticate using the approved credential mechanism, then tag the tested image with the registry and immutable release identifier.

```bash
docker tag example-app:dev registry.example.com/team/example-app:1.0.0
docker push registry.example.com/team/example-app:1.0.0
```

The registry hostname and image name above are examples. Use the registry configured for the project. Record the resulting image digest and deploy by digest where practical.

## 6. Release traceability

Record:
- Source commit SHA.
- Base image and relevant dependency versions.
- Build tool version.
- Image tag and digest.
- Vulnerability scan summary.
- Test environment and validation outcome.

## 7. Cleanup

Remove temporary local images and build artifacts when no longer needed. Do not delete an image that is still referenced by a running environment or required for rollback.

A successful image build proves only that an image was produced. Release readiness also requires runtime checks, security review, traceability, and a tested deployment path.
