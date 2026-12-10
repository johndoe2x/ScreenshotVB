# Session Log

## 2026-04-22

### What was done

- Resumed project after Warp terminal froze
- Confirmed V1 fully working (all source files intact, exe published)
- Uploaded project to GitHub for the first time
  - Repo: https://github.com/johndoe2x/ScreenshotVB
  - Set up git identity (email: jrsolutionsceo@gmail.com, username: johndoe2x)
  - Created `.gitignore` (excludes bin/, obj/, publish/, .vs/)
  - Initial commit: 7 files (MainForm.vb, PreviewForm.vb, SelectorForm.vb, Program.vb, ScreenshotVB.vbproj, app.ico, .gitignore)
- Created `README.md` with full usage instructions, requirements, build steps, antivirus note
- Added Credits section to README (author, Shottr inspiration, Claude assist, fork attribution line)

### Current State

- GitHub repo is live and up to date
- V1 feature set complete and working:
  - Ctrl+E hotkey
  - Region select overlay
  - Copy / Save / Drag & Drop / Open Folder
  - Auto-save to %LocalAppData%\Temp\ScreenshotApp\
  - Clipboard works with Paint (BMP) and Ctrl+V into folders (FileDrop)

### Next Steps (not started)

- Add a GitHub Release with the compiled exe attached
- Potential V2 features: annotations (arrow, text, blur), pin-to-screen

---

## 2026-04-22 (Session 2)

### What was done

- **Fixed: text labels are now moveable**
  - Text was previously baked into the annotation layer as pixels — impossible to reposition
  - Refactored: text is now stored as `TextLabel` objects (like `ArrowShape` for arrows)
  - Drawn dynamically in `Canvas_Paint` via `DrawLabelOnCanvas`
  - Move tool now works on text — hover to get crosshair cursor, click & drag to reposition
  - `HitTestLabel` added for click detection using `GraphicsPath.GetBounds()`
  - Baked correctly into merged output on Copy/Save via `GetMergedBitmap`
  - Undo removes last text label first, then arrows, then pen strokes
  - Removed dead `DrawTextOnLayer` method

- **Fixed: stuck dark input boxes**
  - Clicking the Text tool multiple times rapidly left orphaned TextBox controls on the canvas
  - Added `_activeTextBox` field — `ShowTextInput` now dismisses any open box before creating a new one
  - `RemoveTb` clears `_activeTextBox` on cleanup

- **README updated**
  - Added `assets/preview.png` — app screenshot shown centered below intro
  - Updated Features list to include all V2 tools (Pen, Arrow, Text, Move, Eraser, Undo, Pin)
  - Updated Preview Window table with all toolbar buttons

- **GitHub release updated**
  - Latest exe uploaded to v2.0.0 release (`--clobber`)

### Commits this session

- `77978e4` — Make text labels moveable via Move tool
- `7d92aad` — Add app preview screenshot and update README for V2

### Current State

- GitHub repo: https://github.com/johndoe2x/ScreenshotVB
- Latest release: v2.0.0 (exe updated 2026-04-22)
- All V2 features working:
  - Pen, Arrow, Text (moveable), Move, Eraser, Undo, Pin
  - Copy/Save bakes all annotations at full resolution
  - No stuck input boxes

### Next Steps

- V2 remaining roadmap (TODOLIST.md):
  - Blur / redact tool
  - Delay capture (countdown)
  - Window snap (click a window to capture it)
  - Recent screenshots in tray menu

---

## 2026-05-05

### What was done

- **Added file path display + Copy button to the preview window**
  - User wanted a visible way to grab the auto-saved screenshot path (the `%LocalAppData%\Temp\ScreenshotApp\screenshot_*.png` file) without opening the folder
  - Added a 32px-tall **status bar docked at the bottom** of `PreviewForm` with:
    - `Label` "Path:"
    - Read-only `TextBox` (`_pathTextBox`) showing `_tempPath` in Consolas 9pt
    - "Copy" `Button` (`_btnCopyPath`) — bold white text on the active blue (`ACTIVE_CLR = 0,122,204`)
  - Click textbox → `SelectAll()` for easy manual copy
  - Click "Copy" → `Clipboard.SetText(_pathTextBox.Text)`, button flashes green "Copied!" for 1.5s
  - Reordered constructor: `AutoSaveToTemp()` now runs **before** `BuildUI()` so `_tempPath` exists when the textbox is created
  - Form `ClientSize` height grew by 32px to fit the status bar (`imgH + 52 + 32`)

- **Fixed: copy button was being hidden behind the textbox**
  - First attempt used `Anchor = Top|Left|Right` on the textbox and `Top|Right` on the button
  - Bug: when children are added to a panel before the panel itself is sized by `Dock=Bottom`, anchor offsets are computed against the panel's *default* size, not its real width — the textbox over-stretched and covered the button
  - Fix: dropped the anchors, used an explicit `statusBar.Resize` handler that recomputes `_btnCopyPath.Location` and `_pathTextBox.Size` from `statusBar.ClientSize.Width`. Reliable across all initial widths and live resizes.

- **Iteration on button style**
  - First: text "Copy Path" (90px wide) — worked but visually heavy
  - Second: tried compact 28px icon-only button using `ICO_COPY` (Segoe MDL2 Assets) — too subtle, contributed to user thinking the button was missing
  - Final: 60px bold white-on-blue "Copy" button — clearly visible, matches the blue accent used for active toolbar tools

### Files changed

- `PreviewForm.vb`
  - Added `_pathTextBox`, `_btnCopyPath` fields
  - Added bottom status bar block in `BuildUI()` with `statusBar.Resize` layout handler
  - Added `BtnCopyPath_Click` handler (copies textbox text, green flash, reverts to blue)
  - Constructor: swapped `BuildUI()` / `AutoSaveToTemp()` order; `ClientSize` height +32

### Build / publish notes

- `dotnet publish -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true`
- One publish failed with `UnauthorizedAccessException` because the running tray app held `ScreenshotVB.exe` locked — killed the process (`Stop-Process -Id <pid> -Force`) and republished cleanly
- Final exe: `bin\Release\net10.0-windows\win-x64\publish\ScreenshotVB.exe` (~393 KB, framework-dependent, requires .NET 10 runtime)

### Current State

- All V2 features still working
- New: bottom status bar in preview window with path textbox + blue Copy button
- No commits made this session — code changes are local only

### Next Steps

- User to relaunch the new exe and confirm the Copy button works as expected
- (If needed) commit the path/copy feature and tag a v2.1 release
- V2 remaining roadmap (TODOLIST.md): blur, delay capture, window snap, recent screenshots in tray menu

---

## 2026-08-27

### What was done

- **Added: file path footer on the preview window**
  - Problem: after capturing, there was no way to see *where* the screenshot was saved
    without opening the Folder button and guessing which file was the newest
  - New footer panel docked to the bottom of `PreviewForm` (48px tall):
    - Read-only `TextBox` (`_pathBox`) showing the full path, Consolas 11
    - Copy button (`ICO_COPY`) — `Clipboard.SetText(_tempPath)`, flashes green for 1.2s
    - Reveal button (`ICO_FOLDER`) — `explorer.exe /select,"path"` so the file is highlighted,
      unlike the toolbar Folder button which only opens the directory
  - `SetSavedPath` is the single place `_tempPath` is written — keeps the textbox in sync
    - `AutoSaveToTemp` calls it after the temp PNG is written
    - `BtnSave_Click` calls it after a Save-dialog write, so the path follows the real file
    - Falls back to a grey `(not saved to disk)` if the auto-save throws
  - Path selects-all on both click and keyboard focus, so Tab → Ctrl+C works
  - Window `ClientSize` grew by `FOOTER_H` to make room
  - Docking order in `BuildUI` is toolbar → footer → canvas: docked children lay out in
    z-order (index 0 first), so the Fill canvas must be added last or it eats the whole form
  - Single-line TextBoxes ignore Height, so the box sits in a wrapper panel whose top
    padding centres it against the taller buttons

### Commits this session

- `21f0984` — Add footer bar showing saved screenshot path

### Notes / gotchas

- **Git is not installed on this machine.** The only `git.exe` is the one bundled with
  Visual Studio 18:
  `C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\CommonExtensions\Microsoft\TeamFoundation\Team Explorer\Git\cmd`
  It is not on PATH — prepend it before running git, or install Git for Windows.
- Git identity was unset globally; set repo-locally to `johndoe2x <jrsolutionsceo@gmail.com>`
  to match all previous commits.
- `dotnet build` fails to overwrite `bin\...\ScreenshotVB.exe` while the app is running
  (MSB3027, file locked). Exit via the tray icon before rebuilding.

### Current State

- GitHub repo up to date on `main`
- Footer working; build clean (0 warnings, 0 errors)

### Next Steps

- Unchanged V2 roadmap (blur/redact, delay capture, window snap, recent screenshots)
- Consider a new GitHub Release with the updated exe — v2.0.0 asset predates this change

---

## 2026-11-29

- **New: F10 = full-screen screenshot saved straight to `C:\Users\SHAAN\Pictures\screenshots`**
  - Captures all monitors (virtual screen), no preview window
  - File name `Screenshot_yyyy-MM-dd_HH-mm-ss-fff.png`; folder is created if missing
  - Tray balloon shows "Screenshot saved" + file name (or the error)
  - Tray menu: "Full screen to folder (F10)" and "Open screenshots folder"
  - Ctrl+E region capture unchanged
  - Republished to bin/Release/net10.0-windows/win-x64/publish

---

## 2026-12-10

- **Pushed the F10 update to GitHub** (`635c3bc`, merge `c5cfc56`)
  - This PC was 2 commits behind (27 Aug footer rewrite, done on another machine) — merged, not reset
  - `PreviewForm.vb` conflict: kept GitHub's Aug `BuildFooter` version (same path + Copy feature, cleaner, already in README); local May version dropped
  - Session log entries kept from both sides, in date order
  - Also committed `ScreenshotVB.sln`, `MainForm.resx`, `SelectorForm.resx`, `My Project/Application.myapp`, new `app.ico`
  - Left untracked on purpose: `app - Copy.ico`, `app2.ico`, `screenshot - Copy.ico`
- **Release v2.1.0 "F10 full-screen capture"** — now Latest; exe built fresh from the merged code
  - Built to a separate folder (`-o`) so the running tray app was not killed
- **Note:** the local `bin/Release/.../publish/ScreenshotVB.exe` is still the 29 Nov build (old May footer). Close the app and republish to match GitHub.

### Next Steps

- Republish the local exe when the app can be closed
- V2 roadmap unchanged: blur/redact, delay capture, window snap, recent screenshots in tray menu
