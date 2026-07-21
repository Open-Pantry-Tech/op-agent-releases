# Open Pantry Agent — downloads

Public downloads for the **Open Pantry desktop agent** (Team Activity time &
activity tracker for internal staff). These links are public **on purpose** — new
staff can install without signing in first. No source code lives here; it's built
from the private `openpantry_staff` repo and published here by CI.

## Latest installers

Once the first signed build is published, these links always point at the newest version:

- **Windows:** https://github.com/Open-Pantry-Tech/op-agent-releases/releases/latest/download/OpenPantry-Agent_x64-setup.exe
- **macOS:** https://github.com/Open-Pantry-Tech/op-agent-releases/releases/latest/download/OpenPantry-Agent_universal.dmg _(after Apple notarization is provisioned — Windows ships first)_

The in-app auto-updater reads `latest.json` from the newest release, so installed
agents update themselves.

## First run

1. Install and launch — the agent lives in the system tray.
2. Paste the **device token** your super-admin issued when they added you in
   Admin → Team Activity. It's stored in your OS secure credential store.
3. Clock in. Activity is measured from input event counts only — never what you
   type, never your camera or microphone.

_Status: awaiting the first CI release (Windows code-signing certificate is being
provisioned). Until then this page has no assets yet._
