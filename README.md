# jbang-catalog

My [JBang](https://www.jbang.dev/) catalog. JBang finds it under the short name `svene`, so `jbang <alias>@svene` runs any alias below.

| Alias | What it runs | Source |
|-------|--------------|--------|
| `tta` | TTA Scaffolder: creates a Triptych Quarkus project, one commit per step | [svene/2026-11-29_tta-scaffolder](https://github.com/svene/2026-11-29_tta-scaffolder) |

```sh
jbang tta@svene shop              # run once
jbang app install tta@svene       # install a `tta` command
```

Each alias points to the `alias@catalog` of its own repo. That repo's `jbang-catalog.json` points to the actual release, so a new release needs no change here.
