### [Account Manipulation](https://attack.mitre.org/wiki/Technique/T1098)
_Tactic: Credential Access

* Select Message, where EventID is 4738

> Monitor for modification of accounts in correlation with other suspicious activity. Changes may occur at unusual times or from unusual systems. Especially flag events where the subject and target accounts differ or that include additional flags such as changing a password without knowledge of the old password.Use of credentials may also occur at unusual times or to unusual systems or services and may correlate with other suspicious activity. 