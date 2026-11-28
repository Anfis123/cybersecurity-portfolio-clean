
# Phishing Email Investigation — ParrotPost

## Case Information

- **Case ID:** SOC-001
- **Date:** 28 November 2026
- **Category:** SOC / Digital Fraud Investigation
- **Incident Type:** Credential Harvesting
- **Environment:** TryHackMe — ParrotPost
- **Assessment Type:** Guided hands-on investigation
- **Status:** Completed
- **Verdict:** Confirmed Phishing
- **Potential Severity:** High

## 1. Executive Summary

This investigation examined a suspicious email impersonating the ParrotPost webmail service.

The email claimed that unusual account activity had been detected and instructed the recipient to verify their account through an attached web page.

Visual inspection, email header analysis, attachment deobfuscation, and controlled dynamic analysis identified a credential harvesting mechanism.

The HTML attachment contained multiple layers of encoding designed to conceal its underlying content and functionality.

Dynamic analysis using synthetic credentials confirmed that the phishing page transmitted submitted information to a credential collection endpoint.

The investigation concluded that the email was a phishing attempt designed to collect user credentials.

All testing was conducted within an authorized TryHackMe laboratory environment.

## 2. Investigation Objectives

- Determine whether the suspicious email is legitimate or malicious.
- Identify social engineering techniques.
- Examine email headers and sending infrastructure.
- Analyze the suspicious HTML attachment.
- Identify encoding and obfuscation techniques.
- Investigate the credential submission mechanism.
- Identify Indicators of Compromise (IOCs).
- Assess potential business and security impact.
- Develop incident response and remediation recommendations.

## 3. Tools and Methodology

### Tools Used

- Kali Linux
- Linux command-line utilities
- Python 3
- Python email module
- Python HTML module
- Base64 decoder
- IP geolocation lookup
- Firefox Developer Tools
- Firefox Network Monitor
- TryHackMe AttackBox

### Investigation Methodology

1. Initial email triage.
2. Social engineering analysis.
3. Email header inspection.
4. Static attachment analysis.
5. Content extraction and deobfuscation.
6. Controlled dynamic analysis.
7. Network traffic inspection.
8. Evidence collection.
9. Risk assessment.
10. Incident response recommendations.

## 4. Evidence Collection

The investigation examined the original EML message and its associated HTML attachment.

### Evidence Sources

- Original email message in EML format.
- Email headers and routing information.
- HTML attachment.
- Decoded HTML content.
- JavaScript references.
- HTTP network requests.
- Server responses.
- Simulated credential collection log.

Technical screenshots are maintained in the following directory:

[Investigation Evidence](./evidence/)

Sensitive information, credentials, and challenge flags must be redacted before public disclosure.

## 5. Email Header Analysis

Email headers were examined to investigate the origin and delivery path of the suspicious message.

### Sending Infrastructure

- **Observed sending host:** emkei.lv
- **Observed IP address:** 109.205.120.0
- **Associated country:** Latvia
- **Associated city:** Riga
- **Reported ISP:** SIA Bite Latvija
- **Transport protocol observed:** TLS 1.3

The IP address was investigated using an online IP geolocation service.

The identified sending infrastructure was inconsistent with the apparent ParrotPost identity and warranted further investigation.

IP geolocation provides contextual intelligence but does not establish the physical location or identity of an attacker.

The presence of TLS also does not establish the legitimacy of an email.

## 6. Indicators of Compromise (IOCs)

| Indicator Type | Indicator | Context |
|---|---|---|
| IP Address | 109.205.120.0 | Observed sending infrastructure |
| Hostname | emkei[.]lv | Observed email sending host |
| Domain | evilparrot[.]thm | Credential collection infrastructure |
| Port | 8080 | HTTP service used by collection infrastructure |
| URI Path | /cred-capture.php | Credential submission endpoint |
| URI Path | /creds.txt | Simulated credential collection log |
| Domain | www[.]postparrot[.]thm | URL identified in decoded content |
| Attachment | ParrotPostACTIONREQUIRED-1688564842879.htm | Suspicious HTML attachment |
| Email File | URGENTParrotPostAccountUpdateRequired-1688564859755.eml | Original email evidence |

The indicators above were identified within the laboratory scenario. External infrastructure indicators should be independently validated before production blocking decisions.

## 7. Technical Findings

### 7.1 Initial Email Assessment

The initial visual inspection identified the following phishing indicators:

- Suspicious attachment requiring user interaction.
- Artificial urgency intended to pressure the recipient.
- Fear-based social engineering involving alleged unusual account activity.
- A request to authenticate through an attached web page.
- Impersonation of a webmail service.

The suspected attack objective was credential harvesting.

The message attempted to reduce the recipient's decision-making time by creating a sense of urgency and fear of account compromise.

### 7.2 MIME Encoding Identification

The original EML file was inspected using Linux command-line utilities.

```bash
less URGENTParrotPostAccountUpdateRequired-1688564859755.eml
```

The Content-Transfer-Encoding header was examined:

```bash
grep -i "Content-Transfer-Encoding" URGENTParrotPostAccountUpdateRequired-1688564859755.eml
```

The output identified Base64 encoding.

Base64 is a legitimate encoding mechanism commonly used in email attachments. Its presence alone does not establish malicious intent.

However, further analysis revealed additional encoding within the attachment itself.

### 7.3 Attachment Extraction and Deobfuscation

The Python email module was used to inspect and decode MIME content.

The extracted HTML contained an additional Base64-encoded string embedded within JavaScript.

The following techniques were identified:

- MIME Base64 encoding.
- Embedded Base64-encoded HTML.
- JavaScript decoding using the atob() function.
- HTML entity encoding.

The embedded content was decoded and saved locally as decoded.html.

The attachment was initially analyzed statically without executing its JavaScript.

### 7.4 HTML Entity Decoding

The decoded HTML file was examined to identify the page heading.

```bash
grep -oi '<h1>[^<]*</h1>' decoded.html
```

The output contained HTML entities rather than directly readable text.

Python was used to decode these entities:

```bash
grep -oi '<h1>[^<]*</h1>' decoded.html | python3 -c 'import html, sys; print(html.unescape(sys.stdin.read()))'
```

The decoded page heading was:

**ParrotPost Secure Webmail Login**

This finding supported the hypothesis that the attachment impersonated a webmail authentication portal.

### 7.5 URL and JavaScript Inspection

URLs were extracted from the decoded HTML content.

```bash
grep -oE 'https?://[^" <>]+' decoded.html
```

The analysis identified references to a credential collection endpoint and another web domain.

JavaScript navigation references were also examined:

```bash
grep -oE 'window\.location\.[a-zA-Z]+' decoded.html
```

The output identified:

```text
window.location.href
```

This indicated the presence of client-side navigation functionality.

The exact execution conditions require examination of the surrounding JavaScript code.

### 7.6 Controlled Dynamic Analysis

Following static analysis, the suspicious attachment was opened within the authorized laboratory environment.

The page displayed a webmail login interface containing:

- Email input field.
- Password input field.
- Login button.
- Password recovery link.

Synthetic credentials were entered to investigate the behavior of the authentication form.

Firefox Developer Tools were used to monitor the resulting network activity.

### 7.7 Network Traffic Analysis

The Network Monitor identified an outbound HTTP GET request associated with the submitted form.

The request targeted the credential collection infrastructure identified during static analysis.

The server returned HTTP status code 200.

The response explicitly indicated that the submitted credentials had been captured and appended to a server-side log.

This confirmed the credential harvesting functionality within the laboratory environment.

**Evidence:**

[Credential Capture Response](./evidence/16_Credential_Capture_Response.png)

### 7.8 Credential Collection Log Analysis

The investigation identified a server-side credential collection log.

Inspection of the simulated log revealed multiple records containing email addresses, passwords, and timestamps.

A specific simulated account was identified during the investigation.

This demonstrated the potential for collecting credentials from multiple victims.

The records represent laboratory data and do not establish compromise of real individuals or organizations.

**Evidence:**

- [Captured Credentials Log](./evidence/18_Captured_Credentials_Log.png)
- [Targeted Account Identification](./evidence/19_Targeted_Account_Identification.png)

### 7.9 Attack Mechanism

The observed phishing mechanism can be summarized as follows:

1. Delivery of a deceptive account security notification.
2. Recipient interaction with the HTML attachment.
3. Decoding of concealed HTML content.
4. Presentation of a fraudulent authentication interface.
5. Submission of user credentials.
6. Transmission to the credential collection endpoint.
7. Storage of captured information in a server-side log.

## 8. Risk Assessment

### Potential Severity: High

The confirmed credential harvesting mechanism could result in significant security and business consequences if deployed against a real organization.

### Potential Security Impact

- Unauthorized account access.
- Email account takeover.
- Exposure of confidential information.
- Credential reuse attacks.
- Unauthorized access to corporate applications.
- Potential lateral movement.
- Potential data exfiltration.

### Potential Fraud Impact

- Identity impersonation.
- Business email compromise.
- Fraudulent payment requests.
- Financial losses.
- Unauthorized transactions.
- Reputational damage.

The actual impact would depend on the privileges associated with the compromised account, credential reuse, MFA enforcement, and available security controls.

No real-world compromise or financial loss was established during this investigation.

## 9. Investigation Verdict

- **Classification:** Malicious phishing email
- **Attack Objective:** Credential harvesting
- **Confidence:** High
- **Potential Severity:** High
- **Investigation Status:** Completed

The verdict is supported by static attachment analysis, identified collection infrastructure, observed HTTP traffic, and the server response confirming credential capture.

### MITRE ATT&CK Mapping

| Technique ID | Technique | Relevance |
|---|---|---|
| T1566.001 | Spearphishing Attachment | Delivery through a suspicious attachment |
| T1204.002 | Malicious File | User interaction with the HTML attachment |
| T1027 | Obfuscated Files or Information | Multiple layers of content encoding |
| T1056.003 | Web Portal Capture | Collection of credentials through a fraudulent login interface |

These mappings describe behavior observed or represented in the laboratory scenario.

## 10. Response and Recommendations

### Immediate Containment

- Quarantine the suspicious email.
- Search for similar messages across organizational mailboxes.
- Identify recipients who interacted with the attachment.
- Block confirmed malicious domains and URLs after validation.
- Preserve relevant email and network evidence.

### Account Protection

If credential submission is confirmed:

- Reset affected account passwords.
- Revoke active sessions and authentication tokens.
- Review MFA configuration.
- Investigate suspicious authentication events.
- Review mailbox forwarding rules.
- Investigate unauthorized account activity.

### Threat Hunting

Review available security telemetry for:

- Connections to identified collection infrastructure.
- Requests to suspicious credential submission endpoints.
- Unusual authentication attempts.
- Unexpected account configuration changes.
- Suspicious mailbox activity.
- Potential unauthorized access to corporate resources.

### Preventive Security Controls

- Implement and enforce SPF, DKIM, and DMARC.
- Deploy email attachment inspection and sandboxing.
- Restrict suspicious HTML attachments.
- Enforce phishing-resistant MFA where possible.
- Monitor suspicious outbound HTTP requests.
- Implement secure web filtering.
- Conduct regular phishing awareness training.
- Establish clear incident reporting procedures.

### Fraud Prevention

- Independently verify unusual payment requests.
- Monitor compromised accounts for impersonation attempts.
- Require additional approval for sensitive financial transactions.
- Coordinate investigations between SOC and fraud prevention teams.

## 11. Conclusion

The ParrotPost investigation demonstrated how social engineering, HTML attachments, and content obfuscation can be combined to facilitate credential harvesting.

The investigation progressed from initial email triage to static attachment analysis and controlled dynamic verification.

The combination of decoded content, network traffic, and server-side evidence supported a high-confidence phishing verdict.

This exercise developed practical skills relevant to Security Operations, Digital Fraud Investigation, Threat Intelligence, and Incident Response.

### Skills Demonstrated

- Phishing email triage.
- Email header analysis.
- IP infrastructure investigation.
- MIME attachment analysis.
- Base64 decoding.
- HTML entity decoding.
- Static HTML and JavaScript inspection.
- Browser-based network traffic analysis.
- IOC identification.
- Evidence documentation.
- Security and fraud risk assessment.
- Incident response planning.

**Laboratory Completion:**

[TryHackMe Room Completion](./evidence/20_Lab_Completion.png)

## 12. References

- [TryHackMe — ParrotPost](https://tryhackme.com/room/parrotpost)
- [MITRE ATT&CK — Phishing](https://attack.mitre.org/techniques/T1566/)
- [MITRE ATT&CK — User Execution](https://attack.mitre.org/techniques/T1204/)
- [MITRE ATT&CK — Obfuscated Files or Information](https://attack.mitre.org/techniques/T1027/)
- [MITRE ATT&CK — Input Capture](https://attack.mitre.org/techniques/T1056/)
- [RFC 5322 — Internet Message Format](https://www.rfc-editor.org/rfc/rfc5322)
- [RFC 2045 — MIME](https://www.rfc-editor.org/rfc/rfc2045)
- [IP Location Lookup](https://iplocation.io/)

---

**Disclaimer:** This report documents an authorized educational cybersecurity investigation conducted within a controlled TryHackMe environment. It does not represent a real-world security incident.
