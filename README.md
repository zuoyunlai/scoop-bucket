# DayLens Scoop bucket

Scoop bucket for [DayLens (dsh-daylens)](https://github.com/zuoyunlai/dsh-daylens), a local-first Windows foreground-window activity tracker plugin for DeepSeek Harness.

## Install

```powershell
scoop bucket add zuoyunlai https://github.com/zuoyunlai/scoop-bucket
scoop install dsh-daylens
```

The manifest downloads the versioned portable zip from GitHub Releases and verifies its SHA256. After installing, register it with an existing DSH profile (quit DSH Desktop first):

```powershell
dsh plugin --profile desktop add (scoop prefix dsh-daylens)
```

Or install from npm: `dsh plugin add dsh-daylens@0.2.0`.

> This is an author-maintained bucket. The official `ScoopInstaller/Extras` bucket declined the manifest because the project does not yet meet its popularity criterion (100 stars / 50 forks); it can be re-submitted when the project grows. The installer EXE is unsigned (Authenticode certificate pending).
