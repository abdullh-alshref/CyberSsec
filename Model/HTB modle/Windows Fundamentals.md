## Get-WmiObject
 ***Get-WmiObject*** this command is important for everything its give tou the information about the operating system .
 ```        powershell
PS C:\htb> Get-WmiObject -Class win32_OperatingSystem | select Version,BuildNumber

Version    BuildNumber
-------    -----------
10.0.19041 19041
 ```
## Accessing Windows
one of the best we to accessing Its xfreedp from attack useing this all time but its give you GUI control and this is not hacking (:
```        shellsession
j0z515alshiref@htb[/htb]$ xfreerdp /v:<targetIp> /u:htb-student /p:Password
```

| **==🔴Directory==**            | ==🟠**Function**==                                                                                                                                                                                                                                                                                                                                                                |
| :----------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Perflogs**                   | Holds Windows performance logs (empty by default).                                                                                                                                                                                                                                                                                                                                |
| **Program Files**              | Stores 64-bit programs on 64-bit systems, and 16/32-bit programs on 32-bit systems.                                                                                                                                                                                                                                                                                               |
| **Program Files (x86)**        | Stores 32-bit and 16-bit programs on 64-bit editions of Windows.                                                                                                                                                                                                                                                                                                                  |
| **ProgramData**                | Hidden folder containing essential shared data for installed programs, accessible regardless of the current user.                                                                                                                                                                                                                                                                 |
| **Users**                      | Contains user profiles for each logged-on user, plus the `Public` and `Default` folders.                                                                                                                                                                                                                                                                                          |
| **Default**                    | The default user profile template used whenever a new user is added to the system.                                                                                                                                                                                                                                                                                                |
| **Public**                     | Intended for sharing files among all local users; shared over the network by default (requires a valid network account).                                                                                                                                                                                                                                                          |
| **AppData**                    | Hidden per-user folder for application data and settings, containing three subfolders:<br>• **Roaming:** Machine-independent data that follows the user's profile.<br>• **Local:** Specific to the local computer; never synchronized across the network.<br>• **LocalLow:** Similar to Local, but with a lower data integrity level (e.g., for browsers in safe/protected mode). |
| **Windows**                    | Contains the majority of the core files required for the Windows operating system.                                                                                                                                                                                                                                                                                                |
| **System, System32, SysWOW64** | Contains core DLLs required for Windows features and the Windows API.                                                                                                                                                                                                                                                                                                             |
| **WinSxS**                     | The Windows Component Store; holds copies of all Windows components, updates, and service packs.                                                                                                                                                                                                                                                                                  |
## Exploring Directories 
right her we dont have ls -li  we have **dir** 
```        cmd
C:\htb> dir c:\ /a
 Volume in drive C has no label.
 Volume Serial Number is F416-77BE

 Directory of c:\

08/16/2020  10:33 AM    <DIR>          $Recycle.Bin
06/25/2020  06:25 PM    <DIR>          $WinREAgent
07/02/2020  12:55 PM             1,024 AMTAG.BIN
06/25/2020  03:38 PM    <JUNCTION>     Documents and Settings [C:\Users]
08/13/2020  06:03 PM             8,192 DumpStack.log
08/17/2020  12:11 PM             8,192 DumpStack.log.tmp
08/27/2020  10:42 AM    37,752,373,248 hiberfil.sys
08/17/2020  12:11 PM    13,421,772,800 pagefile.sys
12/07/2019  05:14 AM    <DIR>          PerfLogs
08/24/2020  10:38 AM    <DIR>          Program Files
07/09/2020  06:08 PM    <DIR>          Program Files (x86)
08/24/2020  10:41 AM    <DIR>          ProgramData
```
and we have the bestway for me its tree give you graphically displaying the directory structure of a path or disk
```        cmd
C:\htb> tree "c:\Program Files (x86)\VMware"
Folder PATH listing
Volume serial number is F416-77BE
C:\PROGRAM FILES (X86)\VMWARE
├───VMware VIX
│   ├───doc
│   │   ├───errors
│   │   ├───features
│   │   ├───lang
│   │   │   └───c
│   │   │       └───functions
│   │   └───types
│   ├───samples
│   └───Workstation-15.0.0
│       ├───32bit
│       └───64bit
└───VMware Workstation
```
## File System and permission (icacls)
```        cmd
C:\htb> icacls c:\windows
c:\windows NT SERVICE\TrustedInstaller:(F)
           NT SERVICE\TrustedInstaller:(CI)(IO)(F)
           NT AUTHORITY\SYSTEM:(M)
           NT AUTHORITY\SYSTEM:(OI)(CI)(IO)(F)
           BUILTIN\Administrators:(M)
           BUILTIN\Administrators:(OI)(CI)(IO)(F)
           BUILTIN\Users:(RX)
```
do you know whats mean every char ??

| Code     | Meaning                                               |
| :------- | :---------------------------------------------------- |
| **(CI)** | Container Inherit — applies to subfolders.            |
| **(OI)** | Object Inherit — applies to files.                    |
| **(IO)** | Inherit Only — does not apply to current item.        |
| **(NP)** | Do Not Propagate Inherit — stops further inheritance. |
| **(I)**  | Permission inherited from parent container.           |
| ***F***  | *Full access.*                                        |
| **D**    | Delete access.                                        |
| **N**    | No access.                                            |
| **M**    | Modify access.                                        |
| **RX**   | Read and execute access.                              |
| **R**    | Read-only access.                                     |
| **W**    | Write-only access.                                    |
### `icacls` Quick Summary
- **View permissions:** `icacls <path>`
- **Grant permission:** `icacls <path> /grant <user>:<permission>`
- **Grant with inheritance:** `icacls <path> /grant <user>:(OI)(CI)<permission>`
- **Revoke permission:** `icacls <path> /remove <user>`

 ---
 ## Q
 Find the non-standard directory
 this q we should see the directory from c only so i type **dir c:\
 
 ---
 ## SMB protocol
 this Protocol for windows (Server Message Block)

---
## Windows Registry
The Registry is organized into hives, keys, subkeys, and values

| Component  | Description                                                                                                                                      |
| :--------- | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Hive**   | A top-level section of the Registry that contains various types of settings, such as system-wide configuration or settings for the current user. |
| **Key**    | A container within a hive, similar to a folder. A key can contain additional keys and values.                                                    |
| **Subkey** | A key located beneath another key. Subkeys are used to organize related settings into a hierarchy.                                               |
| **Value**  | An individual setting stored within a key. Each value has a name, a data type, and its associated data.                                          |

| Hive | Abbreviation | Purpose |
| :--- | :--- | :--- |
| `HKEY_CURRENT_USER` | `HKCU` | Stores settings for the currently logged-on user. |
| `HKEY_LOCAL_MACHINE` | `HKLM` | Stores system-wide hardware, software, and operating system settings. |
| `HKEY_CLASSES_ROOT` | `HKCR` | Stores file associations and application registration information. |
| `HKEY_USERS` | `HKU` | Contains user profiles currently loaded on the system. |
| `HKEY_CURRENT_CONFIG` | `HKCC` | Contains information about the current hardware configuration. |
and we can use command line in windows to se **reg** like this  
```        cmd
C:\htb> reg /?

REG Operation [Parameter List]

  Operation  [ QUERY   | ADD    | DELETE  | COPY    |
               SAVE    | LOAD   | UNLOAD  | RESTORE |
               COMPARE | EXPORT | IMPORT  | FLAGS ]

Return Code: (Except for REG COMPARE)

  0 - Successful
  1 - Failed

For help on a specific operation type:

  REG Operation /?

Examples:

  REG QUERY /?
  REG ADD /?
  REG DELETE /?
  REG COPY /?
  REG SAVE /?
  REG RESTORE /?
```

