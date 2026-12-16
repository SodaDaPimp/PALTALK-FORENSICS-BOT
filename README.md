<p align="center">
  <img src="pictures/00_banner.jpg" alt="PALTALK FORENSICS BOT" width="720">
</p>

<h1 align="center">PALTALK FORENSICS BOT 1.0</h1>
<p align="center"><b>Created by SodaDaPimp</b></p>

A black-box recorder for your Paltalk room. It records everybody coming and going, every chat line, mic turn, dot and bounce. It watches for trouble: ban evaders, look-alike names, admin impersonators, clone waves, floods and ghosts. And it answers your room's admins with reports, out loud in the room or **whispered to the admins only**.

<p align="center">
  <img src="pictures/01_live_feed.png" alt="The Forensics Bot recording a room live" width="720">
</p>

## 🎬 Watch it live

Recorded live in a real room, in **whisper only** mode: every command and every answer goes to the room's admins, and the room never sees any of it.

<p align="center">
  <a href="https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/releases/download/1.0/PALTALK-FORENSICS-BOT-How-To-Use-Live.mp4">
    <img src="pictures/video.jpg" alt="Watch: How to use the PALTALK FORENSICS BOT (2 min 20 s)" width="720">
  </a>
</p>

**[▶ Watch / download the video (2 min 20 s)](https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/releases/download/1.0/PALTALK-FORENSICS-BOT-How-To-Use-Live.mp4)** - the same video is in this repository as [PALTALK FORENSICS BOT - How To Use (Live).mp4](PALTALK%20FORENSICS%20BOT%20-%20How%20To%20Use%20(Live).mp4).

## ⬇️ Download

**[Download PALTALK FORENSICS BOT 1.0 - Public Release.zip](https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/raw/main/PALTALK%20FORENSICS%20BOT%201.0%20-%20Public%20Release.zip)** (also on the [Releases page](https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/releases/latest))

Unzip it anywhere (the Desktop is fine) and double-click **PALTALK FORENSICS BOT Created by SodaDaPimp.exe**. There's nothing to install.

If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**. The program isn't signed with a paid certificate, so Windows doesn't know it yet.

The zip has:

| File | What it is |
|---|---|
| `PALTALK FORENSICS BOT Created by SodaDaPimp.exe` | The program |
| `HOW TO USE.txt` | How to set it up and use every page |
| `COMMANDS.txt` | All 30 chat commands in a short list |
| `HOW TO USE EVERY COMMAND.txt` | Every command explained, with examples and the answers it gives |

## What you need

- Windows 10 or 11
- The Paltalk app for Windows, signed in with an account that is an admin (or the owner) of the room. The bot reads the room with your account: the people list, the chat, the mics, and the Admin Console's admins and ban list.

## Getting started

1. Open your room in Paltalk first.
2. Open the Forensics Bot. Pick your room at the top (click **Refresh** if it isn't there) and click **Connect**. The banner comes alive and starts recording.
3. **Lists** page: open the room's Admin Console on its **Admins** tab and click **Get admins from Paltalk**, so your admins can use the commands.
4. **Lists** page: open the Admin Console on its **Bans & Bounces** tab and click **Get ban list from Paltalk**. Ban evasion now watches for those names and for names made to look like them. It only *reads* the list - it never unbans anybody.
5. Want the room to see nothing? Switch on **Whisper only** on the Settings page (or type `!fspymode`).
6. Click **Save**.

Leave the bot open. It only records while it's connected.

## 🔎 What it does

- **Records everything.** Joins, leaves, chat lines, mic turns, dots, undots and bounces, saved in one file a day (kept 30 days).
- **Ban evasion.** Reads your room's ban list and bounce list straight from Paltalk's Admin Console, and flags anybody on them who comes back - and names made to look like them (*He11raiser* for *Hellraiser*, *BigTr0ll2024* for *BigTroll2024*).
- **Look-alikes and impersonators.** Names made to look like somebody in the room, or like one of your admins.
- **Clone waves, join surges, mass leaving, floods, ghosts, room hoppers, odd letters, links, watch words, mass dotting** - each one a switch with its own numbers on the Detection page.
- **Dossiers.** Everybody it has seen: visits, time in the room, lines, mic time, dots, flags, who they come in with, a risk score, and how old their Paltalk account is.
- **Reports for your admins.** `!autopsy`, `!threat`, `!roomhealth`, `!shiftreport`, `!audit` and more - see the commands below.
- **Case files.** `!exportcase` saves the last minutes as a case file with a SHA-256 fingerprint that proves it was never changed.
- **A live banner.** Every panel of the banner shows what is happening in your room: chat and people per minute, the people in the room, the last events, the threat score, the top words. The shield turns amber or red and flashes on every alert.
- **Never dots anybody by itself** unless you switch it on: red-dotting admin impersonators, and red-dotting everybody new in LOCKDOWN, are both off until you tick them.

## 🤫 Whisper only

<p align="center">
  <img src="pictures/02_whispers_in_paltalk.png" alt="Commands and answers whispered to the room's admins in Paltalk" width="420">
</p>

Switch it on on the **Settings** page, or type `!fspymode` (`!fspymode off` switches it off). While it's on:

- Everything the bot says - answers, alerts, *Forensics Bot Loaded* and *Disconnected* - goes to the room's admins as a whisper (Paltalk's `/` then **All Admins**), never to the room.
- Admins whisper their commands to the bot, and the bot whispers the answers back.
- Its answers about whisper only are always whispered, so the room never learns it was on.
- While it's off, whispered commands are left alone - except a whispered `!fspymode`, which switches it on without the room seeing anything.

## Commands typed in the room

All 30 commands are for the room's **admins** by default. The **Commands** page has a switch for each one: OFF, ADMINS or EVERYONE. Every answer starts with `[FORENSICS]`.

| Command | What it does |
|---|---|
| `!fhelp` | The bot's commands |
| `!autopsy [minutes]` | What happened in the last minutes (10) |
| `!timeline [how many]` | The last things that happened (5) |
| `!shiftreport [hours]` | The last hours in two lines (8) |
| `!roomhealth` | People, mics, chat speed, threat and posture |
| `!threat` | The room's threat score (0-100) and why |
| `!dossier <name>` | A person's record, and whether they're on the ban or bounce list |
| `!replay <name> [how many]` | A person's last lines (3) |
| `!associates <name>` | Who usually comes in with that person |
| `!matchstyle <name>` | Whose writing theirs is most like (a hint, not proof) |
| `!clones` | Look-alike names in the room right now |
| `!frecon <name>` | How old a Paltalk account is (paltalk.com) |
| `!miclog [how many]` | The last mic turns and how long they were (5) |
| `!micimpact <name>` | How much the room types while that person is on mic |
| `!audit [minutes]` | What the admins did: dots, undots, bounces (60) |
| `!adminstats [hours]` | Each admin's dots, undots and bounces |
| `!fsearch <word>` | Who said it in the last 7 days, and when |
| `!exportcase [minutes]` | Saves a case file with a SHA-256 fingerprint (30) |
| `!trust` / `!untrust <name>` | The detectors leave that person alone |
| `!watch` / `!unwatch <word>` | An alert when somebody says it |
| `!blacklist` / `!unblacklist <name>` | An alert when that name, or a look-alike, comes in |
| `!defcon normal\|elevated\|lockdown` | The room's posture |
| `!lockdown` / `!unlock` | Posture LOCKDOWN / back to NORMAL |
| `!fundo` | Takes the bot's own last dot off |
| `!freload` | Reads the settings file again |
| `!fspymode [on\|off]` | Whisper only on or off |

Every command is explained with examples in [HOW TO USE EVERY COMMAND.txt](HOW%20TO%20USE%20EVERY%20COMMAND.txt), and listed in short in [COMMANDS.txt](COMMANDS.txt).

## Every page

### Live Feed
Everything as it happens, and who is in the room now with a risk score.

<p align="center"><img src="pictures/01_live_feed.png" alt="Live Feed page" width="720"></p>

### People
Everybody it has seen: search, dossier, Trust / Untrust / Blacklist, and the account's age from paltalk.com. *(The names in this picture are made up.)*

<p align="center"><img src="pictures/03_people.png" alt="People page" width="720"></p>

### Detection
Switch each detector on or off and set its numbers.

<p align="center"><img src="pictures/04_detection.png" alt="Detection page" width="720"></p>

### Lists
Admins, trusted people, watch words, the blacklist, and the room's ban list read from Paltalk. *(The names in this picture are made up.)*

<p align="center"><img src="pictures/05_lists.png" alt="Lists page" width="720"></p>

### Commands
Who may use each command: OFF, ADMINS or EVERYONE. Click to change it.

<p align="center"><img src="pictures/06_commands.png" alt="Commands page" width="720"></p>

### Settings
Whisper only, alerts in the room, records, posture, the two things it can do by itself, and the window size.

<p align="center"><img src="pictures/07_settings.png" alt="Settings page" width="720"></p>

### How It Works
The help, and the bot's own log.

<p align="center"><img src="pictures/08_how_it_works.png" alt="How It Works page" width="720"></p>

## Good to know

- **Whispers bring Paltalk to the front for a moment.** To whisper, the bot types in the room's box the way you would. A whisper that can't go is tried again a few times - it is never posted in the room instead.
- **A look-alike is only ever "looks like".** Check before you act.
- **Files next to the program:** `records\` (one file a day), `cases\` (case files and their fingerprints), `forensics_people.json` (everybody it has seen), `forensics_config.json` (the settings), `logs\` (the bot's own log). They stay on your PC.
- **With other bots:** the commands that could clash have an "f" in front (`!fhelp`, `!fsearch`, `!fundo`, `!frecon`, `!freload`, `!fspymode`). If two bots in the same room share a command, switch it off in one of them.
- **Trying it in somebody else's room?** Start it with `--watch`: it reads the room and fills the banner, but never posts, answers or dots.

<p align="center"><b>PALTALK FORENSICS BOT - Created by SodaDaPimp</b></p>
