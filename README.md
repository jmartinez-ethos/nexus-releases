# Norbit

Notes and planning for Ethos. This page is where you download the Norbit app.

## ⬇️ [Download the latest version](https://github.com/jmartinez-ethos/norbit-releases/releases/latest)

That link opens the newest release. Its page has a download link for each kind of computer. If you'd rather pick the file yourself, look under **Assets** for the one that matches your computer:

| Your computer | File to download (the version number changes) |
|---|---|
| **Windows** | `Norbit_x.y.z_x64-setup.exe` |
| **Mac with Apple chip** (M1, M2, M3, M4…) | `Norbit_x.y.z_aarch64.dmg` |
| **Mac with Intel chip** | `Norbit_x.y.z_x64.dmg` |

**Not sure which Mac you have?** Apple menu → About This Mac. If "Chip" says *Apple M…*, use the Apple chip download.

## Opening it the first time
Norbit isn't from the App Store or Microsoft Store yet, so your computer asks you to confirm the first time you open it. You only do this once: updates install without it.

### Mac
1. Open the downloaded file and drag **Norbit** into **Applications**.
2. Open Norbit. macOS says *"Norbit" Not Opened: Apple could not verify "Norbit" is free of malware…*. Click **Done** (not Move to Trash).
3. Open **System Settings → Privacy & Security** and scroll down to *"Norbit" was blocked to protect your Mac*. Click **Open Anyway**, enter your Mac password, then click **Open**.

If there's no **Open Anyway** button, open **Terminal**, paste this line and press Return, then open Norbit again:
```
xattr -dr com.apple.quarantine /Applications/Norbit.app
```

### Windows
1. Run the downloaded file.
2. If *Windows protected your PC* appears, click **More info → Run anyway**.


## Connecting Azure DevOps
Norbit shows your Azure DevOps work items and sends feedback through your own Azure DevOps account. To connect it:
1. In Azure DevOps, click **User settings** (the person icon with a gear, top right) → **Personal access tokens** → **New Token**.
2. **Name:** Norbit. **Organization:** ethosgroup. **Expiration:** pick a date far ahead. When the token expires, Norbit stops reaching Azure DevOps until you make a new token.
3. **Scopes:** choose **Custom defined** (not Full access) and tick:
   - **Work Items: Read & write** (needed to send feedback)
   - **Project and Team: Read**: click **Show all scopes** to find it
4. Click **Create** and copy the token. Azure DevOps shows it only once.
5. In Norbit, go to **Settings → Azure DevOps**, paste it under **Personal access token** and click **Save token**.

Already set up a token with only **Read** for Work Items? Edit it in Azure DevOps, change Work Items to **Read & write**, and save. The same token keeps working, so you don't need to paste it again.

## Updates

Already have Norbit? You don't need to download anything: the app updates itself.

*You can ignore the other files under "Assets" (`.sig`, `.app.tar.gz`, `.msi`, `latest.json`). They're used for automatic updates.*
