#### Note: 

These thumbprints are expired, but are "OK" to have on a typical Windows system.

```18F7C1FCC3090203FD5BAA2F861A754976C8DD25, Verisign
D559A586669B08F46A30A133F8A9ED3D038E2EA8, Verisign
245C97DF7514E7CF2DF8BE72AE957B9E04741E85, Microsoft
7F88CD7223F3C813818C994614A89C99FA3B5247, Microsoft
109F1CAED645BB78B3EA2B94C0697C740733031C, Microsoft
```

### Install Root Certificate
_Defense Evasion_

Monitor new certificates installed on a system that could be due to malicious activity. Check pre-installed certificates on new systems to ensure unnecessary or suspicious certificates are not present.

```
SELECT Thumbprint, Issuer, Subject
WHERE Path = "LocalMachine\Root"
```

* [Mitre - Install Root Certificate](https://attack.mitre.org/wiki/Technique/T1130)
* [Sans - Keep an Eye on your Root Certificates](https://isc.sans.edu/forums/diary/Keep+An+Eye+on+your+Root+Certificates/23030/)