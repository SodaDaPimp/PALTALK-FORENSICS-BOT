<p align="center">
  <img src="pictures/00_banner.jpg" alt="PALTALK FORENSICS BOT" width="720">
</p>

<h1 align="center">PALTALK FORENSICS BOT 2.0</h1>
<p align="center"><b>Created by SodaDaPimp</b></p>

A black-box recorder for your Paltalk room. It records everybody coming and going, every chat line, mic turn, dot and bounce. It watches for trouble: ban evaders, look-alike names, admin impersonators, clone waves, floods and ghosts. And it answers your room's admins with reports, out loud in the room or **whispered to the admins only**. Its **Ghidra Lab** looks inside a program somebody sent - without ever running it.

<p align="center">
  <img src="pictures/01_live_feed.png" alt="The Forensics Bot recording a room live" width="720">
</p>

## ✨ New in 2.0

- **🧬 Ghidra Lab** - a new page that looks inside a program (a file somebody sent, say) **without running it**. YARA checks it against your rules in a second, then Ghidra takes it apart: a risk score from 0 to 100, risky Windows calls (process injection, registry Run keys, shell commands), links and IP addresses, packers, the code of every function in C, who calls what, a hex view with patching, search, and an HTML report for every file. Five new room commands: `!triage`, `!decompile`, `!xrefs`, `!strings` and `!helpghidra`. [More below](#-ghidra-lab).
- **🚨 New accounts** - everybody who comes in is looked up on paltalk.com, and an account made in the last 30 days is posted in the room right away (whispered to the admins with whisper only on):
  `[FORENSICS] 🚨 NEW ACCOUNT joined: Ghost48213 | Member since December 2026 (made this month)`
  Switch it on or off, and pick the days, on the Detection page.
- The banner's ticker shows what the lab is doing and the open file's risk. The pictures below are new.

## 🎬 Watch it live

Recorded live in a real room, in **whisper only** mode: every command and every answer goes to the room's admins, and the room never sees any of it.

<p align="center">
  <a href="https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/releases/download/1.0/PALTALK-FORENSICS-BOT-How-To-Use-Live.mp4">
    <img src="pictures/video.jpg" alt="Watch: How to use the PALTALK FORENSICS BOT (2 min 20 s)" width="720">
  </a>
</p>

**[▶ Watch / download the video (2 min 20 s)](https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/releases/download/1.0/PALTALK-FORENSICS-BOT-How-To-Use-Live.mp4)** - the same video is in this repository as [PALTALK FORENSICS BOT - How To Use (Live).mp4](PALTALK%20FORENSICS%20BOT%20-%20How%20To%20Use%20(Live).mp4).

## ⬇️ Download

**[Download PALTALK FORENSICS BOT 2.0 - Public Release.zip](https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/raw/main/PALTALK%20FORENSICS%20BOT%202.0%20-%20Public%20Release.zip)** (also on the [Releases page](https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/releases/latest))

Unzip it anywhere (the Desktop is fine) and double-click **PALTALK FORENSICS BOT Created by SodaDaPimp.exe**. There's nothing to install.

If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**. The program isn't signed with a paid certificate, so Windows doesn't know it yet.

The zip has:

| File | What it is |
|---|---|
| `PALTALK FORENSICS BOT Created by SodaDaPimp.exe` | The program |
| `HOW TO USE.txt` | How to set it up and use every page |
| `COMMANDS.txt` | All 35 chat commands in a short list |
| `HOW TO USE EVERY COMMAND.txt` | Every command explained, with examples and the answers it gives |
| `runtime\README.txt` | Where to put Ghidra, Java and YARA for the Ghidra Lab |

## What you need

- Windows 10 or 11
- The Paltalk app for Windows, signed in with an account that is an admin (or the owner) of the room. The bot reads the room with your account: the people list, the chat, the mics, and the Admin Console's admins and ban list.
- For the Ghidra Lab: Ghidra, Java and YARA - all free, see [What the lab needs](#what-the-lab-needs). Without them the lab still checks files with its own small YARA.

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
- **New accounts.** Everybody who comes in is looked up on paltalk.com; an account made in the last 30 days is posted in the room as it comes in.
- **Ghidra Lab.** Looks inside a program without running it: risk score, risky calls, links, packers, the code in C, a report - see below.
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

## 🧬 Ghidra Lab

<p align="center"><img src="pictures/09_ghidra_lab.png" alt="The Ghidra Lab page with a file's triage" width="720"></p>

Somebody sends a program in the room and swears it's harmless? Open it in the lab - **it is never run**. Click **Open file** (or drop the file on the window): YARA checks it against your rules at once, then Ghidra imports and analyses it (the first time can take a few minutes; after that its case opens again in seconds). **Stop** stops it and keeps YARA's answer.

| Tab | What it does |
|---|---|
| **Triage** | The risk score (Ghidra + YARA, 0-100) and every finding, worst first: risky Windows calls such as `CreateRemoteThread` and `WriteProcessMemory`, a whole process-injection chain, Run keys and shell commands, links and IP addresses, packers. Double-click a finding to see its code. The file's SHA-256 and MD5. **Open report** (HTML, with a JSON copy), **Triage again**, **Post in room**. |
| **Code** | Every function (type to find one), the assembly and Ghidra's C side by side. **Xrefs** lists what uses it; **Big view** opens both in a big window. |
| **Edit** | Rename functions and variables, change a variable's type, add a C struct. |
| **Hex** | Read the bytes at an address or a function, patch them, and **Export** a patched copy into `lab_exports\` - the file you opened is never changed. |
| **Search** | Text, functions and imports, labels, hex bytes (`4D 5A`) or an address. Double-click a match. |
| **Cases** | Every file looked at: open it again (with your renames, types and patches), open its report, delete it. |
| **Console** | What Ghidra and YARA print while they work. |
| **Settings** | Where Ghidra, Java and YARA are, Java memory, CPU threads, time limits, auto-analysis, keep cases, Ghidra's analysers, the room alert and the room command wait. |

<p align="center"><img src="pictures/10_lab_code.png" alt="The lab's Code tab: functions, assembly and C" width="720"></p>

When a file is done the bot posts one line about it in the room - its name, risk, YARA rules and top findings, **never a file path** (whispered with whisper only on; switch it off on the lab's Settings tab). The room's admins can ask about the open file with `!triage`, `!decompile`, `!xrefs` and `!strings`. A file is only ever opened on the bot's own page: nobody in the room can open or name a file on your PC.

### What the lab needs

All free. Put them in the `runtime` folder next to the program - or set their folders on the lab's **Settings** tab:

| | Where to get it | Put it in |
|---|---|---|
| **Ghidra 12.2** | [github.com/NationalSecurityAgency/ghidra/releases](https://github.com/NationalSecurityAgency/ghidra/releases) | `runtime\ghidra` (the folder with `ghidraRun.bat` in it) |
| **Java 25 (JDK)** | [adoptium.net - Temurin 25](https://adoptium.net/temurin/releases/?version=25) (Windows x64, JDK, .zip) | `runtime\jdk25` (the folder with `bin\java.exe` in it) |
| **YARA 4.6** | [github.com/VirusTotal/yara/releases](https://github.com/VirusTotal/yara/releases) (win64) | `runtime\yara` (`yara64.exe`) |

The lab's Triage tab shows what it found (*Ghidra 12.2 · Java 25 · YARA 4.6.0*). Without Ghidra it still checks files with YARA; without `yara64.exe` it uses its own small YARA. Add your own `.yar` rules to the `YaraRules` folder.

## Commands typed in the room

All 35 commands are for the room's **admins** by default. The **Commands** page has a switch for each one: OFF, ADMINS or EVERYONE. Every answer starts with `[FORENSICS]`.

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
| `!triage` | Ghidra Lab: the open file's risk, YARA rules and findings |
| `!decompile <address\|function>` | Ghidra Lab: a function's C code (3 lines - all of it is on the page) |
| `!xrefs <address\|function>` | Ghidra Lab: what in the file calls or uses it (an import works too) |
| `!strings <word>` | Ghidra Lab: the file's strings with that word in them |
| `!helpghidra` | Ghidra Lab: its commands |

Every command is explained with examples in [HOW TO USE EVERY COMMAND.txt](HOW%20TO%20USE%20EVERY%20COMMAND.txt), and listed in short in [COMMANDS.txt](COMMANDS.txt).

## Every page

### Live Feed
Everything as it happens, and who is in the room now with a risk score.

<p align="center"><img src="pictures/01_live_feed.png" alt="Live Feed page" width="720"></p>

### People
Everybody it has seen: search, dossier, Trust / Untrust / Blacklist, and the account's age from paltalk.com. *(The names in this picture are made up.)*

<p align="center"><img src="pictures/03_people.png" alt="People page" width="720"></p>

### Detection
Switch each detector on or off and set its numbers - including **New accounts** and how many days count as new.

<p align="center"><img src="pictures/04_detection.png" alt="Detection page" width="720"></p>

### Lists
Admins, trusted people, watch words, the blacklist, and the room's ban list read from Paltalk. *(The names in this picture are made up.)*

<p align="center"><img src="pictures/05_lists.png" alt="Lists page" width="720"></p>

### Commands
Who may use each of the 35 commands: OFF, ADMINS or EVERYONE. Click to change it.

<p align="center"><img src="pictures/06_commands.png" alt="Commands page" width="720"></p>

### Settings
Whisper only, alerts in the room, records, posture, the two things it can do by itself, and the window size.

<p align="center"><img src="pictures/07_settings.png" alt="Settings page" width="720"></p>

### Ghidra Lab
Triage (at the top of the Ghidra Lab section), Code, Edit, Hex, Search, Cases, Console and Settings.

<p align="center"><img src="pictures/11_lab_search.png" alt="The lab's Search tab" width="720"></p>
<p align="center"><img src="pictures/12_lab_hex.png" alt="The lab's Hex tab: read and patch bytes" width="720"></p>

**Big view** - the assembly and the C code in a big window of their own:

<p align="center"><img src="pictures/13_lab_big_view.png" alt="The lab's Big view" width="720"></p>

### How It Works
The help, and the bot's own log.

<p align="center"><img src="pictures/08_how_it_works.png" alt="How It Works page" width="720"></p>

## Good to know

- **Whispers bring Paltalk to the front for a moment.** To whisper, the bot types in the room's box the way you would. A whisper that can't go is tried again a few times - it is never posted in the room instead.
- **A look-alike is only ever "looks like".** Check before you act.
- **Files next to the program:** `records\` (one file a day), `cases\` (case files and their fingerprints), `forensics_people.json` (everybody it has seen), `forensics_config.json` (the settings), `logs\` (the bot's own log), and the Ghidra Lab's `ghidra_cases\`, `reports\`, `lab_exports\` and `YaraRules\`. They stay on your PC.
- **With other bots:** the commands that could clash have an "f" in front (`!fhelp`, `!fsearch`, `!fundo`, `!frecon`, `!freload`, `!fspymode`). If two bots in the same room share a command, switch it off in one of them.
- **Trying it in somebody else's room?** Start it with `--watch`: it reads the room and fills the banner, but never posts, answers or dots.

<p align="center"><b>PALTALK FORENSICS BOT - Created by SodaDaPimp</b></p>
