### Input Capture
_Collection, Credential Access_

Monitor the Registry and file system for suspicious driver installs

```
SELECT Class, DriverSigned, OriginalFileName, Provider
GROUP BY Class, DriverSigned, OriginalFileName, Provider
```

* [Mitre - Input Capture](https://attack.mitre.org/wiki/Technique/T1056)