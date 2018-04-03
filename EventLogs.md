Check out [Notable Event Log Entries](https://github.com/TonyPhipps/THRecon/wiki/Notable-Event-Log-Entries)

### [Account Manipulation](https://attack.mitre.org/wiki/Technique/T1098)
_Tactic: Credential Access_

* Select Message, where EventID is 4738

> Monitor for modification of accounts in correlation with other suspicious activity. Changes may occur at unusual times or from unusual systems. Especially flag events where the subject and target accounts differ or that include additional flags such as changing a password without knowledge of the old password.Use of credentials may also occur at unusual times or to unusual systems or services and may correlate with other suspicious activity. 

### [Create Account](https://attack.mitre.org/wiki/Technique/T1136)
_Tactic: Persistence_

* Select Message, where EventID is 4720

>  Generated when a user account is created on a Windows system and domain controller. Perform regular audits of domain and local system accounts to detect suspicious accounts that may have been created by an adversary. 