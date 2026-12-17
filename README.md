<p align="center">
  <img src="pictures/00_banner.jpg" alt="PALTALK FORENSICS BOT" width="720">
</p>

<h1 align="center">PALTALK FORENSICS BOT 3.0</h1>
<p align="center"><b>Created by SodaDaPimp</b></p>

A black-box recorder for your Paltalk room. It records everybody coming and going, every chat line, mic turn, dot and bounce. It watches for trouble: ban evaders, look-alike names, admin impersonators, clone waves, floods and ghosts. And it answers your room's admins with reports, out loud in the room or **whispered to the admins only**. Four investigator tools come with it: the **Ghidra Lab** looks inside a program somebody sent - without ever running it; the **Watchdog** guards the files that reach this PC and Paltalk itself; **Nmap** scans a machine you own; and **OSINT** looks an address, a name or a file up across the threat-intel feeds. Everything it finds is kept with a SHA-256 fingerprint that proves it was never changed.

<p align="center">
  <img src="pictures/01_live_feed.png" alt="The Forensics Bot recording a room live" width="720">
</p>

## ✨ New in 3.0

Three new pages, each its own investigator - and every one keeps its findings as a case with a SHA-256 fingerprint, the same chain of custody as the rest of the bot.

- **🛡️ Watchdog** - guards the files that land on this PC (your Downloads folder, say) and Paltalk itself. A new program gets a risk score the moment it arrives; Paltalk's own DLLs are checked to be signed and unchanged. A risky file can be locked away in a vault where Windows can't run it. [More below](#️-watchdog).
- **🌐 Nmap** - a real network scanner, run from this PC with your IP. Scan this machine or a host you own and read back the open ports, the services and the OS. The room can only ever scan this PC or a target you named yourself - never an address somebody types in chat. [More below](#-nmap).
- **🔭 OSINT** - looks an indicator up across the open threat-intel feeds: an IP, a domain, a file hash, or an account. It **only ever sends the indicator out, over HTTPS** - never who asked, never anything about your PC, and there is no Discord or any other webhook. Your API keys are locked to your Windows account and never shown. [More below](#-osint).
- **🔐 An encrypted vault and a decryptor.** Evidence can be sealed in an AES-256 vault, and a small standalone decryptor (on the command line or with a window) opens the `.enc` files later.
- **Twelve new room commands** join the ones from before - the Watchdog's, Nmap's and OSINT's - for **53 in all**. The banner's ticker and every panel keep showing what the bot is doing.

> Coming from 2.0? Everything you already use is unchanged. 2.0 added the **🧬 Ghidra Lab** - a page that takes a program apart without running it (risk score, risky Windows calls, the code in C, a hex view, reports). It's all still here, [further down](#-ghidra-lab).

## 🎬 Watch it live

Recorded live in a real room, in **whisper only** mode: every command and every answer goes to the room's admins, and the room never sees any of it.

<p align="center">
  <a href="https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/releases/download/1.0/PALTALK-FORENSICS-BOT-How-To-Use-Live.mp4">
    <img src="pictures/video.jpg" alt="Watch: How to use the PALTALK FORENSICS BOT (2 min 20 s)" width="720">
  </a>
</p>

**[▶ Watch / download the video (2 min 20 s)](https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/releases/download/1.0/PALTALK-FORENSICS-BOT-How-To-Use-Live.mp4)** - the same video is in this repository as [PALTALK FORENSICS BOT - How To Use (Live).mp4](PALTALK%20FORENSICS%20BOT%20-%20How%20To%20Use%20(Live).mp4).

## ⬇️ Download

**[Download PALTALK FORENSICS BOT 3.0 - Public Release.zip](https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/raw/main/PALTALK%20FORENSICS%20BOT%203.0%20-%20Public%20Release.zip)** (also on the [Releases page](https://github.com/SodaDaPimp/PALTALK-FORENSICS-BOT/releases/latest))

Unzip it anywhere (the Desktop is fine) and double-click **PALTALK FORENSICS BOT Created by SodaDaPimp.exe**. There's nothing to install.

If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**. The program isn't signed with a paid certificate, so Windows doesn't know it yet.

The zip has:

| File | What it is |
|---|---|
| `PALTALK FORENSICS BOT Created by SodaDaPimp.exe` | The program |
| `HOW TO USE.txt` | How to set it up and use every page |
| `COMMANDS.txt` | All 53 chat commands in a short list |
| `HOW TO USE EVERY COMMAND.txt` | Every command explained, with examples and the answers it gives |
| `runtime\README.txt` | Where to put Ghidra, Java, YARA and nmap for the extra tools |

## What you need

- Windows 10 or 11
- The Paltalk app for Windows, signed in with an account that is an admin (or the owner) of the room. The bot reads the room with your account: the people list, the chat, the mics, and the Admin Console's admins and ban list.
- For the **Ghidra Lab**: Ghidra, Java and YARA - all free, see [What the lab needs](#what-the-lab-needs). Without them the lab still checks files with its own small YARA.
- For **Nmap**: `nmap.exe` in `runtime\nmap\` - free, see [Nmap](#-nmap). Without it the page tells you where to get it.
- For **OSINT**: nothing to install. The free feeds (IP geolocation, DNS) work out of the box; VirusTotal, AbuseIPDB, Shodan and HIBP need your own free API keys, typed on the OSINT page.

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
- **Watchdog.** Guards the files that reach this PC and Paltalk itself: a risk score for each, a vault for the bad ones, a VirusTotal check - see below.
- **Nmap.** A network scanner run from this PC: open ports, services and OS of a machine you own - see below.
- **OSINT.** Looks an IP, domain, hash or account up across the threat-intel feeds, sending only the indicator - see below.
- **Dossiers.** Everybody it has seen: visits, time in the room, lines, mic time, dots, flags, who they come in with, a risk score, and how old their Paltalk account is.
- **Reports for your admins.** `!autopsy`, `!threat`, `!roomhealth`, `!shiftreport`, `!audit` and more - see the commands below.
- **Case files everywhere.** Room exports, lab triages, watchdog finds, scans and lookups all save with a SHA-256 fingerprint that proves nothing was changed.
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

## 🛡️ Watchdog

<p align="center"><img src="pictures/14_watchdog.png" alt="The Watchdog page: watching Downloads and checking Paltalk" width="720"></p>

The lab is for a file you choose to look at. The **Watchdog** watches by itself. It keeps an eye on the folders programs land in (your **Downloads** folder to start with) and on **Paltalk itself**, and gives everything a risk score the moment it shows up.

- **A program that lands in a watched folder becomes a case** with a risk score, why it scored that, its signature, what [Detect It Easy](https://github.com/horsicq/Detect-It-Easy) makes of it, and its SHA-256. Double-click for the report (HTML, with a VirusTotal link).
- **Check Paltalk** goes through Paltalk's own DLLs: are they signed, and does the code on disk match the file? The status line says so at a glance (*Paltalk: open, 217 DLLs, its code matches its file*). `!fcheck` runs it from the room.
- **Scan a file** checks any file you point it at, the same way.
- **The vault.** A risky file can be locked away - renamed, read-only and hidden, so Windows can't run it. It's put back only from this page, never from the room. Moving a file to the vault by itself at a risk you pick is off until you switch it on.
- **VirusTotal** opens the file on VirusTotal - only its SHA-256 is ever sent, and only with your own key.
- **Open in Lab** hands a case straight to the Ghidra Lab.
- **Whitelist** a file you trust (by SHA-256) and the Watchdog leaves it alone.
- **Pause / Mute.** Stop watching for a while, or turn off the chimes on the PC.

Every case is kept with its SHA-256 in an audit log - the same chain of custody as the rest of the bot. The sub-tabs are **Cases**, **Vault**, **Whitelist** and **Settings**. From the room: `!fstatus`, `!fcases`, `!freport`, `!fopenreport`, `!fvt`, `!fquarantine`, `!fvault`, `!fwhitelist`, `!fpause`, `!fresume`, `!fmute`, `!funmute`, `!fcheck`, `!helpwatchdog`. The room can never name a file or a folder on the PC.

## 🌐 Nmap

<p align="center"><img src="pictures/15_nmap.png" alt="The Nmap page: a scan of this PC, kept as a case" width="720"></p>

A real network scanner, built in. **It runs from this PC, with your IP** - and only against a machine you own or are allowed to test. Type `127.0.0.1` to scan this computer, or a host or range you set up yourself, pick the options, and **Run scan**.

- **Choose what it does:** a scan type, the speed (T3 by default), the ports, and tick boxes for version detection (`-sV`), OS (`-O`), default scripts (`-sC`), skip ping (`-Pn`), open ports only, and traceroute. Add your own safe NSE scripts if you like.
- **Every scan is a case** (like `NMAP-20261216-170446-A1B2`) with an HTML and a JSON report, and a line in the audit log holding the saved XML's SHA-256 - chain of custody.
- **Connections** shows the addresses Paltalk is talking to right now, read straight from this PC - nothing is scanned.
- **Targets** is where you add the machines you're allowed to scan, by name. From the room the only scans allowed are `!fnmapself` (this PC) and `!fnmapscan <name>` (one of those named targets). **A raw address typed in chat is never scanned.**

The sub-tabs are **Scan**, **Cases**, **Targets** and **Connections**. From the room: `!fnmapcases`, `!fnmapreport`, `!fnmapconns`, `!fnmapself`, `!fnmapscan`, `!helpnmap`.

**What it needs:** the scanner, `nmap.exe`, in `runtime\nmap\`. Get it free from [nmap.org/download](https://nmap.org/download.html) (the Windows build) - copy its files into `runtime\nmap\`. The page tells you if it can't find it.

## 🔭 OSINT

<p align="center"><img src="pictures/16_osint.png" alt="The OSINT page: an indicator looked up across the feeds" width="720"></p>

Open-source threat intel, the careful way. Give it an **indicator** - an IP address, a domain, a file hash, or an account/email - and it asks the open feeds what they know and sums it up. It **never scans anything**; it only looks things up.

- **Only the indicator ever leaves your PC**, over HTTPS. Never who asked, never anything about you or your room, and **there is no Discord or any other webhook** anywhere in the program.
- **The free feeds need no key** - IP geolocation and DNS work right away. **VirusTotal, AbuseIPDB, Shodan and HIBP** use your own free API keys.
- **Your keys are safe.** You type them on the SETTINGS tab; they're stored locked to your Windows account and **never shown in plain text or sent anywhere**. You never give a key to the room, and the bot never types one for you.
- **Every answer is marked UNVERIFIED** - it's what the feeds say, a lead to check, not a verdict.
- **Every lookup is a case** (HTML, JSON and CSV) with a SHA-256 over each raw reply - the same chain of custody as the Watchdog and Nmap.
- **Automatic look-ups are off** until you switch them on: looking up a new case's indicators, the room's own members and peer IPs, or new joiners - each its own switch, all off to start.
- **High-risk alerts are whispered to the admins only.**

<p align="center"><img src="pictures/17_osint_settings.png" alt="OSINT settings: providers, keys locked to your account, automatic look-ups off by default" width="720"></p>

The sub-tabs are **Lookup**, **Cases**, **Settings** and **Vault**. The **Vault** is an AES-256 encrypted store for evidence; a small standalone decryptor (on the command line or with a window) opens the `.enc` files later. From the room: `!fosint`, `!fosintcases`, `!fosintreport`, `!helposint`.

## Commands typed in the room

All 53 commands are for the room's **admins** by default. The **Commands** page has a switch for each one: OFF, ADMINS or EVERYONE. Every answer starts with `[FORENSICS]`, and **every command answers in the room**.

<p align="center"><img src="pictures/06_commands.png" alt="The Commands page: who may use each of the 53 commands" width="720"></p>

**The room**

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

**Ghidra Lab** (the file open on the bot's page)

| Command | What it does |
|---|---|
| `!triage` | The open file's risk, YARA rules and findings |
| `!decompile <address\|function>` | A function's C code (3 lines - all of it is on the page) |
| `!xrefs <address\|function>` | What in the file calls or uses it (an import works too) |
| `!strings <word>` | The file's strings with that word in them |
| `!helpghidra` | The lab's commands |

**Watchdog** (programs that reach this PC, and Paltalk itself)

| Command | What it does |
|---|---|
| `!fstatus` | Is it watching: folders, Paltalk's check, today's scans, the vault, the whitelist |
| `!fcases [how many]` | The newest cases (5) |
| `!freport <case\|latest>` | What a case found: risk, why, signature, Detect It Easy, its SHA-256 |
| `!fopenreport <case\|latest>` | Opens the case's report on the bot's PC |
| `!fvt <case\|latest>` | VirusTotal's answer (only the file's SHA-256 is sent - needs your key) |
| `!fquarantine <case\|latest>` | Locks the file in the vault (it can't run) |
| `!fvault` | What is in the vault |
| `!fwhitelist list\|add\|remove\|reload` | The whitelist (by SHA-256) |
| `!fpause [minutes]` / `!fresume` | Stop / start watching |
| `!fmute` / `!funmute` | The chimes on the bot's PC off / on |
| `!fcheck` | Checks Paltalk's DLLs and code now |
| `!helpwatchdog` | The Watchdog's commands |

**Nmap** (runs from this PC, never the room)

| Command | What it does |
|---|---|
| `!fnmapcases [how many]` | The newest scans (5) |
| `!fnmapreport <case\|latest>` | What a scan found: ports, services, OS |
| `!fnmapconns` | The addresses Paltalk is talking to now (nothing is scanned) |
| `!fnmapself` | Scans this PC (127.0.0.1) - the open ports |
| `!fnmapscan <name>` | Scans a named target you set up on the Nmap page |
| `!helpnmap` | Nmap's commands |

**OSINT** (looks an indicator up, never scans)

| Command | What it does |
|---|---|
| `!fosint ip\|domain\|hash\|user <indicator>` | Looks an IP, domain, hash or account up across the feeds |
| `!fosintcases [how many]` | The newest lookups (5) |
| `!fosintreport <case\|latest>` | What a lookup found: each feed, its risk, the raw reply's SHA-256 |
| `!helposint` | OSINT's commands |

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
Who may use each of the 53 commands: OFF, ADMINS or EVERYONE. Click to change it.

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

### Watchdog
Watches Downloads and Paltalk, scores every file, and keeps a vault for the bad ones. Cases, Vault, Whitelist and Settings.

<p align="center"><img src="pictures/14_watchdog.png" alt="Watchdog page" width="720"></p>

### Nmap
A network scanner run from this PC. Scan, Cases, Targets and Connections.

<p align="center"><img src="pictures/15_nmap.png" alt="Nmap page" width="720"></p>

### OSINT
Looks an indicator up across the feeds, sending only the indicator. Lookup, Cases, Settings and Vault.

<p align="center"><img src="pictures/16_osint.png" alt="OSINT page" width="720"></p>

### How It Works
The help, and the bot's own log.

<p align="center"><img src="pictures/08_how_it_works.png" alt="How It Works page" width="720"></p>

## Good to know

- **Whispers bring Paltalk to the front for a moment.** To whisper, the bot types in the room's box the way you would. A whisper that can't go is tried again a few times - it is never posted in the room instead.
- **A look-alike is only ever "looks like".** Check before you act. And every OSINT answer is marked **UNVERIFIED** - a lead, not a verdict.
- **The room can't reach your PC.** Nobody in the room can name a file or a folder on the computer. The Ghidra Lab, the Watchdog's vault and files, and Nmap's targets are all set on the bot's own pages. From the room, Nmap only ever scans this PC or a target you named yourself, and OSINT only looks an indicator up - nothing is scanned.
- **Your keys stay yours.** API keys for VirusTotal, AbuseIPDB, Shodan and HIBP are locked to your Windows account, never shown in plain text and never sent anywhere - only the indicator or the file's SHA-256 goes out, over HTTPS. There is no Discord or other webhook in the program.
- **Files next to the program:** `records\` (one file a day), `cases\` (room case files and their fingerprints), `forensics_people.json` (everybody it has seen), `forensics_config.json` (the settings), `logs\` (the bot's own log), the Ghidra Lab's `ghidra_cases\`, `reports\`, `lab_exports\` and `YaraRules\`, and the Watchdog, Nmap and OSINT case and report folders (with the OSINT vault and its `.enc` files). They stay on your PC.
- **With other bots:** the commands that could clash have an "f" in front (`!fhelp`, `!fsearch`, `!fundo`, `!frecon`, `!freload`, `!fspymode`, the OSINT commands and all the Watchdog's). If two bots in the same room share a command, switch it off in one of them.
- **Trying it in somebody else's room?** Start it with `--watch`: it reads the room and fills the banner, but never posts, answers or dots.

<p align="center"><b>PALTALK FORENSICS BOT - Created by SodaDaPimp</b></p>
