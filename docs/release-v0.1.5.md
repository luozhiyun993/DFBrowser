# DFBrowser v0.1.5 — Local HTML files fix

## Changes

- **Local web documents open through the chooser.** Once DFBrowser is the default browser, macOS also routes `.html` / `.xhtml` files to it. Earlier versions rejected these `file://` requests and left the chooser showing an error with every browser disabled. They now show the chooser with the file name and full path, and open in the selected browser.
- Only existing regular files of the declared web document types are accepted. Directories, device files, broken links, remote `file://host/` URLs, URLs with a query or fragment and file names containing control or bidi-override characters are rejected.
- Several spellings of one file (symlinks, `/var` vs `/private/var`, `file://localhost/`) open a single tab.
- URL rules match hosts only and never apply to local files; the “以后 … 都直接用所选浏览器打开” checkbox is hidden for file-only requests.

## Downloads

- `DFBrowser-0.1.5-macOS-arm64.zip`: Apple Silicon app containing `DFBrowser.app`.
- `DFBrowser-0.1.5-source.zip`: source, icon assets, MIT license and build/test scripts.
- `SHA256SUMS.txt`: SHA-256 checksums of both ZIPs.

Quit the old app, unzip this build and replace the app in Applications. Keep only one installed copy. Existing settings, URL rules and the default-browser association are kept.

## Verified

- 122 automatic assertions passed.
- Signature / plist validation and installed executable match passed.

## Known limitations

Opening files from TCC-protected folders (Downloads, Documents, Desktop) in sandboxed browsers has not been separately validated. Login-startup remains experimental (see v0.1.3).

This is a prerelease: arm64 only, minimum deployment target macOS 13, tested on macOS 15. The app is ad-hoc signed and not Developer ID notarized.

0.1.5 修复本地 HTML 文件打不开的问题：设为默认浏览器后，双击 `.html` 文件会交给 DFBrowser，旧版会拒绝并让选择浮窗卡住；现在会显示文件名和路径，选好浏览器后打开。网址规则不作用于本地文件。
