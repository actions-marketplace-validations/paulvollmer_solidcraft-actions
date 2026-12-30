---
name: Feature request
about: Suggest a change to how this action installs solidcraft-cli
title: ''
labels: enhancement
assignees: ''
---

**What should the action do?**
Describe the install, input, output, runner, or check you want. Features of the SolidCraft app or `solidcraft-cli` belong on [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft/issues).

**Why**
What you cannot do with the action today. Inputs today are `version` (default `latest`) and `token` (default `${{ github.token }}`). Outputs are `version` and `bin`. The step verifies `SHA256SUMS.txt`, requires exactly one `solidcraft-cli` binary, and checks `solidcraft-cli --version`.

**Example**

```yaml
- uses: paulvollmer/solidcraft-actions@v1
  with:
    version: "0.65.0"
```

**Alternatives**
Other ways you considered solving this, including doing the download in your own workflow.

**Scope**
Which of these it touches:

- [ ] `version` or `token` input
- [ ] `version` or `bin` output
- [ ] Checksum or archive check
- [ ] Another runner (Windows is not supported)
- [ ] Docs or examples
