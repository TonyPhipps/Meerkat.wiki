### [Modify Existing Service](https://attack.mitre.org/wiki/Technique/T1031)
_Tactic: Persistence_

* Select PathName; aggregate

> Command-line invocation of tools capable of modifying services may be unusual, depending on how systems are typically used in a particular environment. Service binary paths may even be changed to execute cmd commands or scripts. 

> Look for abnormal process call trees from known services and for execution of other commands that could relate to Discovery or other adversary techniques.