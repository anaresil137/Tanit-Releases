# Changelog

## v1.1.1-rc.1 — Windows Desktop pre-release

### Highlights

- Shared Markdown notes navigation. The top-level Markdown notes collection has a cleaner row while retaining disclosure, drop targeting and the contextual folder commands. Child folders retain their action controls.
- Document details, metadata editing, local PDF recognition and bibliography creation are accessible for eligible Hybrid PDF records. Review field suggestions and provenance before saving. Available cached metadata remains visible offline. Explicit online lookups use only reviewed query fields and depend on available provider capabilities.
- Choose material in split readers opens the Collection Browser directly. Browse folders and collections, distinguish duplicate names, search and preview available metadata. Select PDF or Markdown material and open it in the requested pane. A remote-only transfer does not block other panes and can be cancelled and retried.
- Windows Settings includes background desktop update checks, Stable and Preview channels, release notes, skip and download controls, and verified package downloads. Installation still follows the separate reviewed manual procedure.
- Windows Local Codex is an opt-in preview. It requires a separately installed compatible official signed Codex CLI, the Windows Microsoft Execution Containers isolation capability, a personal sign-in and scoped consent. Tanit verifies the actual execution boundary and tool-free protocol before enabling a connection, and keeps it unavailable if required checks fail. Core research, metadata, reading and synchronization workflows work without the CLI.
- Markdown filename and import receipt handling includes longer supported filenames while preserving byte-identical source text and registered note identities.

### Compatibility and limits

- Windows x64 release candidate. macOS and Linux packages and the cross-platform stable-release qualification contract are outside this distribution.
- Hybrid metadata editing and recognition use the compatible Hosted writer and account authorization. Existing server versions without the new capability retain existing workflows, and unavailable edits are identified in the interface. Hosted access requires an authorized private network and a valid account. Obtain access instructions from your administrator privately.
- Public Windows package download requires the selected channel and verified published metadata. Automatic installation and restart are still gated by publisher trust and the separate native recovery and activation procedure. No change to the existing stable release trust requirements is implied.
- Versions are compared by version string. If you already have a build named `1.1.1-rc.1`, its update checker will not automatically offer another build with the same version. Compare the verified package provenance and hashes, and use the manual upgrade instructions when appropriate.
- Existing Markdown import limits, unsupported attachment behavior and safe source-file preservation continue to apply. Earlier writers can reject longer filenames or unsettled imports. Keep accepted data and seek guidance if an application rollback would be incompatible.
- Local Codex preview qualification includes isolation, account verification, model discovery, sign-in initiation and synthetic request behavior. Final packaged personal sign-in completion and live ChatGPT inference remain unverified. Model availability depends on the provider and personal account.

### Qualification

- Exact final source tests recorded 32 passes and two skips. Synthetic browser tests exercised Research Discussion and Literature Processing (8/8 passed), and both actual synthetic wire checks passed.
- The official signed Codex CLI 0.179.0 and native MXC controls were verified. A privately authorized isolated native session against the exact corrected source passed authenticated account and expected model discovery checks. The final Electron sign-in link and initiation passed. This evidence does not establish a live model response from the final packaged candidate.
- Exact final packaged Electron baseline passed 6/6, with actual Standalone and Hybrid MXC control checks 2/2. The native portable lifecycle passed 1/1 (78.61 seconds), and the independent standard-user NSIS installation, direct same-displayed-version upgrade, full payload validation, compatible rollback, re-upgrade, DPAPI and identity continuity, pending/accepted-write protection, uninstall and cleanup test passed 1/1 (398.514 seconds).

### 中文摘要

v1.1.1-rc.1 是 Windows x64 预发行版本，改进 Markdown 侧栏、Hybrid 文献元数据查看与编辑，以及分栏阅读的资源选择。Windows 支持检查预览更新并验证下载；安装仍遵循独立的手动验证和恢复流程。Windows 本地 Codex 是需主动启用的预览功能，只有兼容 CLI、运行隔离检查、个人登录与必要授权均通过才可用。已验证本地隔离、账户及模型检测和模拟请求，最终安装包登录链接已通过验证，个人登录完成及真实 ChatGPT 推理仍待验证。使用 Hybrid 仍需要兼容的 Hosted 与管理员授权。若已有同一版本号的构建，请核对发布包的来源和 SHA-256。

## v1.1.0 — Windows Desktop pre-release

### Added

- Markdown folder import from Settings, with native folder selection, reviewed source and destination paths, staged file verification, and explicit publication. Import preserves original UTF-8 bytes, including YAML, BOMs, CRLF, mathematical source and relative folder paths. The selected source folder remains unchanged.
- Existing compatible directories are retained and identical registered note bytes reuse their original identities. Differing content, ambiguous paths and unregistered destination files require review before publication. Interrupted staging supports retry and cancellation while preserving accepted writes.
- Shared WikiLink resolution, frontmatter aliases, headings and backlink occurrence navigation from saved Markdown. The existing mathematical Markdown renderer and editor work with imported notes. Verified link and source ranges remain tied to the saved text.
- Compatible authenticated Hosted folder import and canonical backlink reads for eligible Hybrid replicas. Existing account and workspace authorization continues to control publication and reads.

### Improved

- Bulk import uses bounded per-file staging and batched catalogue publication. The unchanged PDF index remains available while notes are imported and indexed.
- Windows import checks source filenames, exact UTF-8 and file hashes, checks directory metadata for hidden and reparse entries, and refuses unsafe traversal. Non-Markdown attachments and private configuration entries are excluded.
- Markdown rendering and live editor ranges handle a leading UTF-8 BOM without changing stored bytes.

### Qualification and known limitations

- This is a Windows x64 pre-release. The installer and portable application are unsigned; verify the published SHA-256 before use. Windows native package tests cover protected installation and upgrade, startup, folder import, editing, WikiLinks, backlinks and synchronization. Public macOS/Linux packages and the full cross-platform stable-release gate are outside this release.
- The actual Windows folder dialog passed its native acceptance test with a disposable source folder, verifying rendered equations and tables, WikiLink navigation, exact backlink selection, save/reopen and unchanged original source bytes. It also verified the synchronized Hosted bytes and replica identity.
- Native portable package verification passed 9/9 and unpacked application verification passed 4/4. The isolated standard-user NSIS lifecycle test passed its clean installation, direct upgrade from the exact v1.0.8 release, credential continuity, persisted notes and identities, uninstall and cleanup assertions. Its first run passed the application assertions but did not record the child exit status at the outer launcher. The independent repeat passed 1/1 with a successful exit and verified cleanup.
- Native Windows Standalone and Hybrid synthetic fixtures exercised 10, 100 and 1,000 notes with exact byte and identity verification. Import supports up to 1,000 notes, 64 MiB of Markdown in a batch and 256 KiB per note, with additional path and entry limits. Performance varies with note size, storage and network.
- This is a controlled Markdown import workflow. The native chooser retains ordinary empty directories; browser directory input may omit empty folders. Attachments and unsupported formats are excluded. Existing Obsidian plugin execution and automatic vault synchronization are outside the supported workflow.
- Hosted folder import and canonical backlink reads require the compatible server capability and account authorization. Canonical backlinks resume on reconnection; some derived YAML aliases may be unavailable in the Hybrid browse projection while offline or in account/workspace parity mode. Standalone remains available offline. Use manual Windows installation and package verification for this pre-release.

### 中文摘要

v1.1.0 新增 Markdown 文件夹导入、WikiLink、别名及反向链接。导入保留相对目录、原始 UTF-8 字节、数学公式及 YAML，源文件不变。相同内容的已登记笔记复用原有身份，冲突需先处理。新 Hybrid 功能需要兼容 Hosted 服务与授权账户。本 Windows x64 预发行安装包未签名，请从正式发布页下载并验证 SHA-256。

## v1.0.8 — Windows Desktop pre-release

### Added

- Direct PDF import in Hybrid mode, with **Add documents**, **Review imports**, file and folder selection, drag and drop, and `Ctrl+O`.
- Collection-aware resource navigation and selection, with search, breadcrumbs and keyboard navigation. Selecting a remote-only item for preview does not automatically download the PDF.
- Verified local PDF import while offline, with deferred authenticated publication and preservation of the original source file.
- Resumable Hybrid PDF uploads up to the existing 8 GiB transfer ceiling when the client and Hosted server support the required capability. Upload resumes from the server-confirmed offset after interruption. Canonical publication verifies the complete file's length and SHA-256.

### Improved

- Streamed remote-only PDF downloads keep the wider replica mutation queue available during transfer.
- Bounded PDF metadata review and full-text extraction separate heavy parsing from the application's main work. Parser workers process bounded batches and release memory after each batch.
- Recovery and duplicate-content handling preserve retained PDF bytes, collection membership and pending operations across interruptions.

### Retained from earlier versions

- Native Windows NTFS ACL verification performance improvements and protected local credentials using DPAPI.
- Existing Standalone workflows, Hybrid account and replica boundaries, synchronized Markdown workflows and the protected upgrade/recovery model.

### Qualification and known limitations

- Windows x64 installer and portable ZIP are qualified native packages. Both are unsigned. Public distribution is a Windows-only pre-release; no full cross-platform stable-release claim is made.
- Native package checks passed in the final qualification, including portable upgrade, a 25 MiB PDF, credential continuity, application lifecycle and integrated workflows. Isolated NSIS installation and upgrade evidence and subsequent installed application checks passed. An initial native mouse-selection test failed and passed on the unchanged isolated retry; the initial result is retained in the qualification record.
- Full synthetic PDF transfers of 24 MiB + 1 byte, 25 MiB, 100 MiB and 500 MiB were exercised. The 8 GiB boundary was qualified at protocol and metadata level, and a complete 8 GiB file transfer has yet to be measured. Transfer speed and disk usage vary with the network and document size.
- Reliable direct import and resumable large PDF synchronization require compatible Hosted support. A browser-only upload interrupted mid-connection may need to restart. Automatic full-text indexing has lower resource limits than the transport ceiling; very large PDFs remain eligible for reading with manual metadata when extraction is deferred or fails.
- Windows setup and updates for this public pre-release are manual. macOS and Linux public distribution and automatic update integration are separate future work.
- Hosted access requires an authorized private network connection and a valid account. Obtain access instructions from your Tanit administrator privately.

### 中文摘要

v1.0.8 是 Windows x64 原生桌面预发行版本。新增 Hybrid PDF 直接导入、集合资源选择、离线导入与后续同步，并支持兼容客户端与 Hosted 服务间的大文件断点续传。传输协议上限为 8 GiB，完整实测最大文件为 500 MiB。安装包未签名，请从 GitHub 发布页下载并校验 SHA-256，保持系统安全防护。Hosted 用户须使用经管理员授权的私有网络和有效账户。
