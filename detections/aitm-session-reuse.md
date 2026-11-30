# Detection: Session Reuse from Multiple IPs and Countries

| Field | Detail |
|-------|--------|
| **Detection name** | AiTM session reuse (possible token replay) |
| **Platform** | Microsoft Sentinel / Log Analytics (KQL) |
| **Data source** | `SigninLogs` (Microsoft Entra ID sign-in logs) |
| **Severity** | Medium (raise to High if followed by MFA method changes or inbox rule creation) |
| **MITRE ATT&CK** | [T1539 Steal Web Session Cookie](https://attack.mitre.org/techniques/T1539/), [T1557 Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/), [T1078.004 Valid Accounts: Cloud Accounts](https://attack.mitre.org/techniques/T1078/004/) |
| **Status** | Tested on synthetic data (Azure Data Explorer free cluster). Not yet validated against real sign-in data |

---

## 1. What it detects

In an AiTM attack, the victim signs in through the attacker's proxy, and the attacker then replays the stolen session cookie from their own machine. The same authenticated session can therefore appear from **two different IP addresses and two different countries**: first the victim's location (through the proxy), then the attacker's.

This rule flags successful sign-ins where a single session ID shows up from more than one IP **and** more than one country within the search window.

---

## 2. Query (KQL)

```kql
// AiTM session reuse: one session seen from multiple IPs AND countries
SigninLogs
| where TimeGenerated > ago(1d)
| where ResultType == "0"                    // successful sign-ins only
| extend Country = tostring(LocationDetails.countryOrRegion)
| summarize
    IPCount      = dcount(IPAddress),
    CountryCount = dcount(Country),
    IPs          = make_set(IPAddress),
    Countries    = make_set(Country),
    Apps         = make_set(AppDisplayName),
    FirstSeen    = min(TimeGenerated),
    LastSeen     = max(TimeGenerated)
    by UserPrincipalName, SessionId
| where IPCount > 1 and CountryCount > 1
| order by LastSeen desc
```

---

## 3. How it works

1. Keeps only successful sign-ins from the last 24 hours.
2. Extracts the country from the sign-in location data.
3. Groups events by user and session ID, then counts distinct IPs and countries.
4. Alerts when one session spans more than one IP and more than one country.

---

## 4. Known false positives

| Cause | Why it triggers | How to handle |
|-------|-----------------|---------------|
| Corporate or personal VPN | Traffic exits from varying countries | Allowlist known VPN egress IPs or ranges |
| Mobile users switching networks | Wi-Fi to cellular changes the IP | Require a country change, not just an IP change (already in this query) |
| Travelers | Real location changes | Cross-check with HR or travel info; review user history |
| Cloud-hosted or proxied apps | Sign-ins appear from provider IPs | Exclude known service IPs after review |

---

## 5. Tuning ideas

- Exclude trusted named locations and known VPN ranges.
- Raise severity if the same user also has a **new MFA method registered** or a **new inbox rule** shortly after the sign-in.
- Add a risk filter, for example only alert when the identity provider also flagged the sign-in as risky.
- Shorten the window (`ago(6h)`) to reduce noise if volume is high.

---

## 6. Analyst response checklist

1. Confirm with the user whether they were traveling or using a VPN.
2. Review the full sign-in history for that session: IPs, user agents, apps accessed, device details.
3. Check for follow-up actions: MFA method changes, inbox rules, mail forwarding, mass downloads.
4. If suspicious: **revoke the user's sessions**, reset their password, and remove any unknown MFA methods.
5. Search for other users who received the same phishing message or visited the same domain.
6. Document findings and update the detection's tuning notes.

---

## 7. Limitations

- Attackers who use a proxy in the **same country** as the victim will not trigger the country condition. Consider a variant that alerts on IP changes alone for high-value accounts.
- Depends on sign-in logs being collected and retained.
- This is a correlation rule and may not translate directly to Sigma, which handles simple event matching better than aggregation.

---

## 8. Testing plan

## 8. Testing plan

- [x] Run the query against synthetic sign-in data (see [tests/aitm-session-reuse-test.kql](tests/aitm-session-reuse-test.kql))
- [x] Record results and screenshot to `evidence/`
- [x] Update **Status** to "Tested on synthetic data"

**Result:** only `carol@contoso.test` (session `sess-003`) is flagged: the same session was used from two IP addresses in two countries (US and NL). Alice (normal use), Bob (IP change within one country), and Dave (a failed sign-in abroad) were correctly ignored.

![Test result: only carol@contoso.test sess-003 is flagged](evidence/aitm-session-reuse-result.png)

---

*Disclaimer: For defensive and educational purposes only.*
