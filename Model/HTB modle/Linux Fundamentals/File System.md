**ther is file straucture its all linux its file usb mic users desktop bootloder every thing is file system first you must know that everything goes back to the root (/)**
![[Pasted image 20261204152149.png|697]]


| /                                                   | /home                                         | /root                                         | /bin                                                    | /var                                                             | /tmp                                       |
| --------------------------------------------------- | --------------------------------------------- | --------------------------------------------- | ------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------ |
| Root : the starting point of the entire file system | Personal folders for normal users (/home/joz) | home directory for the root administrator usr | Essential user commands and binaries (ls,cd,cat,whoami) | Variable data that changes over time, especially logs (/var/log) | its temporary files  its cleared on reboot |
### Pentesting & PrivEsc Targets
* **`/etc`** – Configuration files (`/etc/passwd`, `/etc/shadow`, `/etc/sudoers`, `/etc/crontab`).
* **`/var/www/html`** – Web root directory (check for config files with hardcoded passwords).
* **`/opt`** – Optional/custom applications (common target for privilege escalation).
* **`~/.ssh`** – SSH keys (`id_rsa`) for unauthorized remote access.
---
## System Information

| Command | Description |
| :--- | :--- |
| `whoami` | Shows the name of the active user. |
| `id` | Displays the user ID (UID) and group memberships (GID). |
| `hostname` | Prints or configures the system's host name. |
| `uname` | Outputs core system details, including the kernel and OS name. |
| `pwd` | Prints the full path of your current working directory. |
| `ifconfig` | Displays or manages network interface settings and IP addresses. |
| `ip` | Modern utility for managing IP addresses, routing, and network interfaces. |
| `netstat` | Displays active network connections, routing tables, and port statistics. |
| `ss` | Fast utility used to inspect open sockets and network connections. |
| `ps` | Shows a snapshot of currently running processes. |
| `who` | Lists users currently logged into the machine. |
| `env` | Prints environment variables or runs commands in a modified environment. |
| `lsblk` | Lists storage devices, drives, and partitions in a tree view. |
| `lsusb` | Displays details about connected USB buses and devices. |
| `lsof` | Lists files and network sockets currently opened by processes. |
| `lspci` | Shows information about PCI buses and connected hardware components. |

---
### Logging in via ssh
```shellsession
j0z515alshiref@htb[/htb]\$ ssh htb-student@[IP address]
```

---
# Working with Files
## ==🟠Create, Move, and Copy==
**touch** is for create the file
```shellsession
j0z515alshiref@htb[/htb]$ touch <name>
```
but **mkdir** is for meak folder
```shellsession
j0z515alshiref@htb[/htb]$ mkdir <name>
```
to see the tree folders its mean the fathers and subfolders u must type **tree .**
```shellsession
j0z515alshiref@htb[/htb]$ tree .

.
├── info.txt
└── Storage
    └── local
        └── user
            └── documents

4 directories, 1 file
```
if you want move and walk in folders and files **mv** 
```shellsession
j0z515alshiref@htb[/htb]$ mv <file/directory> <renamed file/directory>
```
also you can rename files
```sheelsession
j0z515alshiref@htb[/htb]$ mv info.txt information.txt
```
dont forget the copy command its **cp**
```shellsession
j0z515alshiref@htb[/htb]$ cp Storage/readme.txt Storage/local/
```
for editing files with nano 
```       shellsession
  GNU nano 2.9.3                                    notes.txt                                              

Here we can type everything we want and make our notes.▓


^G Get Help    ^O Write Out   ^W Where Is    ^K Cut Text    ^J Justify     ^C Cur Pos     M-U Undo
^X Exit        ^R Read File   ^\ Replace     ^U Uncut Text  ^T To Spell    ^_ Go To Line  M-E Redo
```
to view the contentss of the file, we can use the command **cat**
```        shellsession
j0z515alshiref@htb[/htb]$ cat notes.txt

Here we can type everything we want and make our notes.
```
---
---
# Find Files and Directories

### ~Which
One of the common tools is **which** . This tool returns the path to the file or link that should be executed. ==🔴cURL,netcat,wget,python,gcc==
```        shellsession
j0z515alshiref@htb[/htb]$ which python

/usr/bin/python
```
## ~Find
Another handy tool is find. Besides the function to find files and folders, this tool also contains the function to filter the results.
```        shellsession
j0z515alshiref@htb[/htb]$ find <location> <options>
```
The `find` command has several filter options to make searching more powerful:

| Option | Description |
| :--- | :--- |
| `-type f` | Defines the type of the searched object (`f` for file, `d` for directory). |
| `-name *.conf` | Searches by file name (`*` acts as a wildcard for any matching characters). |
| `-user root` | Filters all files whose owner is the `root` user. |
| `-size +20k` | Filters results to show only files larger than 20 KiB. |
| `-newermt 2020-03-03` | Filters files modified newer than the specified date. |
| `-exec ls -al {} \;` | Executes the specified command on each result (`{}` is a placeholder, `\;` escapes the semicolon). |
| `2>/dev/null` | Redirects errors (`stderr`) to `/dev/null` so permission-denied messages are hidden. |
## ~Grep
can use grep to search for users who have their default shell
```       shellsession
j0z515alshiref@htb[/htb]$ cat /etc/passwd | grep "/bin/bash"

root:x:0:0:root:/root:/bin/bash
mrb3n:x:1000:1000:mrb3n:/home/mrb3n:/bin/bash
cry0l1t3:x:1001:1001::/home/cry0l1t3:/bin/bash
htb-student:x:1002:1002::/home/htb-student:/bin/bash
```
We can combine two or three commands together using pipes (`|`) to make them much more powerful—for example, using `grep` and `cut` to filter specific fields:
``` shellsession
j0z515alshiref@htb[/htb]\$ cat /etc/passwd | grep "/bin/bash" | cut -d":" -f1

root
mrb3n
cry0l1t3
htb-student
```
and for this tool we have some flags you should know->

| Flag        | Description                                                  | Example                             |
| :---------- | :----------------------------------------------------------- | :---------------------------------- |
| `-i`        | Ignores case (matches both uppercase and lowercase).         | `grep -i "admin" file.txt`          |
| `-n`        | Prints line numbers alongside matching lines.                | `grep -n "root" /etc/passwd`        |
| `-r` / `-R` | Searches recursively through directories and subdirectories. | `grep -r "password" /etc/`          |
| `-v`        | Inverts the match (shows lines that do **not** match).       | `grep -v "^#" /etc/ssh/sshd_config` |
| `-w`        | Matches whole words only (avoids partial word hits).         | `grep -w "root" /etc/passwd`        |
| `-c`        | Prints only a count of matching lines per file.              | `grep -c "bash" /etc/passwd`        |
| `-l`        | Prints only the names of files containing matches.           | `grep -rl "10.10.10." /var/log/`    |
| `-E`        | Enables Extended Regular Expressions (regex patterns).       | `grep -E "error                     |
# Permission Management
![[Pasted image 20261204163437.png]]

(r) - Read
(w) - Write
(x) - Execute
```        shellsession
cry0l1t3@htb[/htb]$ ls -l /etc/passwd

- rwx rw- r--   1 root root 1641 May  4 23:42 /etc/passwd
- --- --- ---   |  |    |    |   |__________|
|  |   |   |    |  |    |    |        |_ Date
|  |   |   |    |  |    |    |__________ File Size
|  |   |   |    |  |    |_______________ Group
|  |   |   |    |  |____________________ User
|  |   |   |    |_______________________ Number of hard links
|  |   |   |_ Permission of others (read)
|  |   |_____ Permissions of the group (read, write)
|  |_________ Permissions of the owner (read, write, execute)
|____________ File type (- = File, d = Directory, l = Link, ... )
```

to change permissions
```        shellsession
cry0l1t3@htb[/htb]$ ls -l shell

-rwxr-x--x   1 cry0l1t3 htbteam 0 May  4 22:12 shell


```
We can then apply **read** permissions for all users and see the result.
using  **chmod** command
```        shellsession
cry0l1t3@htb[/htb]$ chmod a+r shell && ls -l shell

-rwxr-xr-x   1 cry0l1t3 htbteam 0 May  4 22:12 shell
```
## User Management
Sudo is the powerfull word for the big and strong hacker its mean (Plz do this ).. its jok
this sudo to adminstriter and the manger sys so if i want something non can do from user or have a permission i type sudo 
```        shellsession
j0z515alshiref@htb[/htb]$ sudo cat /etc/shadow

root:<SNIP>:18395:0:99999:7:::
daemon:*:17737:0:99999:7:::
bin:*:17737:0:99999:7:::
<SNIP>
```
we have some command for mange the Sys for add user and delete user and modfi user and add user to group and deleteing users from group and passwd for change password

| Command  | Description                          |
| -------- | ------------------------------------ |
| sudo     | Execute command as a Different user. |
| su       | to be a hero                         |
| useradd  | adding users.                        |
| userdel  | deleting users.                      |
| usermod  |                                      |
| addgroup | adding to group                      |
| delgroup | deleting from group                  |
| passwd   | change password                      |

## Service and Process Management
we have her *systemctl* to cover this section this example for you if want start service like ssh
do this ->
```        shellsession
j0z515alshiref@htb[/htb]$ systemctl start ssh
```
and you want see the status 
```        shellsession
j0z515alshiref@htb[/htb]$ systemctl status ssh

● ssh.service - OpenBSD Secure Shell server
   Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: enabled)
   Active: active (running) since Thu 2020-05-14 15:08:23 CEST; 24h ago
   Main PID: 846 (sshd)
   Tasks: 1 (limit: 4681)
   CGroup: /system.slice/ssh.service
           └─846 /usr/sbin/sshd -D

Mai 14 15:08:22 inlane systemd[1]: Starting OpenBSD Secure Shell server...
Mai 14 15:08:23 inlane sshd[846]: Server listening on 0.0.0.0 port 22.
Mai 14 15:08:23 inlane sshd[846]: Server listening on :: port 22.
Mai 14 15:08:23 inlane systemd[1]: Started OpenBSD Secure Shell server.
Mai 14 15:08:30 inlane systemd[1]: Reloading OpenBSD Secure Shell server.
Mai 14 15:08:31 inlane sshd[846]: Received SIGHUP; restarting.
Mai 14 15:08:31 inlane sshd[846]: Server listening on 0.0.0.0 port 22.
Mai 14 15:08:31 inlane sshd[846]: Server listening on :: port 22.

```
to add ssh to the sysv script to tell the system to run this sevice after sturtup
```        shellsession
j0z515alshiref@htb[/htb]$ systemctl enable ssh

Synchronizing state of ssh.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable ssh
```

---

| Command      | Key Flags                           | What It Does                                                                           |
| :----------- | :---------------------------------- | :------------------------------------------------------------------------------------- |
| `ls`         | `-l`, `-a`, `-h`, `-t`              | Lists directory contents (`-a` shows hidden files, `-h` human-readable sizes).         |
| `cd`         | `-`                                 | Changes current directory (`cd -` returns to the previous directory).                  |
| `cp`         | `-r`, `-i`, `-v`, `-p`              | Copies files or directories (`-r` recursive, `-i` prompt before overwrite).            |
| `mv`         | `-i`, `-v`, `-n`                    | Moves or renames files and directories (`-n` prevents overwriting existing files).     |
| `rm`         | `-r`, `-f`, `-i`, `-v`              | Removes files or directories (`-r` recursive, `-f` force without prompt).              |
| `mkdir`      | `-p`, `-v`                          | Creates directories (`-p` creates parent directories as needed).                       |
| `cat`        | `-n`, `-A`                          | Displays file contents (`-n` numbers all output lines).                                |
| `grep`       | `-i`, `-r`, `-n`, `-v`              | Searches text patterns (`-i` case-insensitive, `-r` recursive, `-n` line numbers).     |
| `find`       | `-name`, `-type`, `-size`, `-mtime` | Searches files in a directory tree by name, type (`f`/`d`), size, or age.              |
| `chmod`      | `-R`, `+x`, `755`, `600`            | Changes file permissions (`-R` recursive, `+x` adds execute permission).               |
| `chown`      | `-R`, `user:group`                  | Changes file owner and group (`-R` applies recursively).                               |
| `ps`         | `aux`, `-ef`, `-u`                  | Displays running processes (`ps aux` shows detailed snapshots of all processes).       |
| `kill`       | `-9`, `-15`, `-l`                   | Sends signals to processes by PID (`-9` / `SIGKILL` forces immediate termination).     |
| `df`         | `-h`, `-T`                          | Shows disk space usage on mounted filesystems (`-h` human-readable).                   |
| `du`         | `-sh`, `-a`, `--max-depth`          | Estimates file and directory space usage (`du -sh` summarizes total size).             |
| `tar`        | `-c`, `-x`, `-v`, `-f`, `-z`        | Archives or extracts `.tar` and `.tar.gz` files (`tar -xzvf archive.tar.gz`).          |
| `ssh`        | `-i`, `-p`, `-L`, `-R`              | Connects to a remote host over SSH (`-i` identity key, `-p` custom port).              |
| `ip`         | `a`, `r`, `link`                    | Inspects and manages network interfaces, IP addresses, and routing tables.             |
| `curl`       | `-I`, `-L`, `-X`, `-o`              | Transfers data over URLs (`-I` headers only, `-L` follow redirects, `-X` HTTP method). |
| `journalctl` | `-u`, `-f`, `-xe`, `--since`        | Queries systemd logs (`-u` filter by service unit, `-f` follow live logs).             |

| Command            | Key Flags                                      | What It Does                                                                                      |
| :----------------- | :--------------------------------------------- | :------------------------------------------------------------------------------------------------ |
| `ss`               | `-tulnp`, `-s`, `-t`, `-u`                     | Inspects active network sockets and listening ports (`-tulnp` shows TCP/UDP + PID).               |
| `systemctl`        | `status`, `start`, `stop`, `restart`, `enable` | Controls and inspects systemd services and units.                                                 |
| `uname`            | `-a`, `-r`, `-m`                               | Prints kernel name, release version (`-r`), and machine architecture (`-m`).                      |
| `df` / `lsblk`     | `-f`, `-a`, `-p`                               | `lsblk` lists block devices and partitions (`-f` shows filesystems and UUIDs).                    |
| `mount` / `umount` | `-t`, `-o`, `-l`                               | Attaches or detaches filesystems (`-t` specifies filesystem type, `-o` mount options).            |
| `awk`              | `-F`, `-v`, `-f`                               | Scans and processes structured text or column data (`-F` sets field delimiter).                   |
| `sed`              | `-i`, `-n`, `-e`                               | Stream editor for text substitution and filtering (`-i` edits files in place).                    |
| `head` / `tail`    | `-n`, `-f`, `-c`                               | Prints the first (`head`) or last (`tail`) lines of output (`tail -f` streams live updates).      |
| `wc`               | `-l`, `-w`, `-c`                               | Counts lines (`-l`), words (`-w`), and bytes/characters (`-c`).                                   |
| `sort`             | `-n`, `-r`, `-u`, `-k`                         | Sorts lines of text (`-n` numeric sort, `-r` reverse, `-u` unique, `-k` sort key/column).         |
| `uniq`             | `-c`, `-d`, `-u`                               | Filters or counts adjacent duplicate lines (`-c` prefixes occurrence count).                      |
| `cut`              | `-d`, `-f`, `-c`                               | Extracts specific fields or character ranges from each line (`-d` delimiter, `-f` fields).        |
| `xargs`            | `-n`, `-P`, `-I`, `-0`                         | Builds and executes commands from standard input (`-P` sets parallel jobs).                       |
| `tee`              | `-a`, `-i`                                     | Reads standard input and writes to both standard output and files (`-a` appends).                 |
| `ln`               | `-s`, `-f`, `-v`                               | Creates hard links or symbolic links (`-s` creates a symlink).                                    |
| `top` / `htop`     | `-u`, `-p`, `-d`                               | Monitors live CPU, memory, and process usage (`-u` filters by user, `-p` by PID).                 |
| `lsof`             | `-i`, `-p`, `+D`, `-u`                         | Lists open files, network sockets, and processes using them (`-i` network connections).           |
| `ping`             | `-c`, `-i`, `-W`, `-4` / `-6`                  | Tests reachability and round-trip latency to a host (`-c` sets packet count).                     |
| `rsync`            | `-avz`, `--delete`, `--dry-run`, `-e`          | Syncs files or directories locally or over SSH (`-a` archive mode, `--dry-run` previews changes). |
| `man`              | `-k`, `-f`                                     | Opens manual pages (`-k` searches page descriptions by keyword, like `apropos`).                  |

| Command                | Key Flags / Example                                     | Real-World Use Case                                                                                         |
| :--------------------- | :------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------- |
| `nmap`                 | `-sC -sV -p- -oA scan 10.10.10.5`                       | Full TCP port sweep (`-p-`), default scripts (`-sC`), service versions (`-sV`), saving all formats (`-oA`). |
| `ffuf`                 | `-w wordlist.txt -u http://target/FUZZ -mc 200,301,403` | Fast web directory and vhost fuzzing; filters responses by HTTP status codes (`-mc`).                       |
| `gobuster`             | `dns -d corp.local -w subdomains.txt -t 50`             | Enumerates subdomains or web paths using concurrent worker threads (`-t`).                                  |
| `sqlmap`               | `-u "http://target/item?id=1" --batch --dbs`            | Tests parameters for SQL injection and enumerates accessible databases non-interactively (`--batch`).       |
| `hydra`                | `-l admin -P rockyou.txt ssh://10.10.10.12 -t 4`        | Tests authentication endpoints across protocols (SSH, SMB, FTP, HTTP) with controlled parallelism (`-t`).   |
| `smbclient`            | `-L //10.10.10.8 -N` or `//10.10.10.8/share`            | Lists SMB shares (`-L`), tests null/guest access (`-N`), and transfers files on Windows/Samba hosts.        |
| `enum4linux-ng`        | `-A 10.10.10.8`                                         | Runs automated SMB/RPC enumeration for users, shares, groups, and password policies.                        |
| `bloodhound-python`    | `-u user -p pass -d corp.local -ns 10.10.10.2 -c All`   | Collects Active Directory relationship data to map privilege escalation and attack paths.                   |
| `impacket-GetUserSPNs` | `corp.local/user:pass -dc-ip 10.10.10.2 -request`       | Performs Kerberoasting by requesting service tickets for accounts with an SPN.                              |
| `msfconsole`           | `use exploit/multi/handler` + `set PAYLOAD ...`         | Manages post-exploitation sessions, listeners, and module workflows in a lab environment.                   |