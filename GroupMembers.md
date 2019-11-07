### Bypass User Account Control
_Defense Evasion, Privilege Escalation_

Monitor users in the local administrator group on system.

```
SELECT UserDomain, UserName, GroupName
```

* [Mitre - Bypass User Account Control](https://attack.mitre.org/wiki/Technique/T1088)

### Valid Accounts
_Defense Evasion, Persistence, Privilege Escalation_

Monitor for accounts that may have been created by an adversary for persistence.

```
SELECT UserDomain, UserName, GroupName
```

* [Mitre - Valid Accounts](https://attack.mitre.org/wiki/Technique/T1078)

### Account Manipulation
_Credential Access_

Monitor for modification of accounts in correlation with other suspicious activity.

```
SELECT UserDomain, UserName, GroupName
```

* [Mitre - Account Manipulation](https://attack.mitre.org/wiki/Technique/T1098)


# Accounts

- Unusual members of Administrators
- Unusual members of Power Users, Backup Operators, Remote Desktop Users, etc.