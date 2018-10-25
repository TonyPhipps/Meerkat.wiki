### Modify Existing Service
_Persistence_

Command-line invocation of tools capable of modifying services may be unusual, depending on how systems are typically used in a particular environment. Service binary paths may even be changed to execute cmd commands or scripts. 

Look for abnormal process call trees from known services and for execution of other commands that could relate to Discovery or other adversary techniques.

```
SELECT PathName
GROUP BY PathName
```

* [Mitre - Modify Existing Service](https://attack.mitre.org/wiki/Technique/T1031)

### New Service
_Persistence, Privilege Escalation_

Look for changes to services that do not correlate with known software, patch cycles, etc. Suspicious program execution through services may show up as outlier processes that have not been seen before when compared against historical data.

```
SELECT PathName
GROUP BY PathName
```

* [Mitre - New Service](https://attack.mitre.org/wiki/Technique/T1050)

### Service Registry Permissions Weakness
_Persistence, Privilege Escalation_

Look for changes to services that do not correlate with known software, patch cycles, etc. Suspicious program execution through services may show up as outlier processes that have not been seen before when compared against historical data.

```
SELECT PathName
GROUP BY PathName
```

* [Mitre - Service Registry Permissions Weakness](https://attack.mitre.org/wiki/Technique/T1058)