<div align="center">

# Macroblock

**Visual block-based desktop automation for Windows without writing code.**

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-black)
![Language](https://img.shields.io/badge/Python-3.11%2B-black)
![License](https://img.shields.io/badge/License-MIT-black)

<img src="Demo.png" alt="Macroblock interface showing connected visual automation blocks" width="800">

</div>

## What it does

- **Visual block canvas:** Snap colorful action blocks together to build automated mouse, keyboard, and flow control workflows.
- **Local and private execution:** Keep all scripts, coordinates, and typed text entirely on your local machine.
- **System triggers and integration:** Launch applications, open web addresses, run inline PowerShell commands, and wait for file events.
- **Built-in emergency stop:** Hold the Escape key for 0.5 seconds at any time to abort running automations immediately.

## Quick start

Run Macroblock from source using Python 3.11 or newer:

```powershell
git clone https://github.com/IamOumarIbrahim/macroblock-visual-automation.git
cd macroblock-visual-automation
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m macroblock
```

Run test suite:

```powershell
.\.venv\Scripts\python.exe -m pytest
```

## Usage

Control the visual canvas and block execution using intuitive mouse and keyboard shortcuts.

| Action | Shortcut or Control | Description |
|---|---|---|
| Move stack or block | Drag handle | Reposition connected blocks across the canvas |
| Add new block | Add Block button | Insert blocks from the palette onto the canvas |
| Duplicate block | Alt + Click | Clone selected blocks and parameters |
| Record keystrokes | Red record dot | Capture key chords without global hooks |
| Pan and zoom | Space + Drag / Ctrl + Scroll | Navigate large automation graphs |
| Emergency stop | Hold Esc for 0.5s | Abort running workflows instantly |

<details>
<summary>Installation wizard and developer notes</summary>

- **Pre-built installer:** Download the setup wizard from [Releases](https://github.com/IamOumarIbrahim/macroblock-visual-automation/releases).
- **Saved files:** Workflows are stored locally as versioned `.mbk` files in JavaScript Object Notation (JSON) format.
- **Permissions:** Macroblock requests administrator permissions on startup to interact reliably with elevated desktop windows.

</details>

## License

Released under the [MIT License](LICENSE).
