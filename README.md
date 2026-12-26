# Condica downloads

Condica records a meeting (Zoom, Teams, Google Meet, WhatsApp) on Windows 11 or a
Mac: the screen, the other people and your own voice, into one video file. Open it,
press Record, press Stop.

*Condică* is Romanian for a register book.

This repository holds only the installers and the update information the
Windows app checks. The code lives elsewhere.

## Installing on Windows

1. Download `Condica_x.y.z_x64-setup.exe` from the
   [latest release](../../releases/latest).
2. Run it. Windows will say **"Windows protected your PC"**, because the
   installer is not signed yet: click **More info**, then **Run anyway**.
   If there is no **Run anyway**, Smart App Control is on (Windows Security →
   App & browser control) and blocks unsigned apps.
3. It installs for the current user only, with no administrator prompt, and
   puts a **Condica** shortcut on the desktop.

After that Condica updates itself.

## Installing on a Mac

For Macs with Apple silicon (M1 or newer) and macOS 14.2 or newer.

1. Download `Condica_x.y.z_aarch64.dmg` from the
   [latest release](../../releases/latest).
2. Open it and drag **Condica** to **Applications**.
3. Open Condica from Applications. macOS will refuse the first time, because
   the app isn't registered with Apple. Go to **System Settings → Privacy &
   Security**, scroll down, click **Open Anyway**, and confirm.
4. Condica then asks for what it needs, one step at a time: the microphone, the
   sound of the meeting, and the screen.

**New versions:** the Mac version doesn't update itself. The number is at the
bottom of the window; if there is a newer one here, quit Condica, download it,
drag it to Applications and choose **Replace**. macOS asks for **Open Anyway**
again. Your permissions and recordings stay.

## Good to know

- **WhatsApp:** works with calls in the WhatsApp apps for Windows and Mac. Calls in
  WhatsApp Web should work too, where WhatsApp offers them, but haven't been
  tested yet.
- **Other sounds:** with some apps, WhatsApp and Teams among them, Condica
  records everything the speaker plays during the call, music included.
- **Error reports:** Condica reports crashes and failed or faulty recordings
  to its developers. The recordings themselves stay on your computer.
