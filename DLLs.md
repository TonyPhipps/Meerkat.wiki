### LSASS Driver
_Execution, Persistence_

Monitor DLL load operations in lsass.exe

```
SELECT DLLName 
WHERE Process CONTAINS lsass
```

* [Mitre - LSASS Driver](https://attack.mitre.org/wiki/Technique/T1177)

### AppCert DLLs
_Persistence, Privilege Escalation_

Monitor DLL loads by processes, specifically looking for DLLs that are not recognized or not normally loaded into a process.

```
SELECT DLLName, Process 
GROUP BY DLLName
```

* [Mitre - AppCert DLLs](https://attack.mitre.org/wiki/Technique/T1182)

### AppInit DLLs
_Persistence, Privilege Escalation_

Monitor DLL loads by processes that load user32.dll and look for DLLs that are not recognized or not normally loaded into a process.

```
SELECT Process 
WHERE DLLName CONTAINS user32
```

* [Mitre - AppInit DLLs](https://attack.mitre.org/wiki/Technique/T1103)

### DLL Search Order Hijacking
_Defense Evasion, Persistence, Privilege Escalation_

Changes in the set of DLLs that are loaded by a process (compared with past behavior) that do not correlate with known software, patches, etc., are suspicious.

```
SELECT *
```

* [Mitre - DLL Search Order Hijacking](https://attack.mitre.org/wiki/Technique/T1038)