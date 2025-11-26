:

🛡️ New Hire Old Artifacts (THM – Medium)
Endpoint Compromise Investigation Using Splunk
📌 Summary

This investigation was performed as a SOC Analyst for TryNotHackMe MSSP, focusing on a workstation (FIN-WS-004) from Widget LLC’s Finance Department. The endpoint security product was disabled during December 2021, and no prior analysis had been performed.
My task was to use Splunk telemetry to analyze historical endpoint activity, identify malicious binaries, uncover registry tampering, detect persistence mechanisms, and reconstruct the full attack chain.



🧠 Investigation Overview

Objective:
Identify malicious activity on FIN-WS-004 by analyzing logs related to process execution, registry changes, network connections, and PowerShell tampering techniques.


New hire old artifacts-THM

Tools & Data Sources:

Splunk

Sysmon logs

Windows Event Logs

PowerShell logs

MITRE ATT&CK



🔍 What I Did
1. Identified Password-Stealing Utility Execution

Detected a suspicious Web Browser Password Viewer binary via Splunk searches using keyword filters.
✔ Extracted full execution path using process telemetry.



2. Found Another Malicious Binary in Same Folder

Filtered Splunk’s Image and OriginalFileName fields to identify an additional malicious executable from the same directory.



3. Detected Malicious Outbound Connections

Using EventCode=3 (network connections), identified two outbound connections to the same malicious IP (defanged).



4. Observed Registry Modification for Defense Evasion

The same binary modified a registry key linked to Windows Defender tampering.


5. Found Evidence of Process Termination & File Deletion

Using the keyword taskkill, identified two binaries that were terminated + deleted to cover tracks.

6. Analyzed PowerShell Abuse

Found a sequence of commands altering Windows Defender preferences.
Extracted the last executed command and captured all four IDs set by the attacker.

7. Identified a Second Malicious Binary in AppData

Searched directory patterns (C:\Users\Finance01\AppData\) and discovered execution of another binary (EasyCalc).

8. Extracted DLL Sideloading Activity

Found three DLLs loaded by the malicious AppData binary using search filters on ImageLoaded and dll.
DLLs extracted: ffmpeg.dll, nw.dll, nw_elf.dll



🚨 Key Findings

A browser password-stealing utility executed on the system.

Another malicious binary executed from the same suspicious folder.

The binary made two outbound connections to a known malicious IP.

Malware modified a registry key to weaken Windows Defender.

Attackers used taskkill to kill processes and delete binaries.

PowerShell abuse to modify four Defender IDs, altering protections.

Execution of another malware from AppData\Roaming, which loaded multiple DLLs.


🧩 MITRE ATT&CK Mapping
| Tactic            | Technique                            | ID            |
| ----------------- | ------------------------------------ | ------------- |
| Credential Access | Credential Dumping (Password Viewer) | **T1003**     |
| Execution         | Malicious Binary Execution           | **T1204**     |
| Persistence       | Registry Run Key Modification        | **T1547.001** |
| Defense Evasion   | Disable/Modify Windows Defender      | **T1562.001** |
| Defense Evasion   | Process Termination & File Deletion  | **T1070**     |
| Discovery         | DLL Enumeration                      | **T1083**     |
| Command & Control | Malicious Outbound Traffic           | **T1071**     |
|                   |                                      |               |
		
🧪 IOCs
| Type                  | Value                          |
| --------------------- | ------------------------------ |
| Malicious Binary      | (from Q1 + Q3 paths)           |
| Malicious IP          | 2[.]56[.]59[.]42 (from page 3) |
| Registry Key Modified | (from Q5 registry entry)       |
| DLLs Loaded           | ffmpeg.dll, nw.dll, nw_elf.dll |


🎯 What I Learned
How to correlate process, network, and registry logs in Splunk.

How malware achieves persistence and stealth with registry changes.

How to identify malicious binaries and DLL sideloading.

How attackers tamper with Windows Defender using PowerShell.

How to validate a SOC alert using IOCs and attack-chain reconstruction.


🏁 Conclusion
The incident was confirmed as a true positive, involving password-stealing malware, defense evasion, registry tampering, lateral behavior, and DLL sideloading.
The attacker attempted to cover tracks by killing processes and deleting files, but Splunk telemetry allowed full reconstruction of the attack chain.
This investigation demonstrates competency in endpoint forensics, Splunk analysis, and SOC triage methodology.

