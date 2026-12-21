# Install Tanit on Windows x64

The v1.1.0 Windows Desktop pre-release is available from the [version-specific release page](https://github.com/anaresil137/Tanit-Releases/releases/tag/v1.1.0).

By downloading or using the packages you agree to the applicable third-party terms, including the Microsoft distributable-code conditions described in [Third-party notices](https://github.com/anaresil137/Tanit-Releases/blob/main/THIRD-PARTY-NOTICES.md). The Python license and original runtime notices are included in each package.

## 1. Choose a package

- [Windows x64 installer](https://github.com/anaresil137/Tanit-Releases/releases/download/v1.1.0/Tanit-1.1.0-windows-x64.exe). The recommended, per-user installation.
- [Windows x64 portable ZIP](https://github.com/anaresil137/Tanit-Releases/releases/download/v1.1.0/Tanit-1.1.0-windows-x64.zip). Extract the entire archive to a folder you control.

Both packages contain the core application runtimes. Choose a supported Windows x64 desktop environment. This release's native verification covers Windows x64, including native package launch, installation, upgrade and portable use. Other operating systems and architectures are outside the public release's scope.

## 2. Verify your download

Download [SHA256SUMS.txt](https://github.com/anaresil137/Tanit-Releases/releases/download/v1.1.0/SHA256SUMS.txt) and [build-provenance.json](https://github.com/anaresil137/Tanit-Releases/releases/download/v1.1.0/build-provenance.json) from the same release. In PowerShell, change to the directory containing the downloaded package and run the appropriate command.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Tanit-1.1.0-windows-x64.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\Tanit-1.1.0-windows-x64.zip
```

| File | Expected SHA-256 |
| --- | --- |
| `Tanit-1.1.0-windows-x64.exe` | `c9829f5094b84f06df553a2a9830f6e806fff76fa7b90c1a886be3450e946695` |
| `Tanit-1.1.0-windows-x64.zip` | `210508a8066dc730214d6adfdfcffe3581df07c0fee4b30a5629d5f0b9dd0d1a` |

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

The v1.1.0 import accepts UTF-8 `.md` files up to 256 KiB each, up to 1,000 notes and 64 MiB of Markdown per operation, subject to the path and total-entry limits shown by the application. Hidden and credential/configuration entries, links and non-Markdown attachments are excluded. Keep the original vault and its attachments separately. The Windows native folder chooser preserves ordinary empty directories; browser directory selection may be unable to enumerate empty directories. An interrupted import can be resumed or cancelled. Completed notes are preserved.

Hybrid folder import and canonical backlinks require server support for the matching v1.1 capability. Keep your local source folder and use Standalone import if that capability is unavailable. Do not manually copy files into an authorized replica's internal storage.

## Existing installations and recovery

Save edits, allow pending changes to synchronize where possible, and quit Tanit normally. Keep an independent backup of your existing research and profile data, including any separately configured Library, Notes and Hybrid replica folders. Keep the previous application package so that you can restore the application if necessary. If your current Tanit version supports an upgrade checkpoint, follow its existing protected update instructions before replacing the binary.

Install the verified v1.1.0 package or extract the portable application into a separate folder. Open Tanit, confirm that the expected local profile and workspace are available, then check reading and saved changes after a normal restart. In Hybrid mode, confirm the correct account and replica before making further synchronized changes.

Reverting an application binary must preserve the research data and writes accepted by the newer client. Finish or cancel any unfinished Markdown folder import before returning to an earlier writer. If data format compatibility is uncertain or pending direct imports exist, retain the current data and seek guidance before rolling back. Keep verified backups throughout the process.

Use these manual installation instructions for this Windows-only pre-release. Its metadata is a public distribution record. The older stable-release verifier in the application requires its own full qualified release metadata and has a separate delivery repository.
