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