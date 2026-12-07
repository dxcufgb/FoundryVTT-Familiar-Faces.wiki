# Settings

| Setting | Scope | What it does |
| --- | --- | --- |
| Notifications | World | Tell players when someone, some place or a faction is added, gets a picture, or a note is shared with them. |
| Players can add NPCs, places and factions | World | Lets players add people, places and factions for the party themselves (portraits and pictures stay GM-only). Off by default. Players can always add them to their own lists. |
| Link notes to the Quest log | World | With Dxcufgb's Quest log active, new notes link the quests, quest rewards and party notes they mention. On by default. |
| Picture upload folder | World | Where uploaded portraits and pictures of places and factions go. Empty: `worlds/<world>/familiar-faces`. |
| Right-click selected names | User | The *Add to Familiar Faces*, *Add to Familiar Places* and *Add as a faction* menu on selected names. |
| Right-click journal images (GM) | User | The *Add image to NPC*, *Add image to place* and *Add image to faction* menu on journal images. |
| Show the names of NPCs the party knows | World | When an NPC is in every player's Familiar Faces, all its tokens show their name to everyone on hover (see below). On by default. |
| Right-click NPC tokens | User | Players: the *Add to my Familiar Faces* menu on NPC tokens. GM: the Familiar Faces button on NPC token HUDs. |

## No new entries in the middle of a fight

Nobody has time to make new acquaintances during combat. While a combat that has started is running on the scene a player is viewing (or one that isn't linked to any scene), that player can't add NPCs, places or factions – not from tokens, selected names, journals, the Scenes directory or the **Add** buttons at the bottom of the lists – and can't share them with the party. Right-clicking an NPC token or a selected name says so instead, and the Add buttons are greyed out.

A fight on another scene doesn't block anyone. Opening entries and writing notes still work, and everything is back as soon as the combat ends or the player views another scene. The GM is never blocked.

## Names on hover for NPCs the party knows

As soon as an NPC is in every player's Familiar Faces – the GM added them for everyone, or a player shared them with the party – all tokens of that NPC show their name to everyone on hover (Display Name: *Hovered by Anyone*): the tokens already placed in every scene, and the actor's prototype token, so tokens placed later do the same. So once the party has met a "Neverwinter Guard", every Neverwinter Guard token shows its name.

- It covers the NPC's own actor (NPCs added from a token or the Actors directory remember it), NPC actors with the NPC's name, and NPC tokens carrying that name.
- A GM has to be logged in for tokens to change; NPCs shared while no GM is online are caught up when a GM logs in.
- Tokens that already show their name to everyone (*Always for Everyone*) are left alone, and the module never hides a name again – removing an NPC doesn't change its tokens back.
- Turn it off with **Show the names of NPCs the party knows** in the module settings.
