# EXECUTION ORDER

> **IMPORTANT:** Read all documentation files before executing any script.

## 1. Extract the scripts

The scripts are distributed in a `.zip` file.

1. Right-click the `.zip` file.
2. Click **Extract All...** and then **Extract**.

Do not run the scripts from inside the ZIP file. Always extract them first.

## 2. Open PowerShell as Administrator in the scripts folder

1. Open the extracted folder in **File Explorer**. It must be the folder that contains the `.ps1` files.
2. Click **File** (top left corner).
3. Click **Open Windows PowerShell**.
4. Click **Open Windows PowerShell as administrator**.
5. Accept the User Account Control (UAC) prompt.

The window title must say **Administrator: Windows PowerShell**, and the prompt must show the path of the folder, for example `PS C:\Users\your-user\Downloads\scripts>`.

**Note:** The **File** menu does not show these options in special locations such as "This PC" or "Quick access". Open a regular folder instead.

If the option is still not available:

1. Open the Start menu and type `PowerShell`.
2. Right-click **Windows PowerShell** and click **Run as administrator**.
3. Go to the scripts folder with `cd` and the folder path between quotes:

```powershell
cd "C:\Users\your-user\Downloads\scripts"
```

Do not use the trick of typing `powershell` in the File Explorer address bar. It opens PowerShell in the folder, but **without administrator privileges**, and the scripts require them.

## 3. Allow scripts to run in the current window

Windows blocks `.ps1` files by default, and a script cannot enable script execution by itself.

In the PowerShell window you just opened, run this command once:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

This only affects the current PowerShell window and is reset when you close it. Run all the following scripts from this same window.

## 4. Run the scripts in any order you prefer

Run each script, except `Reset.ps1`, in any order you prefer.

To run a script, type `.\` followed by the file name and press Enter. For example:

```powershell
.\general.ps1
```

Tip: type the first letters of the file name and press `Tab` to autocomplete it.

## 5. Run `Reset.ps1` last

`Reset.ps1` restarts your device to apply the changes, so leave it until the end.

Save your work before running it.