# 1. Phishing Analysis Report
**Analyst:** Nyx-R00T   | **Date:** 12-12-2026  | **Sample:** sample_phishing_>
**Environment:** Isolated Kali Linux VM. Statci analysis only; no links opended

## 2. Sample Source

- **Repository:** rf-peixoto/phishing_pot (https://github.com/rf-peixoto/phishing_pot)
- **Original file:** email/sample-10003.eml
- **Saved locally as:** samples/sample_phishing_01.eml
- **Note:** Public phishing sample used for educational analysis only. Credit to the repository author(s). No links were opened and no attachments were executed.

## 3. Methodology

1. Obtained a public phishing sample and viewed it as plain text only.
2. Examined the sender address for spoofing (display name, domain, Reply-To, Return-Path).
3. Analyzed the headers with the MXToolbox Email Header Analyzer (SPF, DKIM, DMARC, Received chain).
4. Searched for links and attachments using grep, without opening anything.
5. Reviewed the body for urgent or threatening language, grammar issues, and social engineering tactics.
6. Defanged all URLs, domains, and IP addresses in this report.


## 4.  Sender Analysis
|  **Check**     |        **Finding**                |        **Risk** 

| Display name   | "A. F." (a person name in short)  | Personal-looking name with no recognizable organization attached |
| Actual address | [sender]@mailzens[.]com           | Domain is not clearly tied to any organization named in the email |
| Reply-To       | [sender]@mailzens[.]com           | Matches From, so no reply redirection was found |
| Return-Path    | [sender]@mailzens[.]com           | Matches From, so no envelope-sender mismatch was found |

**Observation:** The From, Reply-To, and Return-Path headers all use the same domain
(mailzens[.]com), so no address mismatch was found. The sender-side red flags are
therefore the use of a personal display name with an unfamiliar domain, and whatever
the authentication checks (Section 3) and email content (Sections 4 to 6) show.

## 5. Summary
This email impersonates a security-software subscription provider ("Northern 360" /
"Northern Life Log PC Support", names that resemble well-known security brands) and
claims the recipient's subscription will auto-renew with a charge of $572.66. It
contains no links or attachments. Instead it pushes the recipient to phone a support
number to cancel or change the plan, a technique known as callback phishing. Analysis
of the sender, language, and content shows multiple phishing indicators.
Verdict: phishing, high confidence.

## 6. Links and Attachments
**Links:** No clickable links were found in the readable text of the sample.

**Attachments:** No attachments were detected.

**Alternative contact method:** Instead of a link, the email asks the recipient to call
a support phone number ([US phone number, masked], masked). Callback phishing avoids link and
attachment scanning, because the malicious interaction happens over the phone, where the
attacker typically tries to collect payment details or gain remote access to the victim's computer. 

## 7. Language and Social Engineering
| **Quote from the email**                                                | **Tactic**                       |

| "Your subscription will renew soon"                                     | Urgency |
| "A charge of $572.66 will be applied to your registered payment method" | Fear (unexpected financial loss) |
| "submitted at least 48 hours prior to the renewal date"                 | Urgency (deadline) |
| "Action may be required"                                                | Vague pressure |
| Signed by a "Billing Administrator" of a "PC Support" team              | Authority |
| Order summary, client ID, and activation key                            | False legitimacy / trust |


## 8. Grammar and Formatting Issues
- Generic greeting: "Dear valued customer" instead of the recipient's name
- Inconsistent branding: "Northern 360" in the body vs "Northern Life Log PC Support" in the signature
- Repeated wording in the subject line ("Reminder. ... Reminder. ...")
- Awkward closing phrase: "Warm regards with genuine thanks"
- Date inconsistency: renewal is on the same date the email was sent, yet cancellation requires 48 hours' notice
- Sent from a personal display name but signed by a different person
- Unusual combination of a long hardware-style warranty with a software subscription


## 9. Indicator of Compromise
- Sender domain: mailzens[.]com
- Reply-To domain: mailzens[.]com
- Return-Path domain: mailzens[.]com
- Phone number: [US phone number, masked] (masked)
- Brand names used: "Northern 360", "Northern Life Log PC Support"
- Amount claimed: $572.66
- URL(s): none
- Attachment: none detected
- Originating IP: [FILL from your earlier Received check, defanged, or "not available"]




## 10. Conclusion & Recommendations

### Conclusion

The sample sample-10003.eml, obtained from the public Phishing Pot repository, was
analyzed statically in an isolated Kali Linux VM. No links were opened, no attachments
were executed, and the phone number in the email was not called. The analysis covered
the sender address, headers, links and attachments, language, and grammar.

The email is a phishing attempt of the callback-phishing type. It shows brand
impersonation combined with a sender domain (mailzens[.]com) unrelated to the claimed
company, and an unexpected charge and a deadline used to push the recipient to call a
phone number. It contains no links or attachments, which helps it avoid link and
attachment scanning. Taken together, these indicators support the conclusion that the
email is malicious and should be treated as phishing.

**Limitations:** This was a static analysis of a single anonymized public sample. Some
header details may have been altered during anonymization, and the phone number and
domain were not contacted or visited, so their live behavior was not verified.

### Recommendations for Users

1. Do not call the phone number in the email, and do not reply to the sender.
2. Do not install any software or allow remote access to your computer if someone asks you to, whether by phone or email.
3. Check whether you really have the subscription by logging in to the provider's official website or app, typed in manually, or by looking at your own bank statement.
4. If you did not buy the service, ignore the email, report it as phishing to your mail provider or IT/security team, then delete it.
5. If you already called or shared card or account details, contact your bank immediately to block the card and dispute any charge, change affected passwords, enable multi-factor authentication (MFA), and run a security scan on your computer.

### Recommendations for Organizations

1. Enforce SPF, DKIM, and DMARC with a quarantine or reject policy on company domains.
2. Deploy email filtering that flags unexpected billing or "subscription renewal" messages and lookalike brand names, since these emails often contain no links.
3. Warn staff and customers about callback phishing, where the phone call replaces the malicious link.
4. Enable MFA on all accounts, and restrict who can install remote-access tools on company devices.
5. Run regular phishing-awareness training and simulations that include phone-based scams.
6. Provide a one-click "Report phishing" option and a clear incident-response process.
7. Block or flag newly registered and lookalike domains where possible.
