# Troubleshooting XBots Import Errors

After a partial import, the new configuration page shows the number of errors. It displays the details when the configured Rails cache can return them. Entries are written to the cache for one hour, but the page gets the cache key through Rails flash, so the details can disappear on refresh. After a failed import, the form displays up to the first 20 errors.

Search the Rails logs for `[XbotsImport]`. Per-slot errors include the bot name and zero-based slot index. Find the matching `BotNames[i]` in the source file to identify the relevant section.

```bash
rg -F '[XbotsImport]' log/development.log
```

If you are running the Compose setup from this repository, Rails logs to stdout.

```bash
docker compose logs utbots | rg -F '[XbotsImport]'
```

## Common failures

- **Name can't be blank** at configuration creation. Enter a configuration name even though the form currently labels it optional.
- **No valid botlists found in the file.** The parser found no section with assignments. Check that the input has bracketed section headers on their own lines and `key=value` entries under them.
- **One or more required models not found.** Check `BotClasses[i]`, `BotSkins[i]`, `VoiceType[i]`, and `CombatStyle[i]`. A named slot still needs these fields when disabled. A blank `BotFaces[i]` uses a generated default. The log can show which lookup failed.
- **Unexpected bot settings.** A bot with the same name may already exist or have appeared in an earlier slot. Its existing settings are reused. An unknown team colour or favourite weapon is left unset on new bots.
- **Garbled names.** Uploads are read as UTF-8 when valid. Otherwise they are decoded as Windows-1252, which preserves supported accented letters and replaces undefined bytes with `?`. Files in other encodings may need to be converted to UTF-8 before upload.

A retry creates a new configuration and new botlists. Check what the previous attempt saved and whether any existing bots already have the affected names before retrying. See the [XBots import guide](XBOTS_IMPORT_GUIDE.md) for the complete field mapping.
