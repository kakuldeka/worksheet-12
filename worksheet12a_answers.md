# Worksheet 12a — Find Your Machine's Logs

**System and AI Essentials | Lecture 12 | Part 1 of 2**
**Machine:** macOS

---

## Before I show you anything (Page 2)

My initial steps to investigate why the machine woke up at 3 a.m.:

1. Locate where macOS stores system and power/wake logs.
2. Narrow down or extract just the log entries from around 3 a.m. into a manageable file.
3. Read a few sample lines to understand the format (timestamp, process, message).
4. Search the extracted logs for keywords like `wake`, `sleep`, or `power`.
5. Check which process or event shows up most frequently around that time.
6. Save the script/findings and make sure no private data is accidentally shared.

### Which of mine did you not have? (Page 3)

Step 5 (**Notice what's identifying**) and Step 7 (**Break it**). I didn't explicitly think about deliberately breaking my script to learn from its error messages, or pausing to check for personal/identifying data before sharing.

---

## Step 1: Find where the logs are (Pages 3–5)

- **Command that reads the system log on macOS:** `/usr/bin/log show` (in `zsh`, bare `log` is a shell builtin, so `/usr/bin/log` or `command log` is needed; the two-word shape from `man log` is `log show`).
- **One file found inside `/var/log` and what it seems to be for:**
  `system.log` — records general system daemon messages (`syslogd` ASL Sender Statistics, configuration notices, etc.). Other notable files present: `wifi.log`, `install.log`, `fsck_apfs.log`, `shutdown_monitor.log`, and directories such as `powermanagement/`.
- **Why the difference matters (command querying a system vs. folder of plain text files):**
  A command like `log show` queries a structured binary logging database on demand with filters and timestamps, whereas `/var/log` holds static plain-text files you can read directly with tools like `head`, `cat`, and `grep` (subject to file permissions).

---

## Step 2: Capture a slice you can work with (Pages 5–6)

- **Command used:** `/usr/bin/log show --last 1m > sample.log`
- **Attempts:**

| Attempt | Time window | File size |
| --- | --- | --- |
| 1 | `--last 10m` | `73M` (363,200 lines — over the 5 MB limit) |
| 2 | `--last 1m` | `4.1M` (18,636 lines — fits under 5 MB) |

- **Final file path:** `sample.log` (kept locally, excluded from Git via `.gitignore`)
- **Size:** `4.1M` — command: `ls -lh sample.log`
- **Line count:** `18636` — command: `wc -l sample.log`

---

## Step 3: Understand one line (Pages 6–7)

- **Command to see just the first few lines:** `head` (e.g., `head -n 10 sample.log`)
- **One real line (anonymized path):**
  ```text
  2026-12-21 01:23:04.430473+0530 0xa876c    Error       0x0                  0      0    kernel: (Sandbox) [com.apple.sandbox.reporting:violation] System Policy: git(18266) deny(1) file-read-data /Users/<user>/Library/Containers/com.apple.windowmanager.StageManagerOnboarding/Data
  ```
- **Field breakdown (whitespace-separated via `line.split()`):**

| Position | Value | What I think it is | Why I think so |
| --- | --- | --- | --- |
| First (`[0]`) | `2026-12-21` | Date | Matches `YYYY-MM-DD` calendar date format |
| Second (`[1]`) | `01:23:04.430473+0530` | Time + timezone offset | Matches `HH:MM:SS.ffffff+0530` |
| Third (`[2]`) | `0xa876c` | Thread ID | Hex value matching the `Thread` header column |
| Fourth (`[3]`) | `Error` | Log level / Type | Severity keyword matching the `Type` header column |

- **Which field answers "what time did this happen"?** Fields `[0]` and `[1]` (date and time).
- **Which field answers "which program did this"?** Field `[7]` (e.g., `sandboxd:`, `kernel:`, `syspolicyd:`).

---

## Step 4: Look for something specific (Pages 7–8)

- **Command to pull matching lines:** `grep -i "<word>" sample.log`
- **Go hunting:**

| What you searched for | Roughly how much came back | Count | What you found |
| --- | --- | --- | --- |
| `wake` | few | 17 | `AppleSMC` state transitions such as `SLP_DDR -> AWAKE` and `AWAKE -> HOST_WAKE` |
| `sleep` | few | 17 | Power/sleep state log lines |
| `error` | many | 4418 | Mostly sandbox policy violations and routine system errors |
| `failed` | many | 74 | Lookups/checks failing, e.g. `launchd` watchdog lookup and `WiFiAgent` 802.1X state |
| `usb` | few | 40 | USB-related subsystem entries |
| `network` | many | 85 | Network/extension container sandbox denials and networking logs |

- **Command that counts matching lines instead of printing them:** `grep -ic "<word>" sample.log` (or `grep -i "<word>" sample.log | wc -l`).
- **Most surprising thing the machine was doing:** In just **1 minute**, macOS generated **18,636 log lines (4.1 MB)**, and in 10 minutes it generated **73 MB** — over **65%** of the 1-minute slice came from `sandboxd` alone.

---

## Step 5: Notice what's identifying (Page 8)

Two things in the logs that identify me or my machine:

1. My macOS **username** embedded inside file paths (`/Users/<user>/Library/Containers/...`).
2. My **device hostname** shown in `/var/log/system.log` (`<user>-MacBook-Pro`), plus the specific apps/processes running on the machine.

**What's in the file I wouldn't want a stranger reading?**
Local file paths containing my username, sandbox/TCC permission denials revealing which apps and containers are installed, and timestamps showing exact times my machine was active or waking up.

---

## Step 6: Count it with code (Pages 8–9)

- **Field position counted:** `fields[7]` (when `len(fields) > 7`) because on macOS `log show` output, index `7` holds the process/program name (`sandboxd:`, `kernel:`, etc.), and the header line only has 6 fields so it is skipped automatically.
- **Command to run it:** `python3 summary.py sample.log`
- **First lines of output:**
  ```text
  Total lines: 18636
  Top 5:
  sandboxd: 12191
  kernel: 2736
  syspolicyd: 1032
  airportd: 726
  locationd: 273
  ```
- **Does total line count match Step 2?** **Yes** (`18636` == `18636`).
- **Why Python and a shell command (`wc -l`) can disagree:** `wc -l` counts newline characters (`\n`), while Python's `readlines()` counts lines including a final line that has no trailing newline.

### One more thing (Pages 9–10)

- **Command that tells you where `python3` lives:** `which python3`
- **Actual answer:** `/Library/Frameworks/Python.framework/Versions/3.15/bin/python3`
- **Command that shows every directory your shell searches:** `echo "$PATH"`

---

## Step 7: Break it (Pages 10–11)

### Break 1: a file that isn't there
- **Command:** `python3 summary.py nosuchfile.txt`
- **Error line:** `FileNotFoundError: [Errno 2] No such file or directory: 'nosuchfile.txt'`
- **What it's telling you:** Python tried to open `nosuchfile.txt` at line 6 of `summary.py`, and the OS reported that no file exists at that path.

### Break 2: a file you're not allowed to read
- **Command to remove permissions:** `chmod 000 sample.log`
- **Error line:** `PermissionError: [Errno 13] Permission denied: '/Users/<user>/Desktop/worksheet12/sample.log'`
- **What it's telling you:** The file exists, but the current user has no read permission (`000`) to open it.
- **Command to put permissions back:** `chmod 644 sample.log`

### Break 3: your own typo
- **What I changed:** Removed the trailing colon `:` from `for line in lines:` on line 12 of `summary.py`.
- **Error line:** `SyntaxError: expected ':'`
- **What it's telling you:** Python stopped before running the script because the `for` statement at line 12 is missing its required colon.
- **Fixed:** Restored the colon and confirmed `summary.py` runs cleanly again.

### Which of the three was most useful, and why?
`FileNotFoundError` / `PermissionError` are especially useful because they distinguish *why* opening a path failed — wrong path vs. missing permissions — right on line 6 instead of making you guess.

---

## Step 8: Store it (Pages 12–13)

| What you're doing | Command you used |
| --- | --- |
| Make it a repo | `git init` |
| See what's untracked | `git status` |
| Stage your files | `git add .gitignore summary.py worksheet12a_answers.md` |
| Commit | `git commit -m "Complete Worksheet 12a: macOS log analysis"` |
| Look at the history | `git log --oneline` |

- **Commit message:** `Complete Worksheet 12a: macOS log analysis`
- **Are you committing the log file itself, or only the script?** **Script only** (plus `.gitignore` and this anonymized answers sheet).
  - **Why:** Raw macOS logs contain identifying paths, hostname, and app activity that should never be exposed in a Git repository or its permanent commit history.
- **Repository visibility:** Recommended **Private** (or Public safely since only `summary.py`, `.gitignore`, and anonymized notes are committed — no raw log file).

---

## Before you go (Page 13)

- **In one sentence, what does your program do? (without using the word "file"):**
  It reads a captured collection of system log lines, counts how many entries exist in total, and prints the five programs that generated the most activity.
- **What would I add to my original steps?**
  Checking for identifying/private information before committing anything, and intentionally testing failure modes to read error messages directly.
- **What would I throw out?**
  Trying to pull a large time window right away — starting with a 1-minute slice is much faster and keeps the output manageable.
