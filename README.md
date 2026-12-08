# PrinterForge for Windows

PrinterForge is a Shopify app that prints a pick & pack slip for every new order on your own printer. This page holds the installer for its Windows program, which receives the slips and sends them to your printer.

**Download:** [PrinterForgeSetup.exe](https://github.com/natefullmer-git/printerforge-windows/releases/latest/download/PrinterForgeSetup.exe)

The easiest way to set up is from the app: in Shopify, open PrinterForge, go to **Printer settings**, and click **Download for Windows**. The same page gives you the connection code. Keep your connection code private.

## What you need

- Windows 10 (version 1809 or later) or Windows 11, on a standard 64-bit PC.
- Your printer already installed in Windows.
- An internet connection. If a Windows component called Microsoft Edge WebView2 is missing, the installer adds it for you.
- No administrator rights. PrinterForge installs for the current Windows user only.

## "Windows protected your PC"

The installer is not code-signed, so Windows may show "Windows protected your PC." Only continue if you downloaded it through PrinterForge in Shopify or from this exact page: `github.com/natefullmer-git/printerforge-windows`.

Check that your download matches the published file. Open PowerShell and run:

```powershell
Get-FileHash "$HOME\Downloads\PrinterForgeSetup.exe"
```

The result must match the SHA-256 on the release page for the version you downloaded (see [Releases](https://github.com/natefullmer-git/printerforge-windows/releases)). If it matches and Windows offers **More info**, click it, then **Run anyway**.

If the fingerprint does not match, if Windows reports a threat, or if your organization blocks the install, stop and email support@printerforge.app.

## Help

Email support@printerforge.app

This repository only holds the installer. Issues and pull requests are not monitored.

Copyright PrinterForge LLC. All rights reserved.
