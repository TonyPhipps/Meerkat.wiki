### [Install Root Certificate](https://attack.mitre.org/wiki/Technique/T1130)
_Tactic: Execution, Persistence_

* Select Thumbprint, Issuer, Subject where Path equals "LocalMachine\Root"

> Monitor new certificates installed on a system that could be due to malicious activity. Check pre-installed certificates on new systems to ensure unnecessary or suspicious certificates are not present.

_[Sans](https://isc.sans.edu/forums/diary/Keep+An+Eye+on+your+Root+Certificates/23030/)_