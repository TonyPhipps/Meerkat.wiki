### Registry Run Keys / Start Folder
_Persistence_

Monitor Registry for changes to run keys that do not correlate with known software, patch cycles, etc.

```
SELECT Key, Value, Data
GROUP BY Key, Value, Data
```

* [Mitre - Registry Run Keys / Start Folder](https://attack.mitre.org/wiki/Technique/T1060)