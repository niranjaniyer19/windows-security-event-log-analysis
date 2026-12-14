# Investigation Report: Windows Logon Events

## 1. Objective
Review Windows Security audit logs and identify examples of successful and failed interactive logon events.

## 2. Environment
- Operating system: Windows 11
- Tool: Windows Event Viewer
- Log: Windows Logs → Security

## 3. Evidence Reviewed

| Event ID | Event description | Audit result | Logon Type |
|---|---|---|---|
| 4624 | An account was successfully logged on | Audit Success | 2 |
| 4625 | An account failed to log on | Audit Failure | 2 |

Sanitised screenshots are stored in the `Screenshots/` folder.

## 4. Analysis
The reviewed Event ID 4624 entry records a successful interactive logon. The reviewed Event ID 4625 entry records a failed interactive logon. Both show Logon Type 2.

These observations demonstrate how Windows records successful and unsuccessful interactive logon activity. The available screenshots do not provide enough information to establish that the two events are a matched pair from one test sequence.

During the exercise, a deliberate incorrect sign-in was attempted. However, the event details examined during the session included a status/substatus combination that did not clearly match an ordinary incorrect-password attempt. For that reason, this report does not attribute the displayed 4625 event conclusively to that test.

## 5. Conclusion
Windows Event Viewer can be used to identify and classify logon activity. Event ID 4624 indicates a successful logon, Event ID 4625 indicates a failed logon, and Logon Type 2 indicates an interactive logon.

A SOC analyst should not treat a single failed logon as proof of an attack. Further investigation should correlate the event with account details, status and substatus codes, source information, timestamps, and surrounding activity.

## 6. Limitations
This was a beginner-level event-log review. It did not include automated correlation, threat attribution, malware analysis, or a full incident response process.
