# Helm

Helm is a household-finance app for your own computer: spending and budgets (Ledger), investments
(Meridian) and federal taxes (Harbor) in one place. Your data stays on your computer. There's no account,
no cloud and no tracking.

> **Helm is not financial, investment, tax or legal advice.** Its figures and tax estimates can be wrong
> or incomplete. Check anything important with a qualified professional before acting on it.

## Download

- **Windows 10 or 11:** [download Helm-Windows-Setup.exe](https://github.com/flemingkenneth-maker/helm-releases/releases/latest/download/Helm-Windows-Setup.exe)
- **Mac** (Apple silicon or Intel, macOS 11 or later): [download Helm-Mac.zip](https://github.com/flemingkenneth-maker/helm-releases/releases/latest/download/Helm-Mac.zip)

Each link downloads the newest version. On the [Releases](../../releases/latest) page, ignore the files ending
in `.sha256`: they're checksums Helm uses to check its updates, not something to open.

## Install on a Mac

1. Double-click the downloaded zip. It becomes **Helm**.
2. Drag **Helm** into your **Applications** folder.
3. Open Helm. The first time, macOS says it can't check Helm for malicious software (Helm isn't
   registered with Apple yet). Click **Done**, not Move to Trash.
4. Open **System Settings → Privacy & Security**, scroll down, and next to *"Helm" was blocked* click
   **Open Anyway**. Confirm with your password or Touch ID, then click **Open**.

You only do this once. Helm opens normally after that, and updates install themselves.

## Install on Windows

1. Run the downloaded `Helm-Windows-Setup.exe`.
2. Windows may show **"Windows protected your PC"** (Helm isn't signed yet). Click **More info → Run anyway**.
3. Follow the installer. Helm appears in the Start menu.

## Getting started

- Start in **Sample Finances**: a made-up household with every page filled in, so you can see what
  Helm does.
- Switch to **My Finances** when you're ready. It starts empty. Add documents (statements, tax forms,
  CSV downloads) and Helm reads them for you; you check the figures before anything is saved.

## Updates

Helm checks this page once a day. When there's a new version it shows **"Helm x.y.z is available"**. Click
**Install and restart**. Your data isn't touched. You can turn this off in **Settings → Updates**.

## Your data

| | Mac | Windows |
|---|---|---|
| Helm's data | `~/Library/Application Support/Helm` | `%APPDATA%\Helm` |
| Your documents (the Vault) | `~/Documents/Helm/Vault` | `Documents\Helm\Vault` |

**Back up now and then:** Settings → Backup & restore saves everything to one `.helmbackup` file,
optionally locked with a password. Keep it on another drive.

To remove Helm, delete the app (Mac) or uninstall it (Windows). Your data folders stay until you delete them.

## Questions or problems

Ask the person who sent you this link.
