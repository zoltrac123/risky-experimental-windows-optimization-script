# KNOWN ISSUES

This document lists issues and unexpected behavior observed during testing of this project.

Issues are documented according to the specific hardware and software configuration on which they were reported.

An issue observed on one system does not necessarily occur on other systems.

## 1. Tested system

The following issues were observed on my Dell Inspiron 14 3442.

See `COMPATIBILITY.md` for the complete hardware and software configuration.

## 2. Confirmed issues on the tested system

### 2.1. Windows Camera

- **Issue:** The built-in Camera application does not open.
- **Status:** Observed.
- **Cause:** Unknown.

### 2.2. Windows Calculator

- **Issue:** The built-in Calculator application does not open.
- **Status:** Observed.
- **Cause:** Unknown.

### 2.3. Microsoft Store

- **Issue:** Microsoft Store does not download applications.
- **Status:** Observed.
- **Cause:** Unknown.

### 2.4. State Repository database corruption

- **Issue:** The Windows State Repository database (`.srd`), which uses SQLite, became corrupted.
- **Status:** Observed.
- **Cause:** Unknown. It has not been established whether this was caused by the project's modifications or another factor.

## 3. Unknown application compatibility

The behavior of other built-in Windows applications and third-party applications has not been fully investigated.

No conclusions can currently be made about whether other applications are affected.

## 4. Issue reporting

If additional users test this project and encounter unexpected behavior, their reports may be documented here.

Whenever possible, reports should include:

- Windows edition, version and build.
- Hardware configuration.
- A description of the issue.
- The affected application or Windows component.
- Whether the issue can be reproduced.
- Any relevant error messages.

Issues reported on other systems should be documented separately from issues observed on the original testing machine.

## 5. Important notes

- These issues were observed on my Dell Inspiron 14 3442.
- Their causes have not necessarily been identified.
- It has not been established whether every issue was caused by this project's modifications.
- Issues may differ between Windows versions, hardware configurations and installed applications.
- This document will be updated as additional testing and reports become available.