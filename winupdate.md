# WINDOWS UPDATE AND TELEMETRY RESTRICTIONS

> **IMPORTANT: This project applies aggressive modifications to Windows Update and telemetry components. These changes may affect the normal operation of Windows.**

## 1. Overview

This project includes several modifications intended to restrict Windows Update activity and reduce Windows telemetry.

These modifications involve:

- Windows Update-related services.
- Service startup configuration.
- Windows Registry policies.
- Windows Update pause settings.
- Telemetry-related scheduled tasks.
- A scheduled maintenance task that reapplies certain modifications every 90 minutes.

The purpose is to maintain the intended configuration and reduce background activity associated with Windows Update and telemetry.

## 2. Windows Update services

The project targets the following Windows Update-related services:

| Service name | Description |
|---|---|
| `wuauserv` | Windows Update |
| `UsoSvc` | Update Orchestrator Service |
| `DoSvc` | Delivery Optimization |

These services are subject to restrictions as part of the project's Windows Update modifications.

The intended configuration is to keep these services disabled.

### 2.1. WaaSMedicSvc is not modified

`WaaSMedicSvc` (Windows Update Medic Service) is **intentionally not modified** by this project. It is a protected service, and modifying it would be problematic. It is not included in the 90-minute scheduled task or in any other restriction applied by the project.

Its startup type is listed as Manual in [services.md](services.md).

Because this service is left untouched, it may re-enable Windows Update-related services or settings. If that happens, they may remain active until the next execution of the 90-minute scheduled task (see section 5), which disables the services it targets again.

## 3. Telemetry services

The project also targets the following telemetry-related services:

| Service name | Description |
|---|---|
| `DiagTrack` | Connected User Experiences and Telemetry |
| `dmwappushservice` | Device Management Wireless Application Protocol (WAP) Push message Routing Service |

These services are configured to remain disabled.

Their startup configuration is periodically reapplied by the scheduled task.

## 4. Windows Update Registry modifications

The project modifies several Windows Registry values associated with Windows Update pause settings.

The relevant registry path is:

`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\WindowsUpdate\UX\Settings`

The modified values include:

| Registry value | Purpose |
|---|---|
| `FlightSettingsMaxPauseDays` | Controls the maximum number of days available for pausing updates. |
| `PauseUpdatesStartTime` | Defines the beginning of the general update pause. |
| `PauseUpdatesExpiryTime` | Defines the expiration of the general update pause. |
| `PauseFeatureUpdatesStartTime` | Defines the beginning of the feature updates pause. |
| `PauseFeatureUpdatesEndTime` | Defines the expiration of the feature updates pause. |
| `PauseQualityUpdatesStartTime` | Defines the beginning of the quality updates pause. |
| `PauseQualityUpdatesEndTime` | Defines the expiration of the quality updates pause. |

These modifications are intended to configure Windows Update to remain paused until 2040.

**Note:** These registry modifications are separate from the 90-minute scheduled task.

## 5. Scheduled maintenance task — 90-minute interval

The project uses a scheduled task configured to execute every 90 minutes.

Its purpose is to periodically reapply selected Windows Update and telemetry restrictions.

This helps maintain the intended configuration if some of the affected settings change between executions.

### 5.1. Services

The task targets the following services:

- `wuauserv`
- `UsoSvc`
- `DoSvc`
- `DiagTrack`
- `dmwappushservice`

For each service, the task attempts to:

1. Stop the service.
2. Set its startup type to Disabled.
3. Set its registry `Start` value to `4`.

### 5.2. Telemetry policy

The task creates or accesses the following registry path:

`HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\DataCollection`

It then sets:

| Registry value | Type | Data |
|---|---|---:|
| `AllowTelemetry` | DWORD | `0` |

This is intended to configure Windows telemetry to its minimum policy level supported by the system.

### 5.3. Disabled telemetry scheduled tasks

The task attempts to disable the following scheduled tasks:

| Scheduled task | Purpose |
|---|---|
| `\Microsoft\Windows\Application Experience\Microsoft Compatibility Appraiser` | Application compatibility and diagnostic data collection. |
| `\Microsoft\Windows\Application Experience\ProgramDataUpdater` | Application Experience data collection. |
| `\Microsoft\Windows\Customer Experience Improvement Program\Consolidator` | Customer Experience Improvement Program data collection. |
| `\Microsoft\Windows\Customer Experience Improvement Program\UsbCeip` | USB-related Customer Experience data collection. |

These tasks are targeted to reduce telemetry-related background activity.

## 6. Expected behavior

After applying the project's modifications, the intended behavior includes:

- `wuauserv` and `UsoSvc` remaining disabled.
- Delivery Optimization (`DoSvc`) remaining disabled.
- `WaaSMedicSvc` left unmodified (see section 2.1).
- Windows Update pause settings configured until 2040.
- Telemetry-related services remaining disabled.
- The specified telemetry scheduled tasks remaining disabled.
- The `AllowTelemetry` policy configured to `0`.
- Selected service and telemetry restrictions being reapplied every 90 minutes.

The scheduled task is intended to maintain these settings through periodic execution.

Between executions of the task, some restrictions may be temporarily reverted (see section 7).

## 7. Potential consequences

These modifications may affect normal Windows functionality.

Potential consequences include:

- Windows Update becoming unavailable.
- Automatic updates being restricted.
- Update-related components malfunctioning.
- Delivery Optimization becoming unavailable.
- Some Windows maintenance or servicing operations failing.
- Windows components depending on affected services malfunctioning.
- Telemetry-related functionality becoming unavailable or behaving differently.
- Windows Update-related services being re-enabled between executions of the scheduled task (for example, by `WaaSMedicSvc`, which is not modified by the project), until the task runs again.

Other Windows components and applications may also be affected by these changes.

## 8. Reversibility

Reverting these modifications may require manually restoring:

- Windows Update service startup configurations.
- Windows Update-related registry values.
- Telemetry service configurations.
- Telemetry policy registry values.
- Disabled scheduled tasks.
- Other modifications applied by the project's scripts.

`WaaSMedicSvc` is not modified by the project, so it does not need to be restored.

The 90-minute scheduled task may reapply its modifications after they have been manually changed.

Disabling or removing the scheduled task may therefore be necessary before attempting to restore the original configuration.

Not every modification is necessarily documented in this file.

## 9. Important notes

- The 90-minute scheduled task only reapplies the modifications configured within it.
- `WaaSMedicSvc` is not modified by the project and is not included in that task.
- The Windows Update pause registry modifications are separate from the scheduled task.
- Actual behavior may depend on Windows configuration, permissions and successful task execution.
- These modifications have only been tested on the hardware and software configuration documented in [compatibility.md](compatibility.md).

## Final warning

**DO NOT EXECUTE THESE SCRIPTS IF YOU DO NOT UNDERSTAND WHAT THEY DO.**

Read all documentation files before proceeding.

**USE AT YOUR OWN RISK.**
