### [LSASS Driver](https://attack.mitre.org/wiki/Technique/T1177)
_Tactic: Execution, Persistence_

* Select DLLName where Process contains lsass

> Monitor DLL load operations in lsass.exe

### [AppCert DLLs](https://attack.mitre.org/wiki/Technique/T1182)
_Tactic: Persistence, Privilege Escalation_

* Select DLLName, Process aggregated by DLLName

> Monitor DLL loads by processes, specifically looking for DLLs that are not recognized or not normally loaded into a process.

### [AppInit DLLs](https://attack.mitre.org/wiki/Technique/T1103)
_Tactic: Persistence, Privilege Escalation_

* Select Process where DLLName contains user32

> Monitor DLL loads by processes that load user32.dll and look for DLLs that are not recognized or not normally loaded into a process.

### [DLL Search Order Hijacking](https://attack.mitre.org/wiki/Technique/T1038)
_Tactic: Defense Evasion, Persistence, Privilege Escalation_

* Select all, aggregate by all

> Changes in the set of DLLs that are loaded by a process (compared with past behavior) that do not correlate with known software, patches, etc., are suspicious.