# megalinter-training-config

Shared MegaLinter configuration for Patchwork repositories.

Add to a repository's `.mega-linter.yml`:

```yaml
EXTENDS:
  - https://raw.githubusercontent.com/nvuillam/megalinter-training-config/main/mega-linter-base.yml
```

## Plugins

### mega-linter-plugin-hackathon

Reports every `HACKATHON-TODO` line (file, line number, text) with `grep`. Enable it in a
repository's `.mega-linter.yml`:

```yaml
PLUGINS:
  - https://raw.githubusercontent.com/nvuillam/megalinter-training-config/main/mega-linter-plugin-hackathon/hackathon.megalinter-descriptor.yml
```
