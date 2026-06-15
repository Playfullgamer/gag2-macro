# GAG 2 Macro - Setup Guide

This macro is written for **AutoHotkey v1.1**. Do not run it with AutoHotkey v2, because v2 uses different syntax and will not run this script correctly.

## Required Download

Install AutoHotkey **v1.1.37.02** or another v1.1 release.

Official links:

- AutoHotkey v1.1 download folder: https://www.autohotkey.com/download/1.1/
- Direct v1.1.37.02 installer: https://www.autohotkey.com/download/1.1/AutoHotkey_1.1.37.02_setup.exe
- AutoHotkey v1 documentation: https://www.autohotkey.com/docs/v1/
- Main AutoHotkey website: https://www.autohotkey.com/

## Install AutoHotkey

1. Open the direct installer link above.
2. Download `AutoHotkey_1.1.37.02_setup.exe`.
3. Run the installer.
4. If the installer asks what version to install, choose **Unicode 64-bit**.
5. Finish the install.
6. After install, `.ahk` files should run when double-clicked.

## Files That Must Stay Together

Keep these files/folders in the same macro folder:

- `Main.ahk`
- `settings.ini`
- `bin`
- `lib`

The macro stores your GUI settings and selected shop items in `settings.ini`.

## First Run

1. Open Roblox and join Grow a Garden 2.
2. Keep Roblox visible on your main monitor.
3. Open this macro folder.
4. Double-click `Main.ahk`.
5. The GUI should open.
6. Pick your plot and shop items.
7. Press **Save Settings**.
8. Press **Start F5** or use the `F5` hotkey.

## GUI Categories

Use the top category bar to switch sections:

- **Dashboard**: start/stop controls, plot, harvest mode, speed mode.
- **Seeds**: enable seed shop and choose seed items.
- **Gear**: enable gear shop and choose gear items.
- **Props**: enable props shop and choose props items.
- **Settings**: username, webhook, GUI color.
- **Info**: Discord and quick notes.

The active category lifts upward when selected.

## Shop Selection

Each shop category has its own enable toggle:

- Seeds page: `Enable seed shop`
- Gear page: `Enable gear shop`
- Props page: `Enable props shop`

Checked items are the only items the macro tries to buy. Unchecked earlier items may still be clicked only to advance deeper into the shop menu.

Green Bean has a small `Popup` checkbox beside it. Enable this only if you need the macro to cancel the Green Bean avatar/equip popup while buying seeds.

## Hotkeys

- `F5`: Start macro
- `F6`: Correct camera
- `F7`: Stop and exit
- `F8`: Test selected seed shop buying
- `F9`: Test selected gear shop buying
- `F10`: Test selected props shop buying

## Recommended Game Setup

For best consistency:

1. Use the same Roblox window size/resolution each time.
2. Keep the game on your main monitor.
3. Do not move the mouse or press movement keys while the macro is buying.
4. Let the macro close shop menus and return to Garden by itself.
5. If camera movement looks wrong, press `F6` once before starting.

## Restock Flow

When running, the macro can check shops on the 5-minute restock timing. If enabled and selected items exist, it runs shops in this order:

1. Seed shop
2. Gear shop
3. Props shop

After shop buying finishes, it returns to Garden, corrects the camera, clicks Garden again, and resumes farming if Harvest is enabled.

## Optional OCR

The script includes optional OCR support through `lib\Vis2.ahk`. If that file is missing or OCR is unavailable, the macro can still run, but notification-based detection may be skipped.

## Troubleshooting

### Double-clicking `Main.ahk` does nothing

AutoHotkey may not be installed, or Windows may not have `.ahk` files associated with AutoHotkey. Reinstall AutoHotkey v1.1 from the official v1.1 installer link above.

### The script opens in Notepad

Right-click `Main.ahk`, choose **Open with**, and select AutoHotkey. If AutoHotkey is not listed, reinstall AutoHotkey v1.1.

### The script gives syntax errors

You are probably running it with AutoHotkey v2. Install AutoHotkey v1.1 and run `Main.ahk` with v1.1.

### The macro clicks the wrong place

Use a consistent Roblox window size and keep Roblox on the main monitor. If the camera looks off, press `F6` for camera correction before starting.

### Text in Settings is hard to see

The current GUI uses dark text fields with light text. If colors look strange, go to Settings, move the GUI color slider, save settings, then reopen the macro.

## Discord

Discord Server:

https://discord.gg/atSADAc4aN
