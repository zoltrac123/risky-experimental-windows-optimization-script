# Risky Experimental Windows Optimization Script

> **⚠️ EXPERIMENTAL SOFTWARE AND AGGRESSIVE MODIFICATIONS**
>
> **DO NOT RUN THESE SCRIPTS IF YOU DO NOT UNDERSTAND WHAT THEY DO.**
>
> **READ ALL DOCUMENTATION (`.md` FILES) BEFORE EXECUTING ANYTHING.**

## About

This repository contains a collection of experimental and aggressive Windows optimization scripts.

The scripts modify several aspects of Windows, including system services, registry entries, scheduled tasks, Microsoft Edge components and general system settings.

These modifications are intended to reduce background activity and resource consumption. However, they may also affect normal Windows functionality.

This is **not a general-purpose optimization tool**.

## Documentation

Read every one of these files before running any script:

- [RISKS.md](RISKS.md)
- [compatibility.md](compatibility.md)
- [known-issues.md](known-issues.md)
- [execution-order.md](execution-order.md)
- [services.md](services.md)
- [regedit.md](regedit.md)
- [winupdate.md](winupdate.md)
- [general-info.md](general-info.md)

Each script has its own documentation file that explains exactly what it does.

## Tested configuration

The scripts have only been tested on the following hardware and software configuration:

| Component             | Tested configuration        |
| --------------------- | --------------------------- |
| Laptop                | Dell Inspiron 14 3442       |
| CPU                   | Intel Core i3-4005U         |
| RAM                   | 4 GB Samsung DDR3L          |
| GPU                   | Intel HD Graphics 4400      |
| Storage               | ADATA SU650 240 GB SATA SSD |
| BIOS                  | Dell BIOS A09               |
| Operating system      | Windows 10 Home 22H2        |
| OS build              | 19045.6466                  |
| Intel graphics driver | 20.19.15.5171               |

**Compatibility with other hardware, Windows editions, builds or configurations has not been established.**

Testing on one machine does not guarantee that the scripts will behave identically on another.

## Risks and warnings

These scripts may cause, among other things:

- Windows features or applications to stop working.
- Microsoft Store-related functionality to malfunction.
- Windows Update functionality to become unavailable or unreliable.
- The computer to stop receiving Windows security updates.
- Microsoft Defender or other security-related functionality to be affected.
- Services to become unavailable or behave unexpectedly.
- System instability, application errors or unexpected behavior.
- Difficulties reverting certain modifications.

Some modifications may be difficult to reverse manually.

See [RISKS.md](RISKS.md) for more information.

## How to run

1. Read **ALL** the documentation files listed above.
2. Download `scripts.zip` and extract it.
3. Follow the instructions in [execution-order.md](execution-order.md).

All scripts must be run in **Windows PowerShell as Administrator**.

## Before running

- Understand what each script does.
- Do not assume that the scripts are compatible with your system.
- Make sure you understand the potential consequences before proceeding.

## Disclaimer

This project is provided **AS IS**, without any warranty or guarantee of functionality.

The author is not responsible for problems resulting from the use, modification or execution of these scripts.

By using this project, you acknowledge that it is experimental software and that you are responsible for understanding the modifications before applying them.

## Author

**Made by zoltrac123**

Experimental project. Use at your own risk.
