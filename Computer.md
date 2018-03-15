### [Hypervisor](https://attack.mitre.org/wiki/Technique/T1062)
_Tactic: Persistence_

* Select HypervisorPresent where HypervisorPresent equal True

> Monitor for hypervisor being present. Note that some rootkits may operate a hypervisor in such a way that hides it from the operating system, so this tool alone should be considered inconclusive if no hypervisor is reported.