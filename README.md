# Nocturne apps

Five free Windows desktop apps. They're all local: no accounts, no cloud, and your files stay on your PC.

**[⬇ Download from the latest release](../../releases/latest)**

| App | What it is |
|---|---|
| **Lockbox** | Password manager and authenticator: logins, API keys, cards, Wi-Fi, secure notes, and two-factor (2FA) codes with a PIN and Windows Hello, shown beside the login they belong to. Encrypted on your PC. Lives in the tray; **Ctrl+Alt+K** opens quick access. Replaces Keyring and keeps its vault. |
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
- **Lockbox:** the first start asks you to choose a master password. **There is no way to recover it if you forget it.** That's what keeps the vault safe.
  - **Had Keyring?** Lockbox replaces it. Your vault, master password and settings carry over as they are; Setup (or the automatic update) removes Keyring and starts Lockbox in its place. With the zips: quit Keyring (tray icon › Quit), start Lockbox, then delete Keyring's folder.
  - Two-factor codes: tray icon › **Two-factor codes**. They have their own PIN, and can use Windows Hello. Import from Aegis, 2FAS or a Google Authenticator export, or scan a QR code on screen.
- **Sundown:** sets itself up.
  - The first time it starts, it installs **ffmpeg** in the background if your PC doesn't have it.
  - Splitting songs into stems needs a one-time engine install from inside the app (**Separation engine › Install**): about 4 GB with an NVIDIA graphics card, about 1 GB without one. It installs **Python 3.12** first if needed.
  - Both are installed for you only, with no admin password.
- **Ledger:** **Ask Ledger** (Ctrl+K) can answer questions about a sheet using Claude, if you save your own Anthropic API key in Lockbox as `ANTHROPIC_API_KEY`. Everything else works without it.
- **Updates are automatic** for apps installed with Setup:
  - The apps check this page every few hours and download a new version in the background.
  - They ask once: **Restart and update**, or **Later**. Later means it installs by itself when you close the app.
  - Your data is kept separately in `%APPDATA%\Nocturne`, so nothing is lost.
  - The zip versions don't update themselves; download the new zip instead.

## Licences
- Lockbox, Vellum, Sundown and Inkwell are MIT-licensed.
- Ledger is GPL-3.0, because it's built on [HyperFormula](https://hyperformula.handsontable.com/). Its full source code is attached to every release as `Ledger-source.zip`.
