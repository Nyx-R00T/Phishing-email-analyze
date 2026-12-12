# Task 2: Phishing Email Analysis

Static analysis of a public phishing email sample, identifying the indicators that mark it as malicious. Part of a cybersecurity internship portfolio.

## Objective

Identify phishing characteristics in a suspicious email sample and document them in a structured report.

## Sample

| **Item**   | Detail |

| Source     | [rf-peixoto/phishing_pot](https://github.com/rf-peixoto/phishing_pot) (public phishing sample repository) |
| File       | `email/sample-10003.eml` |
| Type       | Callback phishing (fake subscription renewal) |

The raw `.eml` file is not redistributed in this repository. Download it from the original source to reproduce the analysis.

## Environment and Tools

- Kali Linux (isolated virtual machine), static analysis only
- `grep`, `sed`, `less` for searching and reading the email as plain text
- Python `email` library for decoding the message body
- MXToolbox Email Header Analyzer (free, online) for SPF, DKIM, and DMARC results

## Methodology

1. Obtained a public phishing sample and viewed it as plain text only
2. Examined the sender address for spoofing (display name, domain, Reply-To, Return-Path)
3. Analyzed the headers for authentication results and the Received chain
4. Searched for links and attachments without opening anything
5. Assessed urgent language, grammar, formatting, and social-engineering tactics
6. Defanged every domain and URL, and masked personal details before publishing

## Key Findings

- **Callback phishing:** The email has no links or attachments. It pushes the reader to phone a "support" number, which helps it avoid link and attachment scanning.
- **Brand impersonation:** The email uses names resembling well-known security brands, and the brand name differs between the body and the signature.
- **Unrelated sender domain:** The sender domain (`mailzens[.]com`) has no clear connection to the company named in the email. From, Reply-To, and Return-Path all use the same domain, so no address mismatch was found.
- **Social engineering:** Fear (an unexpected $572.66 charge), urgency (a 48-hour cancellation window), authority (a "Billing Administrator" signature), and false legitimacy (an order summary with a client ID and activation key).
- **Quality issues:** Generic greeting ("Dear valued customer"), repeated wording in the subject line, and a date inconsistency between the renewal date and the cancellation deadline.
- **Header authentication:** [FILL: e.g. "SPF failed, DKIM none, DMARC none" as shown by MXToolbox]

**Verdict:** Phishing, high confidence.

## Deliverables

- [Full analysis report](docs/phishing_analysis_report.md): sender analysis, header analysis, links and attachments, language, IOCs, recommendations, and interview-question answers

## Skills Demonstrated

Phishing identification, email spoofing analysis, email header analysis (SPF, DKIM, DMARC), social engineering recognition, IOC extraction and defanging, safe handling of malicious samples, and sanitizing material before publication.

## Safety and Privacy

- No links were opened, no attachments were executed, and no phone number was called.
- Domains and URLs are defanged (`hxxp://`, `[.]`).
- The phone number, personal names, and street address from the sample are masked or omitted.

## Disclaimer

This is an educational analysis of a public sample. It is not an accusation against any named person or organization. Names resembling real brands appear only as evidence of impersonation.
