# Nocturne apps

Five free Windows desktop apps. They're all local: no accounts, no cloud, and your files stay on your PC.

**[⬇ Download from the latest release](../../releases/latest)**

| App | What it is |
|---|---|
| **Keyring** | Password manager: logins, API keys, cards, Wi-Fi, two-factor codes, secure notes. Encrypted on your PC. Lives in the tray; **Ctrl+Alt+K** opens quick access. |
| **Vellum** | PDF viewer, editor and signer: fill forms, mark up, rearrange pages, and sign with a real digital signature. |
| **Ledger** | Excel-style spreadsheets. Opens and saves real `.xlsx` files, with formulas, sorting, filters, and crash recovery. |
| **Sundown** | Splits a song into stems (vocals, drums, bass, other) and repairs recordings: hum, hiss, rumble, clipping. |
| **Inkwell** | Word-style word processor. Opens and saves real `.docx` files. |

## Install
1. Open the **[latest release](../../releases/latest)** and, under **Assets**, download the zip for each app you want, for example `Ledger-win-x64.zip`.
2. Right-click the zip › **Extract All…**, and put the folder somewhere permanent, such as `Documents\Apps`.
3. Open the folder and double-click the app (`Ledger.exe`, and so on).
   - Windows may say **"Windows protected your PC"**, because the apps aren't code-signed. Click **More info › Run anyway**. It only asks the first time.
4. Each app adds itself to the Start menu under **Nocturne** the first time it runs.

Requirements: Windows 10 or 11, 64-bit.

## Good to know
- **Keyring:** the first start asks you to choose a master password. **There is no way to recover it if you forget it.** That's what keeps the vault safe.
- **Sundown:** repair works straight away. Splitting songs into stems needs a one-time engine install from inside the app (**Separation engine › Install**): about 4 GB with an NVIDIA graphics card, about 1 GB without one. Before that, install:
  - [Python 3.12](https://www.python.org/downloads/release/python-31210/) (tick "Add python.exe to PATH"; 3.13 and newer won't work yet);
  - ffmpeg: open PowerShell and run `winget install Gyan.FFmpeg`.
- **Ledger:** **Ask Ledger** (Ctrl+K) can answer questions about a sheet using Claude, if you save your own Anthropic API key in Keyring as `ANTHROPIC_API_KEY`. Everything else works without it.
- **Inkwell:** to open `.docx` files in Inkwell, right-click one › **Open with › Choose another app**, then browse to `Inkwell.exe`.
- **Updating:** download the new zip and replace the old folder. Your data is kept separately in `%APPDATA%\Nocturne`, so it isn't lost.

## Licences
- Keyring, Vellum, Sundown and Inkwell are MIT-licensed.
- Ledger is GPL-3.0, because it's built on [HyperFormula](https://hyperformula.handsontable.com/). Its full source code is attached to every release as `Ledger-source.zip`.
