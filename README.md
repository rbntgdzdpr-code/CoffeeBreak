[README.md](https://github.com/user-attachments/files/29909768/README.md)
# Coffee Break ☕

A lightweight macOS menu bar utility that keeps your Mac awake for a user-defined duration. Available as a **native Swift App Store version** and a **Python dev version**.

## Two Versions

| | App Store Version (Swift) | Dev Version (Python) |
|---|---|---|
| **Location** | `CoffeeBreak/` | `src/` |
| **Language** | Swift / SwiftUI | Python / rumps |
| **Sleep API** | IOPMAssertion (native) | caffeinate CLI |
| **Sandbox** | Yes (App Store safe) | No (full system access) |
| **Presentation Mode** | No (sandbox restriction) | Yes (DND, screensaver, hot corners) |
| **Distribution** | Mac App Store | Direct download / py2app |
| **First-launch guide** | Yes (onboarding popup) | No |

## Features

- **Menu Bar App** — lives in the macOS toolbar with a coffee cup icon, no Dock icon; **red** background when idle, **green** when a timer is running
- **Flexible Duration** — choose from 30 minutes to 5 hours in 15-minute intervals
- **5 Power Modes** — Auto-Detect, Battery, Battery (Screen On), Power Adapter, Power Adapter (Display Off)
- **Independent options** — **Keep VPN / network alive** (idle + system sleep prevention) and **Allow display to sleep** can each be on or off, separately
- **Turn Display Off Now** — while a timer is running, dim the screen immediately (`pmset displaysleepnow`) when your options allow display sleep
- **Auto-Detect** — automatically applies the best settings based on your current power source
- **Live Countdown** — progress bar and timer in the popover
- **First-Launch Onboarding** — 3-page walkthrough popup explaining how to use the app
- **Persistent Settings** — remembers your chosen power mode across sessions

## Power Modes

| Mode | What Stays Awake | Best For |
|------|------------------|----------|
| **Auto-Detect** (default) | Based on power source | Set it and forget it |
| **On Battery** | System (display sleeps) | Long tasks, save battery |
| **On Battery (Screen On)** | System + Display | Reading or presenting on battery |
| **On Power Adapter** | Display + System + Disk | Full prevention while plugged in |
| **On Power Adapter (Display Off)** | System + Disk | Long downloads, screen can sleep |

**Options (below power modes):** turn on **Keep VPN / network alive** for VPN/background networking without changing display behavior; turn on **Allow display to sleep** to remove display sleep prevention from your power mode (e.g. let the screen sleep on Adapter). You can use either, both, or neither.

## App Store Version (Swift)

### Quick Start

```bash
cd CoffeeBreak/
xcodegen generate
open CoffeeBreak.xcodeproj
```

Then in Xcode: **Cmd+R** to build and run.

See [CoffeeBreak/BUILD_GUIDE.md](CoffeeBreak/BUILD_GUIDE.md) for full build, test, and App Store submission instructions.

### Onboarding Popup

On first launch, a 3-page walkthrough appears:
1. **Welcome** — app icon, tagline, description
2. **How It Works** — 4 feature cards with icons
3. **Get Started** — step-by-step tips + power mode reference

Users can revisit the guide anytime via the **?** button in the menu bar popover.

### Menu bar vs Dock

The App Store build is a **menu bar only** app (no Dock icon). You interact via the **coffee cup** in the menu bar (top right).

**If the cup is missing:** macOS does **not** guarantee a single “overflow” button for third‑party menu bar icons. When the bar is crowded or the screen is narrow (e.g. notched MacBooks), extras can be pushed off-screen. Try: hold **⌘ Command** and **drag** the coffee cup **left** (toward the Apple menu) so it stays visible; in **System Settings → Control Center**, set built‑in items (Wi‑Fi, Sound, etc.) to show **only in Control Center** to free space; unplug/replug displays or log out/in if the bar glitched after a display change. Coffee Break also refreshes its menu bar item when the screen layout changes.

### VPN disconnects when I use Lock Screen (⌃⌘Q)

Coffee Break prevents **sleep** (via Apple’s IOPMAssertion APIs). **Lock Screen** is a different action: the session locks, and **many VPN clients disconnect on purpose** when you lock (security or product policy). This app **cannot** override your VPN software.

**If you need the screen off but VPN up:** avoid Lock Screen — use **Allow display to sleep** and/or **Turn Display Off Now** in Coffee Break while **Keep Awake** is running, or shorten **Displays sleep** in **System Settings → Lock Screen / Battery**. Check your VPN app for **reconnect**, **disconnect on sleep/lock**, or IT policy.

### App Store Submission

**Mac App Store v1.0.0** (sandboxed) — step-by-step guide:

- **[CoffeeBreak/APP_STORE_SUBMISSION.md](CoffeeBreak/APP_STORE_SUBMISSION.md)** — archive, upload, App Store Connect checklist
- **[CoffeeBreak/APP_STORE_METADATA.md](CoffeeBreak/APP_STORE_METADATA.md)** — listing copy, keywords, screenshots
- **[docs/privacy.html](docs/privacy.html)** — privacy policy (host at a public URL)

```bash
bash scripts/archive_appstore.sh --open   # builds with CoffeeBreak App Store scheme
```

Direct download (DMG/PKG) stays at **v1.3.9** with the standard **CoffeeBreak** scheme.

**Prerequisites:**
- macOS 13.0+ (Ventura)
- Xcode 16+
- Apple Developer Account ($99/year) — [enroll here](https://developer.apple.com/programs/enroll)

## Dev Version (Python)

### Quick Start

```bash
./scripts/run.sh
```

Or manually:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 scripts/create_icon.py
python3 src/coffee_break.py
```

The Python version includes Presentation Mode (DND, screensaver off, hot corners off) which requires full system access and cannot be sandboxed for the App Store.

## Project Structure

```
MAC Coffe break/
├── CoffeeBreak/                       # App Store version (Swift/SwiftUI)
│   ├── project.yml                    # xcodegen spec
│   ├── CoffeeBreak.xcodeproj/        # Xcode project (generated)
│   ├── CoffeeBreak/
│   │   ├── CoffeeBreakApp.swift      # @main entry, MenuBarExtra
│   │   ├── Info.plist
│   │   ├── CoffeeBreak.entitlements
│   │   ├── Assets.xcassets/          # App icons (all sizes)
│   │   ├── Models/
│   │   │   ├── PowerMode.swift       # Power modes + IOPMAssertion mapping
│   │   │   └── Duration.swift        # Duration options
│   │   ├── Services/
│   │   │   ├── SleepPreventionManager.swift  # IOKit assertions
│   │   │   ├── PowerSourceMonitor.swift      # AC/Battery detection
│   │   │   └── CountdownTimer.swift          # Timer engine
│   │   └── Views/
│   │       ├── MenuBarView.swift     # Main popover UI
│   │       └── OnboardingView.swift  # First-launch walkthrough
│   ├── APP_STORE_METADATA.md
│   └── BUILD_GUIDE.md
│
├── src/                               # Dev version (Python)
│   └── coffee_break.py
├── .cursor/rules/                     # Cursor rules (dmg-release.mdc, pkg-release.mdc)
├── VERSION                            # App marketing version (single source of truth)
├── scripts/                           # Dev tools (package.sh, build_installer.sh, sync-version.sh)
├── docs/                              # Session logs, versioning, archive
│   └── VERSIONING.md                  # MAJOR.MINOR.PATCH rules + release workflow
├── ROADMAP.md
└── README.md
```

### Versioning

Releases use **semantic versioning** starting at **1.0.0**. Every shipping change bumps the version (see [docs/VERSIONING.md](docs/VERSIONING.md)): PATCH for small fixes (rolls at `.9` to the next MINOR), MINOR for larger features (rolls at `.9` to the next MAJOR).

**DMG builds:** edit root **`VERSION`**, sync with **`scripts/sync-version.sh`**, then run **`bash scripts/package.sh`** from the repo root. The installer is **`dist/CoffeeBreak-<VERSION>.dmg`**. The script **keeps at most three** versioned DMGs in **`dist/`** (highest versions only; see [docs/VERSIONING.md](docs/VERSIONING.md)). After changes to the Swift app, **`VERSION`**, **`Info.plist`**, or packaging scripts, run **`package.sh`** so **`dist/`** stays current ([`.cursor/rules/dmg-release.mdc`](.cursor/rules/dmg-release.mdc)).

**PKG builds:** run **`bash scripts/build_installer.sh`** for **`dist/CoffeeBreak-<VERSION>.pkg`**. The script **keeps at most two** versioned PKGs in **`dist/`** ([`.cursor/rules/pkg-release.mdc`](.cursor/rules/pkg-release.mdc)).

**Open at Login:** In the app’s menu bar popover, enable **Open at Login** so Coffee Break starts when you sign in (macOS registers it under **System Settings → General → Login Items**).

## Roadmap

See [ROADMAP.md](ROADMAP.md) for current sprint, backlog, and recently completed items.
