# ProjectIgnis — Saint Seiya (Bronze + Black Saints)

EDOPro content pack with **54** custom cards for two pre-built decks:

- `Saint Seiya - Black Saints.ydk` — 23 unique card IDs
- `Saint Seiya - Bronze Only.ydk` — 31 unique card IDs

This pack does **not** replace the official game database. You need a full Project Ignis / EDOPro install (official `cards.cdb`, core scripts, and assets).

## Install

### 1. Install Project Ignis / EDOPro

Download and install the client from the official page (use the installer for your platform):

**https://projectignis.github.io/download.html**

Follow the instructions on that page. After installation, launch EDOPro once so it can set up folders and update base files.

### 2. Add this content repository

Open `config/user_configs.json` in your EDOPro install folder and merge the entry below into the existing `repos` array (keep any repos you already have):

```json
{
  "repos": [
    {
      "url": "https://github.com/YGOScriptForge/edopro_ssy_public.git",
      "repo_name": "Saint Seiya (public)",
      "repo_path": "repositories/edopro_ssy_public",
      "data_path": "",
      "script_path": "script",
      "pics_path": "pics",
      "lflist_path": "lflists",
      "should_update": true,
      "should_read": true
    }
  ]
}
```

A ready-to-copy snippet is also in `user_configs.repos.example.json`.

### 3. Sync and restart

1. Restart EDOPro.
2. Open **Repositories** and wait until **Saint Seiya (public)** finishes downloading or updating.
3. Restart the client again so card scripts, images, and lists load correctly.

Cards and assets are read from `repositories/edopro_ssy_public/` under your install directory.

## Decks

After the repository has synced:

1. In EDOPro, open **Deck** (Deck Manager).
2. Use **Import** (or **Open**) and browse to:
   - `repositories/edopro_ssy_public/decks/Saint Seiya - Bronze Only.ydk`
   - `repositories/edopro_ssy_public/decks/Saint Seiya - Black Saints.ydk`
3. Save each deck if you want it in your local deck list.

**Optional banlist (whitelist):** when editing or dueling with these decks, select `saint-seiya-decks` from the banlist menu. The file lives at `repositories/edopro_ssy_public/lflists/saint-seiya-decks.lflist.conf` and restricts play to cards included in this pack.

## WindBot (AI opponents)

WindBot must already work in your EDOPro build (Windows installer includes AI support; see the [download page](https://projectignis.github.io/download.html) for other platforms).

After the content repository has synced, copy files from this repo’s `windbot/` folder into your game’s `WindBot/` folder (**merge** — do not replace the whole `bots.json`):

| From (this repo) | To (EDOPro install) |
|------------------|----------------------|
| `windbot/Executors/*.dll` | `WindBot/Executors/` |
| `windbot/Decks/AI_*.ydk` | `WindBot/Decks/` |
| `windbot/bots.json` (two entries only) | merge into `WindBot/bots.json` |

**Merge `bots.json`:** open both files, copy the two bot objects (`SSY Bronze Saints` and `SSY Black Saints`) from this repo’s `windbot/bots.json`, and paste them inside the `bots` array in your install’s `WindBot/bots.json` (before the closing `]`). Do not delete existing bots.

Then restart EDOPro (and WindBot if it runs separately).

In-game, start a duel against WindBot and pick **SSY Bronze Saints** or **SSY Black Saints** from the AI list. If setup failed, the log may show `Deck not found` for `SaintSeiyaBronzeOnly` or `SaintSeiyaBlackSaints`.

More detail: `windbot/README.txt`.
