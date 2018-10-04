Notable Event Log EventID's for Incident Response, Threat Hunting, Forensics, etc

### Security Events

| EventID | Description    | 
|:-------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| 1100    | Event Log Service shutdown                                         | 
| 1102    | Audit log cleared                                                  | 
| 24586   | Error encountered converting volume                                | 
| 24592   | Attempt to automatically restart conversion on volume %2 failed    | 
| 24593   | Metadata write: Volume %2 returning errors while trying to modify metadata If failures continue, decrypt volume                                    | 
| 24594   | Metadata rebuild: attempt to write a copy of metadata on volume %2 failed and may appear as disk corruption If failures continue, decrypt volume   | 
| 4618    | Monitored security event pattern occurred                          | 
| 4621    | Administrator recovered system from CrashOnAuditFail. Users who are not administrators will now be allowed to log on. Some auditable activity might not have been recorded. | 
| 4624    | Account successfully logged on                                     | 
| 4625    | Failed Login                                                       | 
| 4634    | Logoff                                                             | 
| 4648    | Logon Attempted with Explicit Credentials                          | 
| 4649    | Replay attack detected                                             | 
| 4657    | Registry value modified                                            | 
| 4672    | Special privileges assigned to new logon                           | 
| 4688    | New process created                                                | 
| 4689    | Process terminated                                                 | 
| 4692    | Backup of data protection master key attempted                     | 
| 4693    | Recovery of data protection master key attempted                   | 
| 4697    | Service installed                                                  | 
| 4698    | Scheduled task creation                                            | 
| 4699    | Scheduled task deleted                                             | 
| 4700    | Scheduled task enabled                                             | 
| 4701    | Scheduled task disabled                                            | 
| 4702    | Scheduled task updated                                             | 
| 4706    | New trust was created to a domain                                  | 
| 4713    | Kerberos policy changed                                            | 
| 4714    | Encrypted data recovery policy changed                             | 
| 4715    | Audit policy (SACL) on an object changed                           | 
| 4716    | Trusted domain information modified                                | 
| 4719    | System audit policy changed                                        | 
| 4720    | User account created                                               | 
| 4724    | Attempt to reset an account password                               | 
| 4727    | Security-enabled global group was created                          | 
| 4728    | Member was added to a security-enabled global group                | 
| 4731    | Security-enabled local group created                               | 
| 4732    | Member was added to a security-enabled local group                 | 
| 4735    | Security-enabled local group was changed                           | 
| 4737    | Security-enabled global group changed                              | 
| 4738    | User account changed                                               | 
| 4739    | Domain Policy changed                                              | 
| 4740    | Account locked out                                                 | 
| 4754    | Security-enabled universal group created                           | 
| 4755    | Security-enabled universal group changed                           | 
| 4756    | Member was added to a security-enabled universal group             | 
| 4764    | Group type changed                                                 | 
| 4765    | SID History was added to an account                                | 
| 4766    | Attempt to add SID History to an account failed                    | 
| 4767    | Account Unlocked                                                   | 
| 4768    | (DC) Kerberos authentication ticket (TGT) requested                |
| 4769    | (DC) Kerberos service ticket requested                             |
| 4776    | Attempt to validate credentials for account                        |
| 4778    | RDP session reconnected                                            |
| 4779    | RDP session disconnected                                           |
| 4780    | ACL set on accounts which are members of administrators groups     | 
| 4794    | Attempt made to set the Directory Services Restore Mode            | 
| 4816    | RPC detected an integrity violation while decrypting an incoming message                       | 
| 4865    | Trusted forest information entry added                             | 
| 4866    | Trusted forest information entry removed                           | 
| 4867    | Trusted forest information entry modified                          | 
| 4868    | Certificate manager denied a pending certificate request           | 
| 4882    | Security permissions for Certificate Services changed              | 
| 4885    | Audit filter for Certificate Services changed                      | 
| 4890    | Certificate manager settings for Certificate Services changed      | 
| 4892    | Property of Certificate Services changed                           | 
| 4896    | One or more rows have been deleted from the certificate database   | 
| 4897    | Role separation enabled                                            | 
| 4906    | CrashOnAuditFail value has changed                                 | 
| 4907    | Auditing settings on object changed                                | 
| 4908    | Special Groups Logon table modified                                | 
| 4912    | Per-User Audit Policy changed                                      | 
| 4946    | Windows Firewall exception list change                             | 
| 4950    | A Windows Firewall setting has changed (local only)                | 
| 4960    | IPsec dropped an inbound packet that failed an integrity check     | 
| 4961    | IPsec dropped an inbound packet that failed a replay check         | 
| 4962    | IPsec dropped an inbound packet that failed a replay check inbound packet had too low a sequence number to ensure it not a replay                  | 
| 4963    | IPsec dropped an inbound clear text packet that should have been secured | 
| 4964    | Special groups assigned to a new logon                             | 
| 4965    | IPsec received a packet from a remote computer with an incorrect Security Parameter Index (SPI) | 
| 4976    | During Main Mode negotiation, IPsec received an invalid negotiation packet | 
| 4977    | During Quick Mode negotiation, IPsec received an invalid negotiation packet | 
| 4978    | During Extended Mode negotiation, IPsec received an invalid negotiation packet | 
| 4983    | IPsec Extended Mode negotiation failed corresponding Main Mode security association has been deleted                                               | 
| 4984    | IPsec Extended Mode negotiation failed corresponding Main Mode security association has been deleted                                               | 
| 5027    | Windows Firewall Service unable to retrieve the security policy from the local storage service will continue enforcing the current policy          | 
| 5028    | Windows Firewall Service unable to parse the new security policy service will continue with currently enforced policy                              | 
| 5029    | Windows Firewall Service failed to initialize the driver service will continue to enforce the current policy                                       | 
| 5030    | Windows Firewall Service failed to start                           | 
| 5035    | Windows Firewall Driver failed to start                            | 
| 5037    | Windows Firewall Driver detected critical runtime error Terminating| 
| 5038    | Code integrity determined that the image hash of a file is not valid | 
| 5120    | OCSP Responder Service Started                                     | 
| 5121    | OCSP Responder Service Stopped                                     | 
| 5122    | Configuration entry changed in OCSP Responder Service              | 
| 5123    | Configuration entry changed in OCSP Responder Service              | 
| 5124    | Security setting updated on the OCSP Responder Service             | 
| 5140    | Network share object accessed                                      | 
| 5142    | Network share object added                                         | 
| 5143    | Network share object changed                                       | 
| 5144    | Network share object deleted                                       | 
| 5158    | The Windows Filtering Platform has permitted a bind to a local port.                           | 
| 5376    | Credential Manager credentials were backed up                      | 
| 5377    | Credential Manager credentials were restored from a backup         | 
| 5447    | Windows Filtering Platform filter changed                          | 
| 5453    | IPsec negotiation with a remote computer failed because the IKE and AuthIP IPsec Keying Modules (IKEEXT) service is not started                    | 
| 5480    | IPsec Services failed to get the complete list of network interfaces on the computer | 
| 5483    | IPsec Services failed to initialize RPC server IPsec Services could not be started             | 
| 5484    | IPsec Services has experienced a critical failure and has been shut down  | 
| 5485    | IPsec Services failed to process some IPsec filters on a plug-and-play event for network interfaces  | 
| 6145    | One or more errors occurred while processing security policy in the Group Policy objects       | 
| 6273    | Network Policy Server denied access to a user                      | 
| 6274    | Network Policy Server discarded the request for a user             | 
| 6275    | Network Policy Server discarded the accounting request for a user  | 
| 6276    | Network Policy Server quarantined a user                           | 
| 6277    | Network Policy Server granted access to a user but put it on probation because the host did not meet the defined health policy                     | 
| 6278    | Network Policy Server granted full access to a user because the host met the defined health policy                                                 | 
| 6279    | Network Policy Server locked the user account due to repeated failed authentication attempts   | 
| 6280    | Network Policy Server unlocked the user account                    | 


### Microsoft-Windows-Sysmon/Operational

| EventID | Description                                           | 
|:-------:|-------------------------------------------------------| 
| 1       | Process creation                                      | 
| 2       | A process changed a file creation time                | 
| 3       | Network connection                                    | 
| 4       | Sysmon service state changed                          | 
| 5       | Process terminated                                    | 
| 6       | Driver loaded                                         | 
| 7       | Image loaded                                          | 
| 8       | CreateRemoteThread                                    | 
| 9       | RawAccessRead                                         | 
| 10      | ProcessAccess                                         | 
| 11      | FileCreate                                            | 
| 12      | RegistryEvent (Object create and delete)              | 
| 13      | RegistryEvent (Value Set)                             | 
| 14      | RegistryEvent (Key and Value Rename)                  | 
| 15      | FileCreateStreamHash                                  | 
| 17      | PipeEvent (Pipe Created)                              | 
| 18      | PipeEvent (Pipe Connected)                            | 
| 19      | WmiEvent (WmiEventFilter activity detected)           | 
| 20      | WmiEvent (WmiEventConsumer activity detected)         | 
| 21      | WmiEvent (WmiEventConsumerToFilter activity detected) | 
| 255     | Error                                                 | 


### System Events

| EventID | Description                                                |
| :---: | :----------------------------------------------------------- |
| 104   | Event Log was Cleared                                        |
| 1001  | System Crash                                                 |
| 7022  | Service hung on starting                                     |
| 7023  | Service terminated with error                                |
| 7024  | Service terminated with the following service-specific error |
| 7026  | The boot-start or system-start driver(s) [did not/failed to] load |
| 7030  | Service Creation Errors                                      |
| 7031  | Service terminated unexpectedly                              |
| 7032  | Service tried to take a corrective action (1) after the unexpected termination of the % service |
| 7034  | service terminated unexpectedly                              |
| 7035  | The [Service Name] service was successfully sent a [start/stop] control |
| 7036  | The [Service Name] service entered the [Status] state        |
| 7040  | The service state has changed                                |
| 7045  | A service was installed in the system                        |


### Application

| EventID | Description     |
| :---: | :---              |
| 1001  | Application Crash |
| 1002  | Application Hang  |
| 1003  | Application Error |


### Microsoft-Windows-PrintService/Operational Events

| EventID | Description       |
| :---:   | :---              |
| 307     | Printing Document |


### Microsoft-Windows-Kernel-PnP/Device Configuration

| EventID | Description                 |
| :---: | :---                          |
| 400   | New Mass Storage Installation |
| 410   | New Mass Storage Installation |


### Microsoft-Windows-TaskScheduler/Operational

| EventID | Description   |
| :---: | :-------------- |
| 106   | Task Scheduled  |
| 140   | Task Updated    |
| 141   | Task Removed    |
| 200   | Task Executed   |
| 201   | Task Completed  |


### Microsoft-Windows-Powershell/Operational

| EventID | Description                  |
| :-----: | :--------------------------- |
| 4103    | Pipeline executed            |
| 4104    | Scriptblock executed         |
| 40961   | PowerShell Console Starting  |
| 40962   | PowerShell Console Started   |
| 24577   | Powershell script ran        |


### Microsoft-Windows-PowerShell/Operational

| EventID | Description                          | 
|:-------:|--------------------------------------| 
| 8193, 8194 | Session created                   |
| 8197    | Session Closed                       |
| 53504   | Records the authenticating user      |


### Windows PowerShell

| EventID | Description                          | 
|:-------:|--------------------------------------| 
| 400     | Engine started                       |
| 403     | Engine stopped                       |
| 800     | Includes partial script code         |


### Microsoft-Windows-PowerShell/Analytic

| EventID | Description                          | 
|:-------:|--------------------------------------| 
| 32850   | Creating a server remote session     |
| 32867   | PowerShell input object              |
| 32868   | PowerShell output object             |


### Microsoft-Windows-Windows Firewall With Advanced Security/Firewall

| EventID | Description                               | 
|:-------:|-------------------------------------------| 
| 2002    | Windows Defender Firewall setting changed |
| 2004    | Firewall Rule Added                       | 
| 2005    | Firewall Rule Changed                     | 
| 2006    | Firewall Rule Deleted                     | 
| 2033    | Firewall Rule Deleted                     | 
| 2009    | Firewall Failed to load group policy      | 


### Microsoft-Windows-RemoteDesktopServices-RdpCoreTS/Operational

| EventID | Description                                 | 
|:-------:|---------------------------------------------| 
| 131     | Accepted new TCP connection                 |
| 140     | Connection failed; bad username or password |


### Microsoft-Windows-TerminalServices-RDPClient/Operational

| EventID | Description                          | 
|:-------:|--------------------------------------| 
| 1024    | RDP connection attempt               |
| 1025    | RDP connection made                  | 
| 1102    | multi-transport connection attempt   | 
| 1103    | multi-transport connection made      | 


### Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational

| EventID | Description                          | 
|:-------:|--------------------------------------| 
| 1149    | User authentication succeeded        |


### Microsoft-Windows-TerminalServices-LocalSessionManager/Operational

| EventID | Description                                        | 
|:-------:|----------------------------------------------------| 
| 21      | Session logon succeeded                            |
| 22      | Shell start notification received                  |
| 23      | Session logoff succeeded                           |
| 24      | Session has been disconnected                      |
| 25      | Session reconnection succeeded                     |
| 39      | Session <X> has been disconnected by session <Y>   |
| 40      | Session <X> has been disconnected, reason code <Z> |


### Microsoft-Windows-SmbClient/Security

| EventID | Description                          | 
|:-------:|--------------------------------------| 
| 31001   | Failed login to destination          |


### Microsoft-Windows-WMI-Activity/Operational

| EventID | Description                              | 
|:-------:|------------------------------------------| 
| 5857    | Provider started                         |
| 5858    | Provider error                           |
| 5860    | Registration of Temporary Event Consumer |
| 5861    | Registration of Permanent Event Consumer |


### Microsoft-Windows-WinRM/Operational

| EventID | Description                          | 
|:-------:|--------------------------------------| 
| 6       | WSMan Session created                |
| 8 15, 16, 33 | WSMan Session deinitialization  |
| 81           | Processing Client Request       |
| 82           | Entering the plugin             |
| 134          | Sending response                |
| 91           | Session Created                 |
| 168          | Authenticating attempt          |
| 169          | Authentication success          |


### Microsoft-Windows-AppLocker/MSI and Script

| EventID | Description                          | 
|:-------:|--------------------------------------| 
| 8005    | Allowed to run                       |
| 8006    | Would have blocked                   |

Sources
* [Detecting Lateral Movement through Tracking Event Logs - JPCERT Coordination Center](https://www.jpcert.or.jp/english/pub/sr/20170612ac-ir_research_en.pdf)
* [Appendix L: Events to Monitor](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)
* [Spotting the Adversary with Windows Event Log Monitoring](https://msdnshared.blob.core.windows.net/media/2017/10/Spotting_the_Adversary_with_Windows_Event_Log_Monitoring.pdf)
* [Microsoft Docs - Events to Monitor](https://github.com/MicrosoftDocs/windowsserverdocs/blob/master/WindowsServerDocs/identity/ad-ds/plan/Appendix-L--Events-to-Monitor.md)
* [Microsoft Docs - Sysmon](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)
* [Windows RDP-Related Event Logs: The Client Side of the Story](https://nullsec.us/windows-rdp-related-event-logs-the-client-side-of-the-story/)
* [Auditing Remote Desktop Services Logon Failures (Part 1)](http://purerds.org/remote-desktop-security/auditing-remote-desktop-services-logon-failures-1/)
* [Windows RDP-Related Event Logs: Identification, Tracking, and Investigation](https://ponderthebits.com/2018/02/windows-rdp-related-event-logs-identification-tracking-and-investigation/)
* [Basics of Tracking WMI Activity](https://www.darkoperator.com/blog/2017/10/14/basics-of-tracking-wmi-activity)
* [Investigating PowerShell Attack](https://www.blackhat.com/docs/us-14/materials/us-14-Kazanciyan-Investigating-Powershell-Attacks-WP.pdf)


* [DonatStudios.com Markdown table formatter](https://donatstudios.com/CsvToMarkdownTable)