# SwiftUI iPhone Preview

Live SwiftUI preview inside an interactive iPhone 18 Pro chassis in VS Code.

## Features

- **Live updates:** Refreshes automatically as you edit `.swift` files or switch tabs.
- **Lightweight SwiftUI parser:** Supports `@State` integer variables, `Text("...")` with `\(varName)` interpolation, `.font(...)`, `.bold()`, `.foregroundColor(...)`, and interactive `Button("...")` actions.
- **iPhone 18 Pro simulator:** Includes Dark/Light mode, MagSafe charging toggle, Burgundy/Glacier/Silver/Black finishes, Dynamic Island expansion, and interactive hardware buttons.
- **Automatic fallback:** Falls back to a Markdown state preview if the webview service worker cannot initialize.

## Download & Install

1. Go to the [Releases](https://github.com/YOUR_USER/YOUR_REPO/releases/latest) page.
2. Download `swiftui-iphone-preview-0.0.1.vsix`
3. Open **VS Code** and install it using either method:
   - **UI:** Open **Extensions** (`Ctrl+Shift+X` / `Cmd+Shift+X`), click **`...` (Views and More Actions)** → **Install from VSIX...**, and select the downloaded file.
   - **Terminal:**
     ```bash
     code --install-extension swiftui-iphone-preview-0.0.1.vsix
     ```
    
4. Reload VS Code if prompted.

