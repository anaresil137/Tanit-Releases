# Install Tanit on Windows x64

The v1.1.1-rc.1 Windows Desktop pre-release is available from the [version-specific release page](https://github.com/anaresil137/Tanit-Releases/releases/tag/v1.1.1-rc.1).

By downloading or using the packages you agree to the applicable third-party terms, including the Microsoft distributable-code conditions described in [Third-party notices](https://github.com/anaresil137/Tanit-Releases/blob/main/THIRD-PARTY-NOTICES.md). The Python license and original runtime notices are included in each package.

## 1. Choose a package

- [Windows x64 installer](https://github.com/anaresil137/Tanit-Releases/releases/download/v1.1.1-rc.1/Tanit-1.1.1-rc.1-windows-x64.exe). The recommended, per-user installation.
- [Windows x64 portable ZIP](https://github.com/anaresil137/Tanit-Releases/releases/download/v1.1.1-rc.1/Tanit-1.1.1-rc.1-windows-x64.zip). Extract the entire archive to a folder you control.

Both packages contain the core application runtimes. Choose a supported Windows x64 desktop environment. The exact Windows x64 release candidate passed native unpacked application, Standalone and Hybrid controls, portable lifecycle, clean installation, same-version direct upgrade, compatible rollback and isolated uninstallation verification. Other operating systems and architectures are outside the public release's scope.

## 2. Verify your download

Download [SHA256SUMS.txt](https://github.com/anaresil137/Tanit-Releases/releases/download/v1.1.1-rc.1/SHA256SUMS.txt) and [build-provenance.json](https://github.com/anaresil137/Tanit-Releases/releases/download/v1.1.1-rc.1/build-provenance.json) from the same release. In PowerShell, change to the directory containing the downloaded package and run the appropriate command.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Tanit-1.1.1-rc.1-windows-x64.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\Tanit-1.1.1-rc.1-windows-x64.zip
```

| File | Expected SHA-256 |
| --- | --- |
| `Tanit-1.1.1-rc.1-windows-x64.exe` | `017dbe02026db64d459fc4a1023d05d58737696474ab7289bd8ee07fb03ef97e` |
| `Tanit-1.1.1-rc.1-windows-x64.zip` | `f461369aa941ee5597be7c28bd2cb89b8d39d889eff0225838125f528a441cbd` |

The entire SHA-256 must match the expected value. If it differs, discard that download and retrieve the correct package again. Windows package signing is absent in this release. A matching checksum confirms the downloaded bytes against the published inventory; it does not supply an Authenticode publisher signature. Windows may display an unknown-publisher notice or a security warning. Keep SmartScreen, antivirus and all other OS security protections enabled. If your organization requires signed applications or Windows blocks installation under its policy, ask your administrator for guidance.

## 3. Install and launch

### Per-user installer

Run the verified `.exe` after closing any existing Tanit application. It installs Tanit under your Windows user account. Open Tanit from the Start menu after installation finishes.

### Portable ZIP

Extract all files from the verified ZIP into a new folder. Run `Tanit.exe` from that extracted folder, keeping its adjacent files and resources together. The package includes the application files; research data and preferences remain in the user profile and configured folders. Keep copies of those data independently of the portable application folder.

## 4. Set up your research workspace

- **Standalone:** follow Tanit's local library setup. Choose the local research and notes folders you intend to use. No Tanit account is required.
- **Hybrid:** first connect to the private network authorized by your Tanit administrator. If you received an invitation, open the supplied HTTPS Hosted address and select **Accept invitation**. Finish account enrollment as directed. Then open Hybrid in Tanit, enter the administrator-provided HTTPS server URL and your account details, and follow the replica setup. Use a dedicated local replica folder outside your Standalone library.

In Hybrid mode, your authorized workspace may offer local PDF and Markdown access and deferred synchronization. Review pending imports and conflict status in Tanit's synchronization interface after reconnecting. If a server rejects an operation, contact the administrator to confirm your access and server compatibility; retain your local files and unacknowledged edits.

## 5. Import a Markdown folder

Open Settings and choose **Import local Markdown folder**. Select a real folder of notes, review its proposed paths and exclusions, and choose the destination under Markdown notes. The contents of the selected folder become the imported hierarchy; the selected folder's own enclosing name is omitted. The importer copies source text without modifying the source folder. Existing compatible directories and byte-identical registered notes are reused. Resolve any differing destination content before retrying.

The Markdown import accepts UTF-8 `.md` files up to 256 KiB each, up to 1,000 notes and 64 MiB of Markdown per operation, subject to the path and total-entry limits shown by the application. Hidden and credential/configuration entries, links and non-Markdown attachments are excluded. Keep the original vault and its attachments separately. The Windows native folder chooser preserves ordinary empty directories; browser directory selection may be unable to enumerate empty directories. An interrupted import can be resumed or cancelled. Completed notes are preserved.

Hybrid folder import and canonical backlinks require server support for the matching v1.1 capability. Keep your local source folder and use Standalone import if that capability is unavailable. Do not manually copy files into an authorized replica's internal storage.

## Windows Local Codex preview

Local Codex is optional. Its opt-in connection requires a compatible official signed Codex CLI installed separately, supported Windows Microsoft Execution Containers isolation, your own sign-in and your scoped library consent. Use the supported personal sign-in flow and keep your account private. The application verifies isolation and the tool-free protocol before offering the connection. If a check fails, keep using the core research tools; follow the connection status to retry when the required capability is available. CLI 0.179.0, native isolation, isolated account/model discovery and synthetic workflows were verified during release-candidate qualification. Final packaged personal sign-in completion and live ChatGPT inference remain unverified, and model availability depends on your account and provider.

## Existing installations and recovery

Save edits, allow pending changes to synchronize where possible, and quit Tanit normally. Keep an independent backup of your existing research and profile data, including any separately configured Library, Notes and Hybrid replica folders. Keep the previous application package so that you can restore the application if necessary. If your current Tanit version supports an upgrade checkpoint, follow its existing protected update instructions before replacing the binary.

Install the verified v1.1.1-rc.1 package or extract the portable application into a separate folder. Open Tanit, confirm that the expected local profile and workspace are available, then check reading and saved changes after a normal restart. In Hybrid mode, confirm the correct account and replica before making further synchronized changes.

Reverting an application binary must preserve the research data and writes accepted by the newer client. Earlier application versions may not support all registered filename lengths. Finish or cancel any unfinished Markdown folder import before returning to an earlier writer. If data format compatibility is uncertain or pending direct imports exist, retain the current data and seek guidance before rolling back. Keep verified backups throughout the process.

Use these manual installation instructions for this Windows-only pre-release. Windows Settings can check for newer eligible public releases. The Preview channel includes prereleases, and Stable does not. Windows public downloads verify package size, SHA-256 and the published provenance. Automatic installation and restart remain gated by publisher trust and approved recovery requirements. A build with the same displayed version will not be offered automatically by a version-based update check. Verify the exact provenance and package hashes before using this manual procedure. The existing stable-release verifier retains its separate full qualification and delivery workflow.
