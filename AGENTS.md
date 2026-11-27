# Repository Guidelines & CI/CD Standards

## Public Repository CI/CD Management

1. **Trigger & Path Filtering**: Only non-runtime documentation (`README.md`, `LICENSE`, `.gitignore`) is excluded. Never blanket-exclude `.github/**`.
2. **Concurrency Control**: Concurrency groups with `cancel-in-progress: true` prevent multiple redundant CMake builds on rapid commits.
3. **Timeouts**: Jobs declare explicit timeouts (`timeout-minutes: 10`).