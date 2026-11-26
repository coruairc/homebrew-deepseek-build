# homebrew-deepseek-build

Homebrew tap for [deepseek-build](https://github.com/coruairc/deepseek-build) — an independent,
DeepSeek-first terminal coding agent. Not affiliated with DeepSeek.

```sh
brew tap coruairc/deepseek-build
brew install deepseek-build
```

The formula installs the prebuilt macOS tarball for your architecture (Apple silicon or Intel) and
also installs a `dsb` shortcut. The binary is ad-hoc signed, not notarized, and carries no Developer
ID; tarballs fetched by Homebrew are not quarantined, so no Gatekeeper prompt is expected.

`v0.1.0-proof1` is a pre-release. When `v0.1.0` is published, the formula's `version`, both `url`s
and both `sha256`s are updated from that release's `SHA256SUMS`.
