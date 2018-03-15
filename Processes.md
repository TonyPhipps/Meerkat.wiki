### [Path Interception](https://attack.mitre.org/wiki/Technique/T1034)
_Tactic: Persistence, Privilege Escalation_

* Select Path and ProcessName; aggregate by ProcessName

> Monitor file creation for files named after partial directories and in locations that may be searched for common processes through the environment variable, or otherwise should not be user writable. Monitor the executing process for process executable paths that are named for partial directories. Monitor file creation for programs that are named after Windows system programs or programs commonly executed without a path (such as "findstr," "net," and "python"). If this activity occurs outside of known administration activity, upgrades, installations, or patches, then it may be suspicious.

### [Scheduled Tasks](https://attack.mitre.org/wiki/Technique/T1053)
_Tactic: Execution, Persistence, Privilege Escalation_

* Select Path and ProcessName where Services is NOT Null; Aggregate by Path and ProcessName

> Monitor process execution from the svchost.exe in Windows 10 and the Windows Task Scheduler taskeng.exe for older versions of Windows.

### [Access Token Manipulation](https://attack.mitre.org/wiki/Technique/T1134)
_Tactic: Defense Evasion, Privilege Escalation_

> Look for inconsistencies such as user owns processes impersonating the local SYSTEM account.

### [Application Shimming](https://attack.mitre.org/wiki/Technique/T1138)
_Tactic: Persistence, Privilege Escalation_

> Monitor process execution for sdbinst.exe and command-line arguments for potential indications of application shim abuse.

### Malicious use of administration tools

* Full command lines, filtered by system paths & program files

### Executables ran from uncommon/abnormal paths

* Path strings, blacklisting those that should never have executables in them

 _(example c:\windows\fonts\)_
* Path strings, blacklisting those starting with c:\users\
* Path strings, blacklisting those starting with an abnormal drive letter
* Path strings, blacklisting those containing "$" or "\\" or ".." or "%"

### Executables in userspace being ran as administrators

* Path strings and userid, whitelisting c:\windows and c:\program files



### Protection mechanisms not running

* System names, without HBSS & other protection processes running

### Randomly-generated filenames/paths

* Filenames and Shannon entropy scores
* Path strings and Shannon entropy scores

### Malicious process names attempting to blend in


* Filenames and Levenshtein score against system filenames
* Filenames and path strings, blacklisting common system filenames