### Hooking
_Credential Access, Persistence, Privilege Escalation_

Analyze process behavior to determine if a process is performing actions it usually does not, such as opening network connections, reading files, or other suspicious actions that could relate to post-compromise behavior. 

```
SELECT OwningProcessPath, LocalPort, RemotePort
GROUP BY OwningProcessPath, LocalPort, RemotePort
```

* [Mitre - Hooking](https://attack.mitre.org/wiki/Technique/T1179)


## Connections

- Active Connections
- Listening Ports
- Unusual process names that are listening or have open connections