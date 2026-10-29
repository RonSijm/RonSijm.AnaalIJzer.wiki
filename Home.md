<!-- Generated from RonSijm.IJzer repository docs. Do not edit in the wiki; edit docs/ and let the publish-wiki workflow sync it. -->

# Documentation

The main repository README is generated from these files. Edit the topic docs first, then run:

```powershell
docs\build-readme.ps1
```

The GitHub wiki is generated from the same source notes by `.github/workflows/publish-wiki.yml` on pushes to `main`. To let that workflow publish successfully, enable the repository wiki, create the first wiki page once, and add a `WIKI_PUSH_TOKEN` repository secret with wiki write access.

This folder intentionally contains current product and tooling documentation only. Historical refactor plans and progress notes belong in the local `../work/` folder, which is intentionally ignored and excluded from the generated README and wiki.

## Main Topics

- [Introduction](introduction)
- [Setup](setup)
- [Configuration mental model](configuration-mental-model)
- [Configuration reference](configuration-index)
- [Diagnostics](diagnostics-index)
- [IJzer Forge TUI](tools-forge)
- [IJzer Gauge statistics](tools-gauge)
- [WPF graph editor component](components-wpf-graph-editor)
- [Visual Studio companion extension](components-visual-studio-addon)
- [Violation report](violation-report)
- [Architecture health](architecture-health)
- [Architecture documentation](architecture-documentation)

## Supporting Docs

- [Visual Studio companion manual acceptance checklist](visual-studio-companion-manual-acceptance)

