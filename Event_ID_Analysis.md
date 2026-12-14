# Windows Security Event ID Analysis

## Event ID 4624 — Successful Logon
**Meaning:** Windows records this event when an account successfully logs on.

**Observed in this project:**
- Event ID: `4624`
- Audit category: `Audit Success`
- Logon Type: `2`

**Interpretation:** Logon Type 2 represents an interactive logon, such as a user signing in locally at the computer.

## Event ID 4625 — Failed Logon
**Meaning:** Windows records this event when an account logon attempt fails.

**Observed in this project:**
- Event ID: `4625`
- Audit category: `Audit Failure`
- Logon Type: `2`

**Interpretation:** The event represents a failed interactive logon. The event alone does not identify an attacker or prove that the activity was malicious.

## Logon Type 2 — Interactive
Logon Type 2 is associated with an interactive sign-in at the local computer, for example through the Windows sign-in screen.

## Analyst Notes
- A failed logon can be caused by an ordinary user mistake, an automated process, or malicious activity.
- Review the account, failure status/substatus, source address, process, and nearby events where available.
- Correlate multiple events and their context before deciding whether activity is suspicious.
- Keep sensitive values private when sharing screenshots publicly.
