# .github

Org-wide defaults and shared automation for [woodleighschool](https://github.com/woodleighschool), based on [home-operations/.github](https://github.com/home-operations/.github).

## Composite Actions

| Action                                               | Purpose                                                       |
| ---------------------------------------------------- | ------------------------------------------------------------- |
| [`apple-notarize`](actions/apple-notarize)           | Notarizes and staples a signed macOS product                  |
| [`apple-pkg`](actions/apple-pkg)                     | Builds a signed macOS installer from a destination root       |
| [`renovate-regenerate`](actions/renovate-regenerate) | Regenerates files and pushes them from a separate signing job |

Each action has its own README, changelog and `<component>-v<version>` tag. Reference actions by commit SHA in calling repositories.

## Mise Tasks

mise caches the [shared tasks](mise) from `main`. Run `mise cache clear remote-git-tasks-cache` to fetch changes on the next run.

## Renovate

Repositories extend `local>woodleighschool/.github:renovate-config`, the preset in [`renovate-config.json`](renovate-config.json). Rules for a single repository belong in its own `.renovaterc.json5`.
