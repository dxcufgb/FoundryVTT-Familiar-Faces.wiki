# Works with Dxcufgb's Quest log

With **Dxcufgb's Quest log** active, new notes link the quests, quest rewards and party notes they mention by name. Without the Quest log everything else works the same.

The Quest log's guide is in [its wiki](https://github.com/dxcufgb/FoundryVTT-quest-log/wiki); its side of the integration is on [Works with Familiar Faces & Places](https://github.com/dxcufgb/FoundryVTT-quest-log/wiki/Works-with-Familiar-Faces-and-Places).

## One right-click menu

The Quest log has its own menu for selected text. With both modules enabled, the Familiar Faces & Places items are added to the bottom of the Quest log's menu, so one right-click on a selected name offers both.

## Links to the Quest log

With **Dxcufgb's Quest log** active, a note you add about an NPC, a place or a faction is linked to the Quest log: the first time the note names a quest, a quest reward or a party note, the name becomes a link to it (you can click it to open the quest).

- Only whole names are linked.
- A longer name wins over a shorter one inside it (*The Black Road Bandits* before *The Black Road*).
- Links already in the note are left alone.
- Only quests, rewards and notes you can see in the Quest log are linked.

It happens when the note is added; editing a note later doesn't add links again. The GM can turn it off with **Link notes to the Quest log** in [Settings](Settings).

From a macro: `ff.linkQuestLog(text)` in the [API](API#dxcufgbs-quest-log).
