# Repository Guidelines & CI/CD Standards

## CI/CD and GitHub Actions Resource Management

1. **Trigger & Path Filtering**: Changes to markdown, documentation (`docs/**`), and licenses must not trigger CMake build and test pipelines.
2. **Concurrency Control**: Concurrency groups with `cancel-in-progress: true` prevent multiple redundant CMake builds on rapid commits.
3. **Timeouts**: Jobs declare explicit timeouts (`timeout-minutes: 10`).