# Troubleshooting

**The tab says it isn't set up yet.**
The first time a GM opens the world with the module enabled, it sets up its storage (a few journal entries that are hidden from the Journal directory). Until then the tab only says that it isn't set up yet.

**I get the module's menu instead of the normal right-click menu.**
Hold **Shift** while right-clicking to get the normal menu instead. The menus can be turned off per user in [Settings](Settings) (**Right-click selected names**, **Right-click journal images (GM)**, **Right-click NPC tokens**).

**Players can't add or share NPCs, places or factions.**
While a combat that has started is running on the scene a player is viewing (or one not linked to a scene), that player can't add NPCs, places or factions or share them with the party; the Add buttons are greyed out. A fight on another scene doesn't block them, and everything is back as soon as the combat ends. The GM is never blocked. See [Settings](Settings#no-new-entries-in-the-middle-of-a-fight).

**Players can't add NPCs, places or factions for the whole party.**
That needs **Players can add NPCs, places and factions** in [Settings](Settings) (off by default). Players can always add them to their own lists.

**A player can't set a portrait.**
Only the GM can set portraits and pictures. A player can pick a placeholder **look** for an entry they added while it has no real picture; see [Portraits and Pictures](Portraits-and-Pictures).

**Tokens of a known NPC don't show their name.**
A GM has to be logged in for tokens to change; NPCs shared while no GM is online are caught up when a GM logs in. The NPC must be in every player's Familiar Faces, and **Show the names of NPCs the party knows** must be on. See [Settings](Settings#names-on-hover-for-npcs-the-party-knows).

**An old note has no Quest log links.**
Links are added when the note is added; editing a note later doesn't add links again. See [Works with Quest Log](Works-with-Quest-Log).

**A player read a note that wasn't meant for them.**
Foundry sends all of a world's data to every connected player, so a player who digs into the browser console could still find it. Treat "Only me" and "Some players" like passing a note at the table, not like a locked diary. See [For Players](For-Players#how-private-is-private).

**The API is `null` in my module's `ready` hook.**
The API is set in the module's own `ready` hook, after it has checked its storage, so it isn't there yet while other modules' `ready` hooks run. Get it when you need it; see [API](API#from-another-module).

Still stuck? [Open an issue](https://github.com/dxcufgb/FoundryVTT-familiar-faces/issues).
