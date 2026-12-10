# Import an XBots INI file

1. Open **XBots Configurations** and click **Import from INI file**. The form is also available at `/xbots_imports/new`.
2. Enter a configuration name, choose the `.ini` file, and click **Import**. The current form requires a nonblank name in practice. Submitting the field empty fails validation even though the form advertises an automatic name. The service generates a timestamped name when it receives `nil`.
3. Review the botlist and bot counts on the new configuration page. The bot count includes disabled slots and counts a reused bot once per slot. Check any import warnings before relying on the result.

## Input format

Upload a botlist-only file with sections such as `[XBots.XBotsBotInfoL01]` or `[XBots9b.XBotsBotInfoL01]`. The parser creates a botlist from every section containing assignments, so unrelated sections in a full INI can become empty botlists. Uploads are read as UTF-8, with a Windows-1252 fallback for invalid UTF-8.

```ini
[XBots.XBotsBotInfoL01]
Difficulty=4
slotUsed[0]=1
BotNames[0]=Xan Kriegor
BotClasses[0]=BotPack.TBossBot
BotSkins[0]=BossSkins.Boss
BotFaces[0]=BossSkins.Xan
VoiceType[0]=Botpack.VoiceBotBoss
CombatStyle[0]=0.5
BotTeams[0]=255
BotSkills[0]=2.0
BotAccuracy[0]=1.0
```

The importer considers slots 0 through 31 and skips blank names. A named slot can import even if it is disabled. A slot is enabled when `slotUsed[i]` converts to the integer `1`. Its original index becomes the position on the botlist.

## What the importer saves

Each upload creates one enabled, inactive XBots configuration and new botlists. The botlist name comes from the section's trailing list number, such as `Botlist 01` for `L01`, with the section order used as a fallback. The configuration's links to those botlists are enabled and record the sections' zero-based order. Each botlist itself is enabled when `Difficulty` has a value. The difficulty value is discarded.

| INI field | Import behavior |
| --- | --- |
| `BotNames[i]` | Looks up or creates a bot by name. |
| `BotClasses[i]`, `BotSkins[i]`, `VoiceType[i]` | Required. Finds or creates records by their UT values. |
| `BotFaces[i]` | Finds or creates a face by UT value. A blank face uses `<skin UT value>.Default`. |
| `CombatStyle[i]` | Required. Finds or creates a combat style after rounding the value to the nearest 0.5. Newly created styles must be in the range −1 to 1 after rounding. |
| `BotTeams[i]` | Looks up an existing colour by numeric UT value. The development seeds define `255` as None, `0` as Red, `1` as Blue, `2` as Green, and `3` as Gold. |
| `FavoriteWeapon[i]` | Looks up an existing weapon by UT value. |
| `BotSkills[i]`, `BotAccuracy[i]`, `Alertness[i]`, `Camping[i]`, `StrafingAbility[i]` | Saves values to the bot's decimal fields ending in `_ut`. The corresponding integer fields are set to zero on creation. |
| `BotJumpy[i]` | Enables jumpy behavior when the value converts to the integer `1`. |

A missing colour or weapon match leaves that association unset. Model, skin, face, and voice lookups use the supplied UT value, including its casing. Skin and face lookups are global, so a matching value can reuse a record associated with a different model or skin.

**Reused names keep their existing settings.** If the same name appears again with different settings, the first saved bot record is reused. This also applies to bots already in the database before the import. Re-uploading creates another configuration and set of botlists while reusing matching bots. For a first check, use a development database where these side effects are acceptable.

## Errors and example files

The configuration, botlists, and slots are processed in one database transaction. An exception that escapes the transaction rolls back its writes. The service catches individual slot errors and usually continues, so a successful upload can have missing slots and can retain lookup records created for a failed slot. A PostgreSQL statement error can leave the transaction unusable. See [Troubleshooting XBots Import Errors](TROUBLESHOOTING_IMPORT.md) for the UI and log details.

Start with [BotList_Single.ini](test/fixtures/files/BotList_Single.ini). The counts below describe the parsed input before database lookups or validation.

| Fixture | Botlist sections | Named slots | Enabled named slots |
| --- | ---: | ---: | ---: |
| [BotList_Single.ini](test/fixtures/files/BotList_Single.ini) | 1 | 32 | 32 |
| [XBotsLists_1-2.ini](test/fixtures/files/XBotsLists_1-2.ini) | 8 | 256 | 144 |
| [XBotsLists_3-4.ini](test/fixtures/files/XBotsLists_3-4.ini) | 5 | 160 | 135 |
| [XBotsLists.ini](test/fixtures/files/XBotsLists.ini) | 5 | 160 | 135 |
