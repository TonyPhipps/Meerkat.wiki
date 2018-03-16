### [Modify Existing Service](https://attack.mitre.org/wiki/Technique/T1031)
_Tactic: Persistence_

* Select PathName; aggregate

> Command-line invocation of tools capable of modifying services may be unusual, depending on how systems are typically used in a particular environment. Service binary paths may even be changed to execute cmd commands or scripts. 

> Look for abnormal process call trees from known services and for execution of other commands that could relate to Discovery or other adversary techniques.

### [New Service](https://attack.mitre.org/wiki/Technique/T1050)
_Tactic: Persistence, Privilege Escalation_

* Select PathName; aggregate

>  Look for changes to services that do not correlate with known software, patch cycles, etc. Suspicious program execution through services may show up as outlier processes that have not been seen before when compared against historical data.

### [Service Registry Permissions Weakness](https://attack.mitre.org/wiki/Technique/T1058)
_Tactic: Persistence, Privilege Escalation_

* Select PathName; aggregate

>  Look for changes to services that do not correlate with known software, patch cycles, etc. Suspicious program execution through services may show up as outlier processes that have not been seen before when compared against historical data.
