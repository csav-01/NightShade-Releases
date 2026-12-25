# NightShade for Windows

Bring out detail in dark scenes, reduce haze, and soften bright highlights. NightShade adjusts the entire display you select, so you’ll see the effect on your desktop as well as in games.

[**Download NightShade.exe for Windows (64-bit)**](https://github.com/csav-01/NightShade-Releases/releases/latest/download/NightShade.exe) · [Release notes](https://github.com/csav-01/NightShade-Releases/releases/latest) · [Older versions](https://github.com/csav-01/NightShade-Releases/releases)

## What you need

- **A 64-bit Windows PC** with a graphics driver that supports Windows display color adjustments.
- **A display running in SDR for best results.** HDR can interfere with the adjustments.
- **For multiple monitors**, use **Extend** in Windows display settings to adjust each screen separately.

The EXE includes Python and Qt. You don’t need to install either one.

## Run NightShade

1. Download **NightShade.exe** using the link above. If you’re on the Releases page, choose the EXE under **Assets**. The source code archives contain only the download page files.
2. Save the file somewhere you’ll keep it, then double-click **NightShade.exe**.
3. Choose your screen from the **Display** menu. If you’re unsure which one to pick, open **Displays → Identify display**.

## Try your first adjustment

Open a scene with both dark areas and bright lights so you can judge the effect on each.

1. Open **Enhancement** and choose **Shadow boost** under **Enhancement mode**.
2. Set **Preset intensity** to **Low** and click **Enable**.
3. Use **A/B toggle** to compare the original and adjusted picture. If the shadows still look too dark, raise **Shadow lift** a little at a time. If the whole scene looks washed out, lower the intensity.
4. Open **Profiles → Save as** and give the settings a name. To use them again, select the profile and click **Load**.

> **To undo the effect**, click **Disable** for the selected display or **Restore all displays** to return every adjusted screen to its original colors.

## Choose the right control

| What you want to change | What to try |
| --- | --- |
| Dark areas are hard to see, but bright areas look right | Raise **Shadow lift** in **Enhancement**. |
| Shadows and midtones both look too dark | Try **Gamma boost** at **Low** intensity. |
| Haze or lamp glare makes details hard to see | Open **LL Sight → Shadow Controls**, adjust haze or glare, then click **Apply shadow controls**. |
| You prefer a cooler look for low-light scenes | In **LL Sight**, click **Enable scope preset**. Choose **Use Enhancement settings** to switch back. |

NightShade can reveal detail already present in shadows. It can’t recover detail from areas rendered completely black.

## Set up keyboard shortcuts

Open **Hotkeys → Record shortcuts** to assign a global toggle, emergency restore, or shortcuts for moving between saved configurations. **Next configuration** and **Previous configuration** start unassigned and also support mouse side buttons.

Use **Test hotkeys** to check your shortcuts without changing the picture.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Nothing changes when I click Enable | Confirm the selected display, try SDR with HDR turned off, then run **Displays → Compatibility test**. Check **Diagnostics** for driver feedback. |
| A monitor is missing | Check that Windows detects it, then choose **Displays → Refresh displays**. |
| A shortcut doesn’t work | Try a different key combination and click **Retry registration**. If registration still fails, try **Key-state polling** under **Hotkeys**. |

## Update NightShade

Close NightShade, [download the latest EXE](https://github.com/csav-01/NightShade-Releases/releases/latest/download/NightShade.exe), and replace the old file in the same folder. Double-click the new file to start it.
