# Condica downloads

Condica records a meeting (Zoom, Teams, Google Meet, WhatsApp) on Windows 11: the
screen, the other people and your own voice, into one video file. Open it,
press Record, press Stop.

*Condică* is Romanian for a register book.

This repository holds only the installers and the update information the app
checks. The code lives elsewhere.

## Installing

1. Download `Condica_x.y.z_x64-setup.exe` from the
   [latest release](../../releases/latest).
2. Run it. Windows will say **"Windows protected your PC"**, because the
   installer is not signed yet: click **More info**, then **Run anyway**.
   If there is no **Run anyway**, Smart App Control is on (Windows Security →
   App & browser control) and blocks unsigned apps.
3. It installs for the current user only, with no administrator prompt, and
   puts a **Condica** shortcut on the desktop.

After that Condica updates itself.

## Good to know

- **WhatsApp:** works with calls in the WhatsApp app for Windows. Calls in
  WhatsApp Web should work too, where WhatsApp offers them, but haven't been
  tested yet.
- **Other sounds:** with some apps, WhatsApp and Teams among them, Condica
  records everything the speaker plays during the call, music included.
- **Error reports:** Condica reports crashes and failed or faulty recordings
  to its developers. The recordings themselves stay on your computer.
