# GENERAL WINDOWS CONFIGURATION

## Overview

The `general.ps1` script applies several experimental Windows optimizations related to Microsoft Edge, hibernation and visual effects.

The modifications are intended to reduce background activity and disable unnecessary visual effects.

## 1. Microsoft Edge

The script modifies Microsoft Edge policies to disable:

- **Background Mode:** Prevents Microsoft Edge from continuing to run background processes after all browser windows have been closed.
- **Startup Boost:** Disables the feature that allows Microsoft Edge to start more quickly by keeping certain processes ready in the background.

These settings are applied through Windows Registry policies (`HKLM`), so they affect every user of the computer.

## 2. Hibernation

The script disables Windows hibernation using:

`powercfg /h off`

This removes the `hiberfil.sys` file from the system drive.

**Important:** Disabling hibernation also disables features that depend on the hibernation file, including Windows Fast Startup.

## 3. Windows Visual Effects

The script configures the visual effects available in Windows 10 under:

`System Properties → Performance Options → Visual Effects`

The intended configuration is:

| Visual effect | Configuration |
|---|---|
| Animate controls and elements inside windows | Disabled |
| Animate windows when minimizing and maximizing | Disabled |
| Animations in the taskbar | Disabled |
| Enable Peek | Disabled |
| Fade or slide menus into view | Disabled |
| Fade or slide ToolTips into view | Disabled |
| Fade out menu items after clicking | Disabled |
| Save taskbar thumbnail previews | Disabled |
| Show shadows under mouse pointer | Disabled |
| Show shadows under windows | Disabled |
| Show thumbnails instead of icons | Enabled |
| Show translucent selection rectangle | Enabled |
| Show window contents while dragging | Disabled |
| Slide open combo boxes | Disabled |
| Smooth-scroll list boxes | Disabled |
| Smooth edges of screen fonts | Enabled |
| Use drop shadows for icon labels on the desktop | Enabled |
| Use visual styles on windows and buttons | Disabled |

The script modifies Windows Registry settings associated with these visual effects. These settings are stored in `HKCU`, so they only apply to the Windows user account that runs the script.

Some visual changes may require signing out or restarting Windows before they become fully effective.

## 4. Limitations

- Microsoft Edge policies may behave differently depending on the installed browser version.
- Because the Edge settings are applied as policies, Microsoft Edge may display the message "Managed by your organization".
- The visual effects only apply to the user account that runs the script.
- Some visual effects may not update immediately after applying the modifications.
- Disabling hibernation removes functionality that depends on it.
- The expected behavior has only been tested on the hardware and software configuration specified in [compatibility.md](compatibility.md).
- Registry modifications may behave differently across Windows versions and configurations.

## Final note

This script is part of an experimental Windows optimization project.

**USE AT YOUR OWN RISK.**