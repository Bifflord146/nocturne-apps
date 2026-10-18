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
1. Open the **[latest release](../../releases/latest)** and, under **Assets**, download **`Nocturne-Setup-….exe`** (about 220 MB, with all five apps inside).
2. Run it. Windows will probably say **"Windows protected your PC"**, because the apps aren't code-signed. Click **More info › Run anyway**.
3. Tick the apps you want and click through.
   - It installs just for you: no admin password is needed.
   - The apps appear in the Start menu under **Nocturne**.
   - You can also add them to "Open with" for PDFs, spreadsheets and Word files. They're never made the default app.
4. **To add or remove an app later**, run Setup again and change the ticks.
5. **To uninstall everything**, go to Settings › Apps › **Nocturne** › Uninstall. Your passwords, documents and settings are kept.

Requirements: Windows 10 or 11, 64-bit.

<details>
<summary>Prefer no installer? Use the zips instead</summary>

Each app is also attached as its own zip, for example `Ledger-win-x64.zip`:
1. Before extracting, right-click the zip › **Properties** › tick **Unblock** › **OK**. This stops the "Windows protected your PC" warning.
2. Extract it somewhere permanent and run the `.exe` inside.
   - It adds itself to the Start menu the first time it runs.
   - To remove it, delete the folder.
</details>

## Good to know
- **Keyring:** the first start asks you to choose a master password. **There is no way to recover it if you forget it.** That's what keeps the vault safe.
- **Sundown:** repair works straight away. Splitting songs into stems needs a one-time engine install from inside the app (**Separation engine › Install**): about 4 GB with an NVIDIA graphics card, about 1 GB without one. Before that, install:
  - [Python 3.12](https://www.python.org/downloads/release/python-31210/) (tick "Add python.exe to PATH"; 3.13 and newer won't work yet);
  - ffmpeg: open PowerShell and run `winget install Gyan.FFmpeg`.
- **Ledger:** **Ask Ledger** (Ctrl+K) can answer questions about a sheet using Claude, if you save your own Anthropic API key in Keyring as `ANTHROPIC_API_KEY`. Everything else works without it.
- **Updating:** download the newest Setup and run it; it installs over the old version. Your data is kept separately in `%APPDATA%\Nocturne`, so it isn't lost.

## Licences
- Keyring, Vellum, Sundown and Inkwell are MIT-licensed.
- Ledger is GPL-3.0, because it's built on [HyperFormula](https://hyperformula.handsontable.com/). Its full source code is attached to every release as `Ledger-source.zip`.
