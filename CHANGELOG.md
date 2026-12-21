# Changelog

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
