---
name: Bug report
about: The action fails to install solidcraft-cli, or installs the wrong one
title: ''
labels: bug
assignees: ''
---

**What went wrong**
A short description of the failure. Bugs in the SolidCraft app or `solidcraft-cli` itself belong on [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft/issues).

**Action**
- Ref: `paulvollmer/solidcraft-actions@v1` (or the commit SHA)
- `version` input: `latest` or the pin you set, for example `0.65.0`
- Custom `token`: yes / no (do not paste the token)

**Runner**
- `runs-on`: for example `ubuntu-latest` or `macos-latest`
- OS and arch from the log, if shown: Linux or macOS, X64 or ARM64

Supported runners are Linux x64, Linux ARM64, macOS x64, and macOS ARM64.

**Workflow**

```yaml
- uses: paulvollmer/solidcraft-actions@v1
  with:
    version: "0.65.0"
```

**Expected**
What the step should have done. Useful checks are the `version` and `bin` outputs, `solidcraft-cli` on `PATH`, and `solidcraft-cli --version`.

**Actual**
Paste the failing step log. Remove tokens and other secrets. Typical failures are an invalid version, a missing release asset, a checksum mismatch, more or fewer than one `solidcraft-cli` binary in the archive, or `--version` not matching the requested release.

**Anything else**
Link the workflow run if it is public.
