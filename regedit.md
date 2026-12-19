# WINDOWS REGISTRY MODIFICATIONS

## Overview

This project modifies several Windows Registry entries as part of its optimization process.

Due to the number of modifications and the lack of a complete inventory, I have not included an exhaustive list of every modified registry key and value.

This document describes the registry changes made by winupdate.ps1

This document describes the main registry modifications I have identified.

## 1. Windows Update modifications

The project modifies registry entries related to Windows Update pause configuration.

The main modifications involve the following registry values:

| Registry value | Purpose |
|---|---|
| `FlightSettingsMaxPauseDays` | Controls the maximum number of days available for pausing Windows Updates. |
| `PauseUpdatesStartTime` | Defines the start date and time of the general update pause. |
| `PauseUpdatesExpiryTime` | Defines the expiration date and time of the general update pause. |
| `PauseFeatureUpdatesStartTime` | Defines the start of the feature updates pause. |
| `PauseFeatureUpdatesEndTime` | Defines the expiration of the feature updates pause. |
| `PauseQualityUpdatesStartTime` | Defines the start of the quality updates pause. |
| `PauseQualityUpdatesEndTime` | Defines the expiration of the quality updates pause. |

The registry path associated with these settings is:

`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\WindowsUpdate\UX\Settings`

These modifications are intended to configure Windows Update to remain paused until 2040.

The exact implementation and values are not documented here.

**Important:** Modifying these registry entries does not guarantee that Windows Update will remain paused indefinitely. Behavior may vary depending on the Windows version, build and update policies.

## 2. Windows services startup configuration

The project modifies the `Start` registry value associated with Windows services.

The startup configuration values used are:

| Startup configuration | Registry value |
|---|---:|
| Automatic | 2 |
| Manual | 3 |
| Disabled | 4 |

These values are applied according to the intended startup configuration of each service.

The corresponding registry path follows this structure:

`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\[ServiceName]`

The `Start` value is located inside each service's respective registry key.

See `SERVICES.md` for the expected final startup configuration of the services.

## 3. Other registry modifications

Additional registry modifications may exist throughout the project.

I may have modified other registry entries that are not currently included in this document.

I cannot guarantee that every modification has been identified or documented.

## 4. Limitations

- This document is not a complete registry modification inventory.
- Some registry modifications may not be explicitly documented.
- Registry configurations may behave differently across Windows versions, builds and editions.
- The listed Windows Update settings do not guarantee that updates will remain paused until the specified date.
- Reverting registry modifications may require additional work.
- The expected behavior has only been tested on the hardware and software configuration specified in `COMPATIBILITY.md`.

## Final note

The registry modifications described in this document are part of an experimental Windows optimization project.

Do not assume that the listed entries represent every registry change performed by the scripts.

**USE AT YOUR OWN RISK.**
