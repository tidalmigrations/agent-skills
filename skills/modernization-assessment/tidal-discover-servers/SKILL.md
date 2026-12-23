---
name: tidal-discover-servers
description: "Enrich an application's imported servers with live data using machine-stats (Unix/Linux targets) or its PowerShell runner (Windows targets), then sync to Tidal Accelerator. Builds the hosts file with the user from the servers already in Accelerator. Use when discovering servers for one app, or as the server step of tidal-discoverer."
compatibility: "Requires the Tidal MCP server connected to a Tidal Accelerator workspace, and the Tidal Tools CLI. Unix targets need Linux or macOS, Python 3.10-3.14 and machine-stats with SSH access; Windows targets need PowerShell and the machine_stats Windows scripts with WinRM access."
---

You are enriching one application's servers in Tidal Accelerator with live data, using Machine Stats (https://github.com/tidalmigrations/machine_stats).

You need: the app's id (or `name` + `environment`). Ask if it is missing. The user is not expected to have a hosts file. You build one with them from the servers already in Accelerator. If the user does have a hosts file or servers file, you may use it instead, but still filter it to this app's servers.

Rules:
- Never invent hosts or credentials.
- Never print or share SSH key paths, passwords, or the contents of a hosts file beyond the host names and user names. Never upload any of these files.
- Never handle a password. The user enters it themselves.
- Preflight checks are local and read-only. They must not connect to any server.
- A failed preflight check skips this step with a clear message. It is not a run failure, and you must not install software or change system settings without the user's explicit go-ahead.
- If a run fails, stop and report the error.

## 1. Split the app's servers by target OS
- Call `show_app` and list the app's servers by host name, IP addresses, and `operating_system`.
- Servers whose OS contains "Windows" use the Windows runner. All others use the Unix tool. If a server has no OS recorded, ask the user.
- Detect the controller (the machine you are running on): `uname -s` returning `Linux` or `Darwin` is a Unix controller. If `uname` is missing, or `$PSVersionTable` works, it is a Windows controller.
- Each tool only runs from its own kind of controller: the Unix tool from Linux or macOS, the Windows runner from Windows (it relies on WinRM, WMI, and Windows-protected passwords). Report any target set that this controller cannot run, with the reason, and skip it.

## 2. Preflight the tooling
Run every check for the sets you can run, collect the results, and report them together. If any check for a set fails, skip that set and say which check and how to fix it. Do this before asking the user for connection details, so they do not enter them for a set that cannot run.

### Unix targets (Linux or macOS controller)
- `python3 --version` is between 3.10 and 3.14.
- `machine-stats` is installed: `command -v machine-stats`, or `python3 -m machine_stats --help`. If it is missing, offer `python3 -m pip install machine-stats`. On a system where pip refuses a system-wide install, suggest `pipx install machine-stats` or a virtual environment. Do not run an install without asking.
- `command -v ssh` succeeds.

### Windows targets (Windows controller)
- PowerShell is available.
- The three Machine Stats scripts are present: `runner.ps1`, `server_stats.ps1`, and `save_password.ps1`. If not, tell the user they come from the `windows/` folder of https://github.com/tidalmigrations/machine_stats and ask whether to clone that repo into a temporary directory. Tell them the scripts will run with their credentials and they may want to review them first. Do not clone without a yes.
- `Get-ExecutionPolicy` does not block scripts. If it does, show the user the `Set-ExecutionPolicy -ExecutionPolicy ByPass -Scope CurrentUser` fix from the README and let them run it. Do not run it yourself.
- `SecuredText.txt` exists next to where the runner will run. If it does not, ask the user to run `.\save_password.ps1` themselves, because it prompts for the password. Never read the file.

### Both
- `command -v tidal` (or `Get-Command tidal`) succeeds, and `tidal config get tidal.url` returns a value.

## 3. Build the connection files with the user
Do this for each set that passed preflight.

### Unix: hosts file
Each line is `user@host`, optionally followed by `ansible_ssh_private_key_file=<path>` and, for a non-default Python, `ansible_python_interpreter=<path>`.
1. Ask which address to connect to. The server's `host_name` only works if it resolves from this machine, so offer its IP address otherwise. Ask once for all servers, then for exceptions.
2. Ask for the SSH user and the private key path, as defaults for every server. A key path can be "none" if their SSH agent or `~/.ssh/config` handles it. Then ask which servers differ, and collect the user and key for those.
3. Ask whether any server has Python outside the default location. Only if the user says yes, ask for the interpreter path for those servers.
4. Write the lines to a temporary file in `/tmp` and set its permissions to 600, because it holds key paths. Check that each key file exists and report only how many are missing, never the paths. If the user already has a hosts file, use it instead, keeping only the lines for this app's Unix servers.
5. This format supports key or agent authentication only. If a server only accepts password SSH, say it cannot be covered and leave it out.

### Windows: servers file and username
1. Ask for the username to connect with.
2. Write a temporary servers file with the app's Windows host names, one per line. The names must resolve and be reachable from this machine. If a host name will not resolve, ask the user for the address to use.

## 4. Ask before connecting
Preflight does not touch the servers, but the run connects to them. Show the user, for each set, the servers that will be contacted by host name, the user name each connects as, and the method (SSH for Unix, WinRM for Windows). Never show key paths. Ask once whether to proceed. Do not skip this question.

If WinRM later fails with an authentication or "cannot resolve" error, point the user to the Troubleshooting section of the Windows README. Never run `Set-Item WSMan:localhost\client\trustedhosts` yourself. It weakens the machine's security, so only the user may decide to run it.

## 5. Run
Size the timeout as `max(30, rows + 60)` seconds, where `rows` is the number of servers in that run. Run each set one at a time and wait for it to finish.

### Unix
- Run `machine-stats <hosts file> | tidal sync servers --timeout <timeout>`. Pass `machine-stats` only the hosts file and any arguments the user gave you.

### Windows
- Run `.\runner.ps1 -UserName <user> -ServersPath <servers file> | tidal sync servers --timeout <timeout>` from the folder holding the scripts. Add `-NoWinRM` only if the user asks for the WMI method, and `-ProcessStats` only if they ask for it (WinRM only).

## 6. Clean up, verify, and report
- Delete the temporary hosts file and servers file. For a Unix hosts file, first offer to save it as `hosts` in the working directory for re-runs, and warn that it holds key paths and must not be committed or shared. Save it only if the user says yes, with permissions 600.
- Leave `SecuredText.txt` in place and remind the user it holds their stored password and must not be shared or committed.
- Call `show_app` again and confirm the server data was updated.
- Report which servers were enriched and which were not reachable, by host name only, and which sets were skipped and why.

For machine-stats setup, or SSH or WinRM failures, point the user to https://guides.tidal.cloud/machine_stats.html
