# Tanit

An integrated research environment for exploring literature, reading PDFs, writing Markdown notes and developing ideas in a single workplace. Tanit brings a personal research library, notes, mathematical writing, citations and related research resources together.

## Download for Windows

**Tanit v1.1.1-rc.1 — Windows Desktop** is a Windows x64 pre-release.

Before downloading or using these packages, review and accept the applicable third-party terms, including Microsoft's distributable-code conditions identified in [Third-party notices](THIRD-PARTY-NOTICES.md).

| Package | Download |
| --- | --- |
| Per-user installer · recommended | [Download Windows installer (.exe)](https://github.com/anaresil137/Tanit-Releases/releases/download/v1.1.1-rc.1/Tanit-1.1.1-rc.1-windows-x64.exe) |
| Portable application | [Download Windows portable ZIP](https://github.com/anaresil137/Tanit-Releases/releases/download/v1.1.1-rc.1/Tanit-1.1.1-rc.1-windows-x64.zip) |

[Release notes and all downloads](https://github.com/anaresil137/Tanit-Releases/releases/tag/v1.1.1-rc.1) · [Installation guide](INSTALLATION.md) · [SHA-256 checksums](https://github.com/anaresil137/Tanit-Releases/releases/download/v1.1.1-rc.1/SHA256SUMS.txt)

This release includes an unsigned Windows installer and portable application. Verify the file's SHA-256 before running it. Keep Windows security protections enabled and follow your organization's software installation policy.

## System requirements

- A supported 64-bit Windows environment on an x64 (Intel or AMD) PC. Windows 11 x64 is recommended. This release was qualified on a native Windows x64 system using Windows build 26300. Windows on ARM, 32-bit Windows and other platforms are outside its qualification scope.
- Sufficient free disk space for the application, temporary extraction, research files and backups. Allow at least 2 GB of free space for installation and extraction, plus the space needed by your library and any retained PDF copies.
- Internet access to download the release. A separate authorized private network connection is required to use Hosted or synchronize a Hybrid workspace.

Core application runtimes are bundled. A separate Node.js or Python installation is unnecessary for ordinary desktop use.

## Choose your workspace

**Standalone** keeps the research library on your computer. You can read, write and organize local documents without a Tanit server account.

**Hybrid** connects to an authorized Tanit Hosted account. Supported documents and notes can be retained locally for offline work, then synchronized with the authorized Hosted workspace when you reconnect. Available actions depend on the server version and your access permissions.

### Invited Hosted users

Obtain the service address, private network access instructions and an invitation or existing account directly from your Tanit administrator. Connect to the authorized network, open the supplied HTTPS address and accept your invitation if you are creating an account. In Tanit, choose Hybrid to create or reopen your local workspace and sign in with that account. Follow the on-screen instructions for the replica folder. Keep it separate from your Standalone library.

Hosted access is restricted to authorized accounts. No server address or enrollment code is included in this distribution.

## Release history and limitations

- v1.1.1-rc.1 improves shared Markdown navigation, Hybrid document metadata, split-reader material selection, Windows public download checks and restricted optional local Codex integration. Read the [changelog](CHANGELOG.md).
- [v1.1.0 release](https://github.com/anaresil137/Tanit-Releases/releases/tag/v1.1.0) adds Markdown folder import, verified WikiLinks, aliases and backlinks, and byte-preserving handling of UTF-8 Markdown from editors including Obsidian.
- [v1.0.8 release](https://github.com/anaresil137/Tanit-Releases/releases/tag/v1.0.8) remains available with its own version-specific packages and verification files. It introduced direct Hybrid PDF import, offline publication, resumable transfers and improved collection-based resource navigation.
- Folder imports copy selected `.md` files and retain their relative hierarchy. Exact duplicates reuse existing note identities. Differing destination content blocks publication. Attachments and hidden or configuration entries are excluded. New Hybrid import and backlink capabilities require a compatible Hosted server.
- This is a Windows-only pre-release. Other platforms have no public packages in this release.
- Windows Local Codex is an opt-in preview with separately installed signed CLI and verified Windows isolation requirements. Core research workflows work without Codex. Final packaged personal sign-in completion and live ChatGPT inference remain unverified.
- Use manual installation and [verification instructions](INSTALLATION.md). Windows Settings offers Stable and Preview update checks and verified public downloads. Automatic installation requires additional publisher-trust and recovery approval. The existing stable release checker retains its separate qualification and delivery workflow.
- Large-file transfer supports PDFs up to the 8 GiB protocol limit with matching client and Hosted versions. Actual transfer time, available storage and extraction limits apply; the earlier large-PDF qualification exercised complete transfers through 500 MiB.

[Security reporting](SECURITY.md) · [Third-party notices](THIRD-PARTY-NOTICES.md)
