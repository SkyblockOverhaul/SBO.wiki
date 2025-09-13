# Migrating Tracker Files from 1.8.9 to 1.21.5

If you want to transfer your **tracker files** from **Minecraft 1.8.9** to **Minecraft 1.21.5**, you only need to copy a few specific files. This allows you to keep your progress (Mayor/Session/Total stats, past events, achievements, etc.).

---

### Step 1: Locate 1.8.9 Files

From your old **1.8.9 instance**, copy the following:

- **Folder:** `.minecraft/config/sbo/`  
  Copy all **5 files**, but **do not copy the backup files**.  
  These include:
  - `dianaTrackerMayor.json`
  - `dianaTrackerSession.json`
  - `dianaTrackerTotal.json`
  - `pastDianaEvents.json`
  - `sbo_achievements.json`

- **File:** `.minecraft/config/chattriggers/modules/sbo/sboData.json`

---

### Step 2: Paste into 1.21.5

Paste the copied files into your **1.21.5 instance** at: `.minecraft/config/sbo`

