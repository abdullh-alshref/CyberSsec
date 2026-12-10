### Windows command Line 
#### Cmd
```        cmd
C:\htb> help
For more information on a specific command, type HELP command-name
ASSOC          Displays or modifies file extension associations.
ATTRIB         Displays or changes file attributes.
BREAK          Sets or clears extended CTRL+C checking.
BCDEDIT        Sets properties in boot database to control boot loading.
CACLS          Displays or modifies access control lists (ACLs) of files.
CALL           Calls one batch program from another.
CD             Displays the name of or changes the current directory.
CHCP           Displays or sets the active code page number.
CHDIR          Displays the name of or changes the current directory.
CHKDSK         Checks a disk and displays a status report.
CHKNTFS        Displays or modifies the checking of disk at boot time.
CLS            Clears the screen.
CMD            Starts a new instance of the Windows command interpreter.
COLOR          Sets the default console foreground and background colors.
COMP           Compares the contents of two files or sets of files.
COMPACT        Displays or alters the compression of files on NTFS partitions.
CONVERT        Converts FAT volumes to NTFS.  You cannot convert the
               current drive.
COPY           Copies one or more files to another location.

<SNIP>
```

to use help with some command 
```        cmd
C:\htb> help schtasks

SCHTASKS /parameter [arguments]

Description:
    Enables an administrator to create, delete, query, change, run and
    end scheduled tasks on a local or remote system.

Parameter List:
    /Create         Creates a new scheduled task.

    /Delete         Deletes the scheduled task(s).

    /Query          Displays all scheduled tasks.

    /Change         Changes the properties of scheduled task.

    /Run            Runs the scheduled task on demand.

    /End            Stops the currently running scheduled task.

    /ShowSid        Shows the security identifier corresponding to a scheduled task name.

    /?              Displays this help message.

Examples:
    SCHTASKS
    SCHTASKS /?
    SCHTASKS /Run /?
    SCHTASKS /End /?
    SCHTASKS /Create /?
    SCHTASKS /Delete /?
    SCHTASKS /Query  /?
    SCHTASKS /Change /?
    SCHTASKS /ShowSid /?
```
---

![[Pasted image 20261208213003.png]]

---
### Powershell Cmdlets
https://learn.microsoft.com/en-us/powershell/scripting/developer/cmdlet/cmdlet-overview?view=powershell-7.6&viewFallbackFrom=powershell-7
```     powershell
PS C:\htb>  Get-Help Get-AppPackage
NAME
    Get-AppxPackage

SYNTAX
    Get-AppxPackage [[-Name] <string>] [[-Publisher] <string>] [-AllUsers] [-PackageTypeFilter {None | Main |
    Framework | Resource | Bundle | Xap | Optional | All}] [-User <string>] [-Volume <AppxVolume>]
    [<CommonParameters>]

ALIASES
    Get-AppPackage

REMARKS
    Get-Help cannot find the Help files for this cmdlet on this computer. It is displaying only partial help.
        -- To download and install Help files for the module that includes this cmdlet, use Update-Help.
```
**netstat.exe**
this command for information one end point or see the TCP UDP connection but ther is power command its ==Get-NetTCPConnection== , if you Enter this command you will see TCP connection 

![[Pasted image 20261209201657.png]]
to be the make the any command power you should type some flags to see the real answer you want it its easy Serch for flags





---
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
 typing something here

---
## Windows Registry

Windows Registry is a hierarchical database used by Windows and many installed applications to store configuration information.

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

---
```        cmd
C:\htb> reg add "HKCU\Software\HTB-Academy" /v CreatedBy /t REG_SZ /d "reg.exe" /f

The operation completed successfully.
```

---
### Windows Services & Processes
---
cmd -> ==**Get-Service**== 
```        powershell
PS C:\htb> Get-Service | ? {$_.Status -eq "Running"} | select -First 2 |fl


Name                : AdobeARMservice
DisplayName         : Adobe Acrobat Update Service
Status              : Running
DependentServices   : {}
ServicesDependedOn  : {}
CanPauseAndContinue : False
CanShutdown         : False
CanStop             : True
ServiceType         : Win32OwnProcess

Name                : Appinfo
DisplayName         : Application Information
Status              : Running
DependentServices   : {}
ServicesDependedOn  : {RpcSs, ProfSvc}
CanPauseAndContinue : False
CanShutdown         : False
CanStop             : True
ServiceType         : Win32OwnProcess, Win32ShareProcess
```

---
### Service Permissions
```        cmd
C:\Users\htb-student>sc qc wuauserv
[SC] QueryServiceConfig SUCCESS

SERVICE_NAME: wuauserv
        TYPE               : 20  WIN32_SHARE_PROCESS
        START_TYPE         : 3   DEMAND_START
        ERROR_CONTROL      : 1   NORMAL
        BINARY_PATH_NAME   : C:\WINDOWS\system32\svchost.exe -k netsvcs -p
        LOAD_ORDER_GROUP   :
        TAG                : 0
        DISPLAY_NAME       : Windows Update
        DEPENDENCIES       : rpcss
        SERVICE_START_NAME : LocalSystem
```
The sc qc command is used to query the service.
```        cmd
C:\Users\htb-student>sc \\hostname or ip of box query ServiceName
```
we can aalso use sc to start and stop services.
```        cmd
C:\Users\htb-student> sc stop wuauserv

[SC] OpenService FAILED 5:

Access is denied.


```

### Examine service permissions using PowerShell
Using the Get-Acl PowerShell cmdlet, we can examine service permissions by targeting the path of a specific service in the registry.
```        powershell
PS C:\Users\htb-student> Get-ACL -Path HKLM:\System\CurrentControlSet\Services\wuauserv | Format-List

Path   : Microsoft.PowerShell.Core\Registry::HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\wuauserv
Owner  : NT AUTHORITY\SYSTEM
Group  : NT AUTHORITY\SYSTEM
Access : BUILTIN\Users Allow  ReadKey
         BUILTIN\Users Allow  -2147483648
         BUILTIN\Administrators Allow  FullControl
         BUILTIN\Administrators Allow  268435456
         NT AUTHORITY\SYSTEM Allow  FullControl
         NT AUTHORITY\SYSTEM Allow  268435456
         CREATOR OWNER Allow  268435456
         APPLICATION PACKAGE AUTHORITY\ALL APPLICATION PACKAGES Allow  ReadKey
         APPLICATION PACKAGE AUTHORITY\ALL APPLICATION PACKAGES Allow  -2147483648
         S-1-15-3-1024-1065365936-1281604716-3511738428-1654721687-432734479-3232135806-4053264122-3456934681 Allow
         ReadKey
         S-1-15-3-1024-1065365936-1281604716-3511738428-1654721687-432734479-3232135806-4053264122-3456934681 Allow
         -2147483648
Audit  :
Sddl   : O:SYG:SYD:AI(A;ID;KR;;;BU)(A;CIIOID;GR;;;BU)(A;ID;KA;;;BA)(A;CIIOID;GA;;;BA)(A;ID;KA;;;SY)(A;CIIOID;GA;;;SY)(A
         ;CIIOID;GA;;;CO)(A;ID;KR;;;AC)(A;CIIOID;GR;;;AC)(A;ID;KR;;;S-1-15-3-1024-1065365936-1281604716-3511738428-1654
         721687-432734479-3232135806-4053264122-3456934681)(A;CIIOID;GR;;;S-1-15-3-1024-1065365936-1281604716-351173842
```

---
### (WMI) Windows Management Instrumentation
```      cmd
C:\htb> wmic /?

WMIC is deprecated.

[global switches] <command>

The following global switches are available:
/NAMESPACE           Path for the namespace the alias operate against.
/ROLE                Path for the role containing the alias definitions.
/NODE                Servers the alias will operate against.
/IMPLEVEL            Client impersonation level.
/AUTHLEVEL           Client authentication level.
/LOCALE              Language id the client should use.
/PRIVILEGES          Enable or disable all privileges.
/TRACE               Outputs debugging information to stderr.
/RECORD              Logs all input commands and output.
/INTERACTIVE         Sets or resets the interactive mode.
/FAILFAST            Sets or resets the FailFast mode.
/USER                User to be used during the session.
/PASSWORD            Password to be used for session login.
/OUTPUT              Specifies the mode for output redirection.
/APPEND              Specifies the mode for output redirection.
/AGGREGATE           Sets or resets aggregate mode.
/AUTHORITY           Specifies the <authority type> for the connection.
/?[:<BRIEF|FULL>]    Usage information.

For more information on a specific global switch, type: switch-name /?

Press any key to continue, or press the ESCAPE key to stop
```

---
### Windows Security 
```        powershell
PS C:\htb> whoami /user

USER INFORMATION
----------------

User Name           SID
=================== =============================================
ws01\bob S-1-5-21-674899381-4069889467-2080702030-1002
```

![[Pasted image 20261208213929.png]]

