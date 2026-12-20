# Changelog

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
