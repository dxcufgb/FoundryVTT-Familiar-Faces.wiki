# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. When Dxcufgb's Debug Recorder is installed and the GM is recording, Familiar Faces & Places adds its state and a trail of its main actions to the recording. Without the recorder nothing changes. It never includes NPC, place or faction names, "met at" / region / type texts, info, notes, roles, user names, search text, scene or journal names, image paths, URLs or any ids.

**Snapshot**

- **This client:** GM, responsible GM, can upload, may add entries, and whether combat is blocking players
- **Stores:** shared store count, own private store, private stores received, users without one
- **NPCs, places and factions:** totals; known by the party vs. only some players; with picture / look / source; notes by visibility (private / everyone / some); notes with Quest Log links; NPCs with an actor; places with a scene and hand links; faction member and place links
- **Nameplate sync counts** (GM only)
- **The tab:** the list shown, active searches, collapsed groups, open windows, whether the right-click menu is open
- **Quest Log:** whether it's active, and its version
- **Errors caught,** by code

All counts are what this client can see.

**Breadcrumbs:** `module.ready`, `app.render`, `store.update`, `entry.create`, `entry.share`, `entry.forget`, `entry.delete`, `note.add`, `note.update`, `npc.add`, `dialog.add`, `dialog.bindImage`, `menu.selection`, `menu.image`, `menu.token`, `image.upload`, `nameplates.sync`, `questLog.autoLink`, `api.refused`, `error.caught`
