# PowerShell Execution Policy Fix

This repository provides an easy-to-follow guide for fixing PowerShell script execution errors on Windows.

---

## What is PowerShell Execution Policy?

PowerShell Execution Policy is a security setting that controls the conditions under which PowerShell loads configuration files and runs scripts.

By default, Windows restricts running PowerShell scripts to protect your system from malicious code.

---

## Common Error

When running scripts or tools (like React, Node.js), you may see an error like:

File C:\Users\YourName\AppData\Roaming\npm\some-script.ps1 cannot be loaded because running scripts is disabled on this system.




---

## How to Fix

### Temporary Fix (Only for Current Session)

Run this command in PowerShell **before** running your script:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
Permanent Fix (For Current User Only)

Run this command once in PowerShell to allow scripts you write and trusted scripts to run:

Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -Force
Check Your Current Policy

To see your current execution policy settings, run:

Get-ExecutionPolicy -List



⚠️ Security Notes

Use the RemoteSigned policy to keep a balance between security and functionality.

Avoid using Unrestricted or Bypass permanently unless you understand the risks.

Always ensure you trust the scripts you are running.
