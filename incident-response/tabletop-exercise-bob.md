# Tabletop Exercise: Suspected AiTM Compromise of a User Account

| Field | Detail |
|-------|--------|
| **Playbook tested** | [AiTM Incident Response Playbook](aitm-incident-response-playbook.md) |
| **Exercise date** | 11-25-26 |
| **Format** | Solo walkthrough (discussion-based, no live systems) |
| **Duration** | 129 minutes |
| **Facilitator / analyst** | Samson Oragbon |
| **Scenario data** | Synthetic data from the [MFA registration detection test](../detections/aitm-mfa-registration-after-risky-signin.md) |

> This is a fictional scenario. All users, IP addresses, and events are synthetic.

---

## 1. Objective

To test whether the playbook gives enough direction to respond to a realistic AiTM compromise, and to record the gaps found.

---

## 2. Scenario and injects

An "inject" is a new piece of information revealed during the exercise.

### Inject 1: The alert (10:25)
My SIEM raises an alert from the MFA registration detection. User `bob@contoso.test` had a **high-risk successful sign-in at 10:00** from `192.0.2.99`, and a **new MFA method was registered at 10:20** from the same IP.

### Inject 2: Context (10:30)
Bob works in the **finance team** and can approve payment requests.

### Inject 3: Mailbox review (10:45)
Analyst find a **new inbox rule** created on Bob's mailbox at 10:22 that moves any email containing the word "invoice" to the RSS Subscriptions folder and forwards a copy to an external address.

### Inject 4: Wider scope (11:15)
A search of recent sign-ins shows two more users with risky sign-ins: `carol@contoso.test` (medium risk, 11:00) and `dave@contoso.test` (high risk, 12:00 on the previous timeline). Neither has registered a new MFA method.

### Inject 5: User contact (11:30)
Analyst reach Bob by phone, and ask him about the time of signing in. He said he clicked a "shared document" link around 09:55 after he signed in. He doesn't recognize the new MFA method.

---

## 3. Response log

### Phase 1: Detect and triage

| Question | Answer |
|----------|--------|
| Is this a true positive or a false positive? Why? | Yes it is a True positive. Because it waited for 20 minutes to sign-in with a new MFA and its a risky sign-in |
| What severity do I assign, and why? | Critical. The playbook's severity guide rates a compromised finance account as Critical, and Bob can approve payments, so a stolen session could lead to financial fraud. The confirmed MFA change alone would be High, so I use the highest applicable level. |
| What do I record in the timeline first? | 10:00 - high-risk successful sign-in for bob@contoso.test from 192.0.2.99. 10:20 - new MFA method registered from the same IP. 10:25 - alert received from the MFA registration detection; status: investigating. 10:30 - Bob confirmed as finance team member with payment approval authority; severity set to Critical. |
| Playbook steps used | Phase 1: Detect and triage (triage questions and severity guide) |
| **Gap or unclear point in the playbook** | How many people are involved in clicking the shared document linked |

### Phase 2: Contain

| Question | Answer |
|----------|--------|
| What are my first three actions, in order? | First i will revoke Bob sessions, remove the unknown new MFA method, reset his password and delete the inbox rule and forwarding. |
| How do I decide whether to block the account? | I will block Bob mailbox that is sending any word that contain "invoice" to an external address in his email,and confirm by verifying from him that he click a link from a share document. |
| Who do I need to tell right away (user, manager, finance)? | I will tell my security manager, to tell finance leadership to stop any payment from those involved until investigation is completed and they will be notified |
| Playbook steps used | Phase 2: Contain (revoke sessions, reset password, remove MFA methods, contact the user by a trusted channel). Notifying the security manager and finance leadership was not covered at the time of the exercise (see Gap 5) |
| **Gap or unclear point in the playbook** | where do the share link document originated from? |

### Phase 3: Investigate scope

| Question | Answer |
|----------|--------|
| What logs or tables do I check, and in what order? | The sign in logs, the system log and the audit trail log |
| How do I find the phishing email and other recipients? | From the audit trail log and email trace log that captured his originality |
| What do I do about Carol and Dave? | I will verify if Carol and Dave has click on the share document link also |
| What evidence might I have lost if I waited? | The log retention limit, the attacker IP and session, and the phishing email if deleted. |
| Playbook steps used | Phase 3: Investigate scope (sign-ins, mailbox rules, sent mail, "Find the source", other affected users) |
| **Gap or unclear point in the playbook** | we still do not know how many users has clicked the share link document |

### Phase 4: Eradicate

| Question | Answer |
|----------|--------|
| What do I remove or clean up? | By deleting the inbox rule and forwarding, removing the attacker's MFA method and any app consents, purging the phishing email from all mailboxes, and blocking the domain at the email gateway, DNS, or web filter. |
| How do I block the phishing domain? | Block the domain and URL at the email gateway, DNS filter, and web proxy; add a mail-flow rule to block the sender; and submit the URL to the security team's threat intelligence list. If none of these tools is available, ask the network or email administrator to apply the block. |
| Playbook steps used | Phase 4: Eradicate (delete inbox rules and forwarding, remove OAuth consents, block the domain, purge the phishing email, confirm no attacker MFA methods remain) |
| **Gap or unclear point in the playbook** | We do not know if security software real time protection was installed on the system or not? |

### Phase 5: Recover and communicate

| Question | Answer |
|----------|--------|
| When is it safe to re-enable Bob's account? | After it has been confirmed that the link has been block and eradicated from the network and also require that his sessions had been revoked, the attacker's MFA method is gone, and he's re-enrolled (ideally with a passkey) |
| What do I tell Bob? What do I tell finance and management? | Educate him on phishing email technique and ways to identify them, tell finance and management that the situation is resolved and train all involved about phishing email technique and ways of identification |
| Could any fraudulent payments have occurred, and who checks? | verify by asking if any payment has been initiated and approved by Bob, Carol, or Dave, within the time frame and confirm by those who have approval of invoices payment |
| Playbook steps used | Phase 5: Recover (re-enable only after containment is confirmed, re-enroll with phishing-resistant MFA, monitor for 30 days, notify stakeholders) |
| **Gap or unclear point in the playbook** | Timeframe of reaching out to find-out from Bob and other involved |

### Phase 6: Lessons learned

| Question | Answer |
|----------|--------|
| Which control would have prevented this? | Authentication is bound to the real website's domain, so it fails on a look-alike proxy page. |
| Did the detections fire as expected? What would have been missed? | Yes. The MFA registration detection fired for Bob (risky sign-in at 10:00, MFA method registered at 10:20). It would have missed a registration made more than an hour after the risky sign-in, as in Carol's test case, which is why I recommended a longer lookback. |
| What would I change in training or hardening? | I would hardening my network with security software for real time automation and train my staff more on phishing technique observation |
| Playbook steps used | Phase 6: Lessons learned. Root cause, time to detect and contain, detection review, and which hardening controls would have prevented this (see the hardening guide) |

---

## 4. Gap register

Weaknesses found in the playbook, with the specific change made or planned.

| # | Gap found | Severity | Where it is fixed | Fix applied? |
|---|-----------|----------|-------------------|--------------|
| 1 | No step to count how many users received or clicked the phishing link | High | Playbook, Phase 3: new "Count who received and who clicked" steps | Yes |
| 2 | No step to trace where the phishing link originated | Medium | Playbook, Phase 3: new "Trace where the link came from" steps | Yes |
| 3 | Playbook assumes tools (message trace, real-time protection, log retention) that may not exist | Medium | Playbook: new "Prerequisites: confirm before an incident" table with fallbacks | Yes |
| 4 | No target times for contacting the user and the other affected people | Medium | Playbook: new "Target response times" table | Yes |
| 5 | No step to notify the security manager and finance leadership (payment hold) | High | Playbook, Phase 1: new "Notify immediately" step | Yes |
| 6 | Severity guide is ambiguous when two levels apply (finance user plus attacker MFA method: High or Critical?) | Medium | Playbook, Phase 1: severity guide now says the highest applicable level is used | Yes |
| 7 | Detection misses a delayed MFA registration (Carol's came 3 hours after her risky sign-in, outside the 1-hour window) | Medium | MFA registration detection, Tuning ideas: longer lookback for high-risk sign-ins | Yes |

---

## 5. Summary

**What worked well:** The SIEM alert gave enough detail (user, times, IP addresses) to start triage, and the playbook's containment and eradication steps covered my plan: revoke sessions, remove the unknown MFA method, reset the password, and delete the inbox rule and forwarding.

**What needs improvement:** The playbook needed scoping steps, a way to trace the link's source, a tool prerequisites check, response-time targets, and notification steps (see the gap register). For the organization: real-time security automation and ongoing phishing awareness training.

**Playbook changes made as a result:** Added "Count who received and who clicked", "Trace where the link came from", a prerequisites table, target response times, a "Notify immediately" step, and a clearer severity rule (see the gap register for the exact locations).

---

*Disclaimer: Fictional scenario for defensive training and educational purposes only.*

