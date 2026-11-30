# Incident Response Playbook: Suspected AiTM Phishing Compromise

| Field | Detail |
|-------|--------|
| **Scenario** | A user's Microsoft 365 / Entra ID account is suspected compromised through Adversary-in-the-Middle (AiTM) phishing and session token theft |
| **Audience** | SOC analysts and IT administrators |
| **Status** | Draft, based on general incident response practice. Walked through once in a solo tabletop exercise on 11-25-26 (see [tabletop-exercise-bob.md](tabletop-exercise-bob.md)) and updated with the gaps it found |
| **Related** | [How AiTM works](../docs/how-aitm-works.md) / [Session reuse detection](../detections/aitm-session-reuse.md) / [MFA registration detection](../detections/aitm-mfa-registration-after-risky-signin.md) / [Hardening guide](../hardening/aitm-hardening-guide.md) |

> **Adapt before use.** Menu names, tools, and policies differ between organizations and change over time. Confirm each step against your current Microsoft documentation and your organization's incident response policy.

---

## 1. Process overview

```mermaid
flowchart LR
    A[1. Detect and triage] --> B[2. Contain]
    B --> C[3. Investigate scope]
    C --> D[4. Eradicate]
    D --> E[5. Recover]
    E --> F[6. Lessons learned]
```

---

## 2. Prerequisites: confirm before an incident

Check these in advance. Finding out mid-incident that a tool or log is missing costs time.

| Capability | Why it is needed | If unavailable |
|------------|------------------|----------------|
| Sign-in and audit logs with a known, sufficient retention period | Scope and timeline | Export what exists immediately; raise retention as a follow-up |
| Message trace and mailbox search | Finding recipients and clickers | Ask the email administrator to run the search |
| Ability to revoke sessions and reset passwords | Containment | Escalate to an identity administrator |
| Email gateway, DNS, or web filter blocking | Blocking the phishing domain | Block the sender and domain with a mail-flow rule; ask the network team for a DNS block |
| Endpoint protection status visible | Knowing whether devices have real-time protection | Check the device management inventory; treat unmanaged devices as unknown |

---

## 3. Phase 1: Detect and triage

**Typical triggers**
- Alert from the [session reuse detection](../detections/aitm-session-reuse.md)
- Alert from the [MFA registration detection](../detections/aitm-mfa-registration-after-risky-signin.md)
- A user reports a suspicious login page, or says they entered credentials on an unexpected site
- Identity provider risk alerts
- Reports of strange emails sent from a colleague's account

**Triage questions**

| Question | Why it matters |
|----------|----------------|
| Did the user click a link and sign in recently? | Confirms the likely entry point |
| Does the user recognize all recent sign-ins (location, device, app)? | Separates travel or VPN false positives from compromise |
| Were any MFA methods added or changed? | Indicates attacker persistence |
| Does the account have privileged roles? | Raises severity and urgency |

**Severity guide (adjust to your organization)**

| Level | Example |
|-------|---------|
| Low | Alert explained as VPN or travel, no suspicious follow-up activity |
| Medium | Unexplained session reuse, no evidence of data access |
| High | Confirmed attacker session, MFA change, inbox rules, or data access |
| Critical | Privileged or finance account compromised, or evidence of fraud attempts |

> **If more than one severity level applies, use the highest.** For example, a finance user with an attacker-registered MFA method is **Critical**.

**Notify immediately (High or Critical)**
- Security manager or incident lead.
- Finance leadership, if the user can approve or initiate payments: ask them to place a temporary hold on payments involving the affected users until the investigation is complete.
- The affected user's manager, once the user has been contacted.

**Record from the start:** time of detection, alert source, affected user, analyst name, and a running timeline of every action taken. A timeline entry is a fact with a time, for example: `10:25 - alert received: MFA registration detection fired for the user; status: investigating`.

---

## 4. Phase 2: Contain

**Goal:** cut off the attacker's access quickly, without destroying evidence.

Perform these in order, adjusting for your organization's policy:

1. **Preserve evidence first.** Export the relevant sign-in logs, audit logs, and mailbox activity for the user, since retention windows are limited.
2. **Block sign-in** for the affected account temporarily if the business can accept it. This freezes the situation while you work.
3. **Revoke all active sessions and refresh tokens** for the user.
4. **Reset the password** using a secure channel (not email from the possibly compromised account).
5. **Review and remove unrecognized MFA methods.** Do this carefully so that you don't remove the user's legitimate methods.
6. **Contact the user through a trusted channel** (phone call or in person), not through the suspect mailbox.

**Why order matters:** If you reset the password but leave an attacker-registered MFA method in place, the attacker can sign in again. Always check authentication methods as part of containment.

---

## 5. Phase 3: Investigate scope

**What did the attacker do after getting in?**

| Area | What to check |
|------|---------------|
| Sign-ins | All sign-ins for the account, with IPs, locations, user agents, and apps accessed |
| Authentication methods | New or changed MFA methods and when they were added |
| Mailbox rules | New inbox rules, especially those that forward, delete, or move messages |
| Mail forwarding | External forwarding set on the mailbox |
| Sent mail | Phishing or payment-fraud emails sent from the account |
| Files | Unusual downloads or sharing activity in SharePoint and OneDrive |
| Apps | New OAuth application consents granted by the user |
| Other users | Anyone else who received the same phishing email or visited the phishing domain |

**Example hunting query: new inbox rules (Sentinel).** This query is **untested**, so verify the table and field names in your own environment.

```kql
OfficeActivity
| where TimeGenerated > ago(7d)
| where Operation in ("New-InboxRule", "Set-InboxRule")
| project TimeGenerated, UserId, Operation, ClientIP, Parameters
| order by TimeGenerated desc
```

**Count who received and who clicked (scope the exposure)**
1. Run a message trace for the sender address, subject, and URL domain to list every recipient.
2. Check sign-in logs and web, DNS, or proxy logs for users who visited the phishing domain or signed in from the attacker's infrastructure.
3. Record totals: recipients, clickers, and sign-ins from attacker infrastructure. Treat every clicker as potentially compromised until their sessions are revoked and their sign-ins reviewed.

**Trace where the link came from**
1. Preserve the original email, including the full headers.
2. Identify the sender address and sending domain. Is it spoofed, a look-alike, or a legitimate account that was itself compromised (for example, a partner or colleague)?
3. Extract the URL and domain, then check the domain's registration date and reputation.
4. If the sender is a compromised legitimate account, notify its owner and add them to the incident.

**Find the source:** locate the phishing email, extract the malicious URL and domain, and identify which other users received or clicked it.

---

## 6. Phase 4: Eradicate

- Delete malicious inbox rules and remove external forwarding.
- Remove unauthorized OAuth app consents.
- Block the phishing domain and URL in email and web filtering.
- Remove the phishing email from all recipients' mailboxes.
- Confirm no attacker-registered authentication methods remain.
- Run the same investigation for **every other affected user**.

---

## 7. Phase 5: Recover

1. Re-enable the account only after containment and eradication are confirmed.
2. Have the user re-register MFA, ideally with a **phishing-resistant method** (passkey or security key).
3. Monitor the account closely for the next 30 days.
4. Notify affected parties. If fraudulent payment requests or data exposure may have occurred, involve finance, legal, and management, and follow your organization's notification obligations.
5. Communicate with the user clearly and without blame.

---

## 8. Phase 6: Lessons learned

Hold a short review within a week of closing the incident.

- What was the root cause, and how did the user's session get stolen?
- How long between compromise and detection? Between detection and containment?
- Did the detections fire? Which ones missed, and why?
- Which hardening controls would have prevented this? (See the [hardening guide](../hardening/aitm-hardening-guide.md).)
- Update detection tuning notes, training material, and this playbook.

**Useful metrics:** time to detect, time to contain, number of accounts affected.

---

## 9. Target response times (example targets, adjust to your organization)

| Action | Target |
|--------|--------|
| Acknowledge the alert | 15 minutes |
| Contact the affected user through a trusted channel | 30 minutes |
| Notify the security manager | 15 minutes after confirming the incident |
| Notify finance leadership (if the user has payment authority) | 30 minutes |
| Contain the account (sessions revoked, MFA removed, password reset) | 60 minutes |
| Complete scoping (all recipients and clickers identified) | 4 hours |

---

## 10. Quick-reference checklist

- [ ] Evidence exported and timeline started
- [ ] Security manager notified; finance payment hold requested (if the user has payment authority)
- [ ] Account blocked or restricted
- [ ] Sessions and refresh tokens revoked
- [ ] Password reset through a secure channel
- [ ] Unauthorized MFA methods removed
- [ ] Inbox rules and forwarding reviewed and cleaned
- [ ] OAuth consents reviewed
- [ ] Recipients and clickers counted; link source traced
- [ ] Phishing email, URL, and domain blocked and purged
- [ ] Other affected users identified and handled
- [ ] User re-enrolled with phishing-resistant MFA
- [ ] Stakeholders notified as required
- [ ] Lessons-learned review completed

---

## 11. MITRE ATT&CK reference

| Technique | Relevance |
|-----------|-----------|
| [T1566.002 Phishing: Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/) | Initial access |
| [T1557 Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/) | Credential and session interception |
| [T1539 Steal Web Session Cookie](https://attack.mitre.org/techniques/T1539/) | Session token theft |
| [T1556.006 Modify Authentication Process: MFA](https://attack.mitre.org/techniques/T1556/006/) | Persistence through added MFA methods |
| [T1078.004 Valid Accounts: Cloud Accounts](https://attack.mitre.org/techniques/T1078/004/) | Use of the stolen session |

---

## 12. Exercise log

| Date | Exercise type | Participants | Findings | Playbook updates made |
|------|---------------|--------------|----------|-----------------------|
| 11-25-26 | Tabletop (solo) | Samson Oragbon | 7 gaps found: no scoping step (who received or clicked), no link-source tracing, unstated tool prerequisites, no response-time targets, no notification step (security manager, finance payment hold), ambiguous severity rule, and a detection lookback that missed a delayed MFA registration. Organization level: ongoing staff training and environment hardening | Added scoping and source-tracing steps, a prerequisites table, target response times, a notify-immediately step, and a highest-severity rule; extended the MFA detection tuning notes (see tabletop-exercise-bob.md) |

---

*Disclaimer: For defensive and educational purposes only.*

