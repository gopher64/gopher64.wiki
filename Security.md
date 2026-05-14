### Background
Emulators have been the subject of [targeted attacks](https://securitylabs.datadoghq.com/articles/backdoored-cemu-release-teampcp-supply-chain-campaign/) and coding mistakes that lead to vulnerabilities [1](https://github.com/advisories/GHSA-2cg7-x3pg-q7xf) [2](https://gist.github.com/aglab2/6bb351c4bd0ac6e13c931e03aa8f9949).

Like most programs, Gopher64 depends on external libraries. You can see a list of them in the [Cargo.toml](https://github.com/gopher64/gopher64/blob/main/Cargo.toml) under `dependencies`. I do not personally audit every line of code in these dependencies, although I do keep them updated, and they are [regularly scanned](https://github.com/gopher64/gopher64/blob/main/.github/workflows/sec.yml) for security vulnerabilities.
### What I do
1. Gopher64 is mostly written in Rust, which guards against memory-related vulnerabilities that can exist in C/C++ code.
2. The Flatpak and MacOS builds have a very tight sandbox. The only files they have access to on your system are the ones you select via the "Open File" dialogues. Windows builds can also be sandboxed via the itch.io app.
3. The Windows and MacOS builds are codesigned. This means that the program cannot be modified after release without the OS triggering a warning. On Linux, Flatpak verifies the program's integrity using the sha256sum.
4. I utilize security features available from GitHub. For example, 2FA and [Immutable Releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases).
5. I release assets directly from CI. This means that the sha256sum of the assets built on GitHub Actions matches exactly with the assets included in the GitHub release. This ensures that the files were not built using modified source code.
### What you should do
1. You should only download Gopher64 from official sources. The official sources are:
    1. [GitHub releases](https://github.com/gopher64/gopher64/releases)
    2. [itch.io](https://loganmc10.itch.io/gopher64)
    3. [Flathub](https://flathub.org/en/apps/io.github.gopher64.gopher64) (Linux)
    4. [Homebrew](https://formulae.brew.sh/cask/gopher64) (MacOS)
2. You should use a sandboxed version of the program. The MacOS version is always sandboxed. A sandboxed version of Gopher64 for Linux is available on [Flathub](https://flathub.org/en/apps/io.github.gopher64.gopher64). On Windows, if you download Gopher64 via the itch.io app, you can enable [sandboxing](https://itch.io/docs/itch/using/sandbox.html).
    1. Sandboxing means that the application cannot see your filesystem. It can only see files that you select via the "Open File" dialogues. This will block any password sniffing, file deletion, or personal data-stealing attempts by malware.
    2. Many emulators disable this sandboxing in Flatpak by enabling the `--filesystem=host:ro` permission, which gives read-only access to the entire filesystem. Gopher64 does not do this.
    3. On Windows/itch.io, when you enable sandboxing, it creates a new user (C:\Users\itch-player-xxxxxx). Gopher64 will run as this user, which means you'll need to put your ROMs somewhere that this user can access them.