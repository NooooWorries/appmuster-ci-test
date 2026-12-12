# appmuster-ci-test

A test repository for App Muster's GitHub Actions builds. `pnpm github:test-repo`, run in the App Muster repository,
makes it from `examples/github-actions-test/`, and `pnpm test:github-live` dispatches its workflows. Nothing here builds
an app: each run prints its inputs, waits 90 to 150 seconds, then passes, or fails at Archive when `fail` is true.

| Workflow | Concurrency group | What it shows |
|---|---|---|
| `build.yml` | one per app and platform | the setup App Muster's docs ask for |
| `unsafe.yml` | one for the whole workflow | a newer run cancels the one waiting |

Runs use GitHub-hosted macOS runners, which are free for public repositories. No secrets are needed.

`.appmuster-ci-test` marks the repository as made from this template. Both commands refuse a repository without it.
