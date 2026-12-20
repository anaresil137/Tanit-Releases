# Third-party notices — Tanit v1.0.8 Windows x64

Tanit distributes third-party application runtimes, libraries, fonts and other components. Their respective license terms apply to those components. This notice indexes licenses and accompanying materials shipped with the Windows application packages. In an installed or extracted copy, retain all the referenced files and the rest of the distribution alongside `Tanit.exe`.

| Component | License and notice locations relative to the application folder |
| --- | --- |
| Electron 45.7.0 and Chromium | `LICENSE.electron.txt`, `LICENSES.chromium.html` |
| Node.js 22.24.0 and bundled components | `resources/runtime/NODE-LICENSE.txt` |
| Python 3.14.11 embedded runtime and bundled components | `resources/runtime/python/LICENSE.txt` |
| PDF.js 6.5.438 and runtime assets | `resources/core/node_modules/pdfjs-dist/LICENSE` and the license files in its `cmaps/`, `iccs/`, `standard_fonts/` and `wasm/` subdirectories |
| Native Canvas 1.2.1 and Windows x64 binding | `resources/core/node_modules/@napi-rs/canvas/LICENSE`; Windows native component inventory and source/license references in `resources/core/node_modules/@napi-rs/canvas-win32-x64-msvc/sbom.cdx.json` |
| Native Argon2 2.2.2 and Windows x64 binding | `resources/core/node_modules/@node-rs/argon2/LICENSE`; package metadata and documentation in `resources/core/node_modules/@node-rs/argon2-win32-x64-msvc/` |
| KaTeX and its fonts | `resources/core/public/vendor/katex/LICENSE`, `resources/core/public/vendor/katex/FONT-LICENSE.txt` |
| markdown-it 15.0.3 and bundled browser dependencies | `resources/core/public/vendor/markdown-it/LICENSE`, `resources/core/public/vendor/markdown-it/THIRD-PARTY-NOTICES.txt` |
| Special Elite font | `resources/core/public/fonts/SpecialElite-LICENSE.txt` |

PDF.js includes separate notices for Foxit and Liberation fonts, character maps, ICC profiles, OpenJPEG, JBIG2, qcms and QuickJS. The relevant files are retained in the original PDF.js package within the application. The native Canvas software bill of materials also identifies the native libraries and Rust components included in its Windows binding, with their versioned source and license information. Package metadata identifies the corresponding upstream packages.

## Upstream source and additional notices

- [Electron](https://github.com/electron/electron/tree/v45.7.0) and [Chromium](https://chromium.googlesource.com/chromium/src/)
- [Node.js 22.24.0](https://github.com/nodejs/node/tree/v22.24.0)
- [Python 3.14.11](https://github.com/python/cpython/tree/v3.14.11)
- [PDF.js source](https://github.com/mozilla/pdf.js) and [PDF.js distribution package](https://www.npmjs.com/package/pdfjs-dist/v/6.5.438)
- [Native Canvas source](https://github.com/Brooooooklyn/canvas) and [Windows x64 native package](https://www.npmjs.com/package/@napi-rs/canvas-win32-x64-msvc/v/1.2.1)
- [Native Argon2 source](https://github.com/napi-rs/node-rs/tree/b706e3035f5d4d487ae66ea0549a041cd509e5d4) and [Windows x64 native package](https://www.npmjs.com/package/@node-rs/argon2-win32-x64-msvc/v/2.2.2)
- [KaTeX](https://github.com/KaTeX/KaTeX) and [markdown-it](https://github.com/markdown-it/markdown-it/tree/15.0.3)
- [Special Elite font](https://fonts.google.com/specimen/Special+Elite)
- [NSIS installer project and upstream license information](https://nsis.sourceforge.io/License)

Tanit's release build includes the Microsoft C runtime libraries supplied with its Python runtime. Third-party copyright and license notices included with the distributed software remain applicable. This distribution repository grants no additional rights to Tanit's own application code.
