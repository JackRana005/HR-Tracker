HR MANPOWER TRACKER - NETLIFY DEPLOYMENT (v2)
==============================================

PACKAGE CONTENTS
  index.html              Main app
  manifest.json           PWA manifest
  service-worker.js       Offline cache (cache name: hr-manpower-tracker-v2)
  icons/icon-192.png      PWA icon
  icons/icon-512.png      PWA icon
  DEPLOY_README.txt       This file

HOW TO DEPLOY
  1. Extract this ZIP on your computer.
  2. Open Netlify > your site > Deploys.
  3. Drag the EXTRACTED FOLDER CONTENTS (index.html, manifest.json,
     service-worker.js, icons) into the deploy drop area.
  4. On phones, open the site twice (or fully close and reopen the installed
     app) so the new service worker takes over.

WHAT CHANGED IN v2
  Fixes
   - Phone Directory: the three-dot menu (Edit / Delete) now opens.
   - Excel: the file now starts with a proper UTF-8 BOM (was literal text).
   - Refresh Saved Shifts: its result message is no longer overwritten.
  New
   - Draft auto-save: entries are saved on this device every moment you type.
     After a reload you get a Restore / Discard banner. Drafts are cleared on
     Submit and Clear Form, and expire after 3 days.
   - Shift and date are auto-selected from the clock when the app opens:
     07:00-15:00 = Shift A, 15:00-23:00 = Shift B, 23:00-07:00 = Shift C.
     After midnight, Shift C uses the PREVIOUS date (its shift-start date).
     You can still change both manually.
  Added (v2.2)
   - Lighter look: the background colour and animation are now very soft.
   - Soft glow that follows the mouse pointer (or your finger on a phone),
     easing smoothly behind the cards and fading out when idle. A faint
     light sheen also follows the pointer on the card being hovered.
     Both are switched off if the device 'reduce motion' setting is on.
  Added (v2.1)
   - Glass look: soft animated colour background with frosted-glass cards
     (animation stops if the device 'reduce motion' setting is on).
   - Red highlight on any Present box that is below its Plan.
   - Pre-submit check: warns on an empty shift, a blank Present with a Plan,
     or a Present far above its Plan. You can still submit anyway.
   - 'Copy Plan from previous shift' button (A->B, B->C, previous day C->A).
     Copies Plan values only, never Present counts.
   - 'Backup data' / 'Restore backup': saves/restores shift records and the
     Phone Directory as one JSON file.
   - 'Install app' button (when the browser offers it) and an Offline badge.
   - 'Present' placeholder no longer cut off in narrow boxes.
  Added
   - Animated signature footer (Jack Rana, Asst. Manager, HR) at the very
     bottom of the page. Respects 'reduce motion' device settings.
  Removed
   - 'Shift Contact Details' card (these contacts are in the Phone Directory).
  Unchanged: all calculations, contractor/MHE logic, vendor contacts, storage
  keys, element IDs, 3-date retention, remarks, Excel layout, signature,
  Phone Directory features.

NEW STORAGE KEY
  hrManpowerDraft_v1  (draft auto-save only)

NOTES
  - manifest.json, service-worker.js and the icons were recreated for v2
    because the originals were not supplied. Replace them if you prefer your
    own icons.
  - Data stays on each device/browser. Export the Phone Directory VCF
    regularly for backup.
