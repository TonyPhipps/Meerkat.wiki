### Network Sniffing
_Credential Access_

Monitor for suspcious mappings, which may indicate ARP/DNS poisoning.

```
SELECT Status, DataLength, RecordResponse, TTL, RecordType, Record, Entry, RecordName
GROUP BY Status, DataLength, RecordResponse, TTL, RecordType, Record, Entry, RecordName
```

* [Mitre - Network Sniffing](https://attack.mitre.org/wiki/Technique/T1040)