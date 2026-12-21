# win-forensic-dashboard
Offline Windows forensic dashboard in Python: logon attempts, boot/shutdown, USB serial numbers, and file create/modify/rename/delete activity in one timeline.

Windows Forensic Dashboard

Turn a Windows laptop's own logs into one offline dashboard: login attempts, boots and shutdowns, USB drives (with serial numbers), and file create / modify / rename / delete activity.

Pure Python (standard library only). No internet, no cloud, no installation of extra packages. Everything stays on your computer.

1. What problem does it solve?

When a laptop or PC comes in for inspection, an analyst wants quick answers:

How many times was a password / PIN entered, and how many failed?
When was the machine switched on, shut down, or did it lose power?
Which USB pen drives were plugged in, and what are their serial numbers?
Which files were created, modified, renamed or deleted, and when?
Did someone clear the logs or create a new admin account?

Windows keeps this evidence in many different places and formats. This tool collects it, parses it, converts all times to one clock, and shows it in one HTML dashboard with a combined timeline.

2. What you get
Dashboard tab	Contents
Overview	Key numbers, colour-coded findings (High / Medium / Low), logons per day
Logins	Per-user failed vs successful logons, every logon / lock / unlock event
Power	Boots, clean shutdowns, unexpected shutdowns, who initiated shutdown
USB	Every USB storage device: vendor, product, serial number, first / last connected, removed, connections seen; plus per-session file activity
Files	Created / modified / renamed / deleted files (USN journal), files opened (Recent shortcuts), audited file access
Timeline	Everything above merged by time, with search and category / severity filters
Evidence	SHA-256 of every input file, records parsed per file, and the limits of the evidence

It also writes timeline.csv (full timeline for Excel) and report.json.

Built-in detections: failed-logon bursts, success right after failures, event log cleared, new user / new administrator, unexpected shutdowns, mass deletion, archive files created, files opened from a USB drive, file activity while a USB drive was attached.

3. Requirements
Windows 10 / 11 (to collect from a live machine)
Python 3.8 or newer - download from https://www.python.org/downloads/ and tick "Add python.exe to PATH" during install
Administrator rights (the Security log, registry and USN journal need them)

Check Python: open Command Prompt and type python --version.

4. Installation

Option A - download ZIP: click Code -> Download ZIP on GitHub and extract it.

Option B - git:

git clone https://github.com/satyam07sh/win-forensic-dashboard.git
cd win-forensic-dashboard

There is nothing else to install. (requirements.txt lists only optional extras.)

5. How to use it on your own Windows PC
Easiest way (one click)
Open the project folder.
Right-click run_all.bat -> Run as administrator.
Wait (the USN journal can take a few minutes). The dashboard opens in your browser when done.
Manual way (step by step)
Click Start, type cmd, right-click Command Prompt -> Run as administrator.
Go to the project folder:
cd C:\Users\YourName\Downloads\win-forensic-dashboard
Collect the evidence:
python collect_artifacts.py

A folder like case_LAPTOP-ABC123_20261220_111521 is created. Each line shows [ OK ] or [FAIL].

Build the dashboard using your actual folder name (copy it from step 3, or type case_ and press Tab):
python forensic_dashboard.py "case_LAPTOP-ABC123_20261220_111521"
Open this file in your browser:
case_LAPTOP-ABC123_20261220_111521\_report\dashboard.html

Do not type < or > in commands. In Windows they mean "redirect" and cause "The syntax of the command is incorrect". Names in this README like case_LAPTOP-ABC123_... are examples; use the real folder name that was created for you.

Try it first with demo data (works on any OS)
python make_sample_case.py sample_case
python forensic_dashboard.py sample_case --out sample_report

Open sample_report/dashboard.html. All names, serial numbers and IP addresses in the demo are synthetic.

6. Options
python forensic_dashboard.py <case_folder> [options]
Option	Meaning
--out FOLDER	Where to write the report (default <case_folder>\_report)
--tz +05:30	Timezone of the machine. Needed only if meta.json is missing
--usn-date-order dmy or mdy	Force the date order of USN timestamps if auto-detection warns
--include-noise	Also show service/system logons and machine accounts
--no-usn-filter	Do not hide temp / system files in the USN journal
--max-events N	Limit events embedded in the HTML (default 100000; timeline.csv always has all)

Collector options: python collect_artifacts.py --skip-usn (skip the big USN journal), --drive D:, --out FOLDER.

7. What is collected, and from where
Artifact	Source on Windows	Used for
Security.xml	Security log, events 4624 4625 4663 4720 4723 4724 4726 4732 4740 4800 4801 1102	Logons, lock/unlock, accounts, log cleared, audited file access
System.xml	System log 6005 6006 6008 41 1074 104	Boot / shutdown / power loss
PnP.xml	Kernel-PnP/Configuration 400, 410	USB connection history
usbstor.txt	HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR	USB vendor, product, serial, last arrival / removal
setupapi.dev.log	C:\Windows\INF	USB first-connection time
usn.csv	fsutil usn readjournal C: csv	File create / modify / rename / delete
lnk\*.lnk	%APPDATA%\Microsoft\Windows\Recent	Files opened, from which drive
raw_*.evtx	wevtutil epl	Untouched copy of the logs (evidence)
meta.json, manifest_sha256.txt	generated	Hostname, timezone, hash of every collected file

The collector only reads data and writes into the new case folder.

8. Reading the results correctly (important)
File copy is never logged by Windows. The USB sessions table lists file activity while a drive was plugged in. Treat it as a lead and verify it (the drive itself, Jump Lists, ShellBags). It is not proof of copying.
The USN journal shows what changed and when, not who. A user name appears only for audited events (Security 4663), and only if object auditing was enabled.
"Failed / successful logons" count password, PIN and biometric attempts alike.
USB: the registry keeps only the last arrival / removal per device. Connections seen is a minimum.
A serial number marked generated by Windows (second character &) means the device has no unique serial, so it cannot be tied to one physical drive.
If logs were cleared or auditing was off, evidence may simply not exist. The tool flags log clearing.
Times are shown in the machine's timezone. A wrong --tz shifts setupapi / USN times.
9. Troubleshooting
Message	Meaning / fix
The syntax of the command is incorrect	You typed < > placeholders. Use the real folder name in quotes
Please run this from an elevated prompt	Open Command Prompt with Run as administrator
python is not recognized	Install Python and tick Add to PATH, or try py instead of python
[FAIL] ... Access is denied	Not running as administrator
[FAIL] Kernel-PnP log	That log is disabled on your Windows; USB first/last times still work
USN CSV columns not recognised ... First line seen: ...	Your fsutil output format differs. Open an issue and paste that first line
produced 0 usable records	File exists but format was unexpected; check its first lines
Recent-file shortcuts copied: 0	Windows has "recently opened items" off or cleared
No timezone known	meta.json missing; pass --tz +05:30
Few or no failed logons	Failure auditing was off, or the Security log was cleared / rolled over
10. How it works (for reviewers)
collect_artifacts.py   live collector (wevtutil, reg, fsutil, file copy) -> case folder
forensic_dashboard.py  entry point
wfd/
  events.py   Windows event XML -> normalised events (4624/4625/6005/...)
  usb.py      USBSTOR registry export + setupapi.dev.log + PnP -> USB devices and sessions
  usn.py      USN journal CSV (fsutil or MFTECmd) -> create / modify / rename / delete
  lnk.py      binary .lnk parser (struct) -> opened files, drive type, volume serial
  case.py     loads a case folder, hashes inputs, merges all events in UTC
  analysis.py statistics, detection rules, USB-session correlation
  render.py   self-contained HTML dashboard (data embedded, rendered with textContent)
  cli.py      command line, timeline.csv (spreadsheet-formula safe), report.json
make_sample_case.py    synthetic demo case generator
tests/                 48 unit / integration tests

Design choices: all timestamps stored as UTC; every input file is SHA-256 hashed; malformed files become warnings, not crashes; the HTML never executes data (no innerHTML, no external requests).

Run the tests: pip install pytest then python -m pytest tests.

11. Privacy and legal
A collected case folder contains personal data (usernames, file names, USB serials). The included .gitignore blocks it from Git. Never upload your own case folder or report to GitHub. The sample_report/ in this repo is synthetic.
Analyse only machines you own or are authorised to examine.
For real investigations, image the disk first (FTK Imager) and analyse the image. Running the collector on a live machine changes it slightly.
12. Status

Validated with synthetic data and 48 automated tests, and run on a real Windows laptop for logon, power and USB data. USN journal and Recent-file parsing on real machines are being finalised. Bug reports with the first lines of the problem file are welcome.


Author

Satyam Sharma, Digital Forensics and Cyber Security. GitHub - LinkedIn
