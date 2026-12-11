# Phishing Email Detection & Awareness System

## Future Interns Cybersecurity Internship – Task 2

## Project Overview
This project focuses on identifying phishing emails through manual analysis of email content, sender information, email headers, suspicious links, and authentication indicators. It also provides awareness guidance to help users recognize and prevent phishing attacks.

## Objectives
- Analyze phishing and legitimate email samples.
- Examine sender details and email headers.
- Identify suspicious links, deceptive content, and authentication failures.
- Classify emails as Safe, Suspicious, or Phishing.
- Provide practical phishing prevention and awareness recommendations.

## Tools Used
- Gmail – Show Original / email header inspection
- Notepad – Email source and analysis documentation
- Web browser – Public educational sample research
- GitHub – Project documentation and submission
- Microsoft Word and PDF – Final report preparation

## Project Structure

text
FutureInterns_Task2_Phishing_Email_Analysis/
│
├── 01_Email_Samples/
├── 02_Header_Analysis/
├── 03_Evidence_Screenshots/
├── 04_Analysis_Findings/
├── 05_Final_Report/
└── README.md


## Email Samples Analyzed

### Sample 1 – Fake Fax Notification
Classification: *Phishing*
Confidence: Medium

Indicators:
- Unexpected fax notification
- Deceptive document-sharing message
- Suspicious call-to-action link
- Inconsistent branding and message context

The sample is a sanitized educational example. Its example.com address is a reserved placeholder, not evidence of a live malicious campaign.

### Sample 2 – Fake Voicemail Notification
Classification: *Phishing*
Confidence: High for the indicators observed in the sample

Indicators:
- SPF failure
- DKIM not present
- DMARC failure
- Unexpected voicemail/download request
- Unusual Unicode characters in message content
- Claimed attachment not present in the supplied MIME content

The sample contains documentation placeholders, including example.com and 192.0.2.1. It does not establish a real attacker or live campaign.

### Sample 3 – Controlled Gmail Test
Classification: *Safe in the controlled test context*

A self-authored test email was sent to the user's own account. It contained no links or attachments and clearly stated its educational purpose.

Authentication results were not visible in the inspected source and were not assumed to have passed.

This classification applies only to this controlled test.

## Methodology
1. Obtain public educational email samples and create a controlled legitimate test.
2. Inspect available email headers and message content.
3. Examine sender information, authentication indicators, links, and attachment claims.
4. Record observed phishing indicators.
5. Assign a classification and confidence level.
6. Document findings and prevention recommendations.
7. Prepare a professional report and supporting evidence.

## Phishing Prevention
- Verify sender addresses and domains.
- Inspect links before opening them.
- Avoid unexpected attachments.
- Never disclose passwords or OTPs through suspicious messages.
- Treat SPF, DKIM, and DMARC results as supporting evidence, not standalone proof.
- Report suspicious emails to the appropriate security team.
- If credentials are entered on a suspicious site, change them promptly and notify IT/security.

## Employee Do's and Don'ts

### Do
- Verify unexpected requests through a trusted channel.
- Report suspicious emails.
- Check links and sender details carefully.
- Follow organizational security policies.

### Don't
- Open unexpected attachments.
- Enter credentials on unfamiliar websites.
- Trust emails solely because they appear branded.
- Ignore authentication failures or unusual message behavior.

## Evidence and Deliverables
- Original/sanitized email samples
- Email header analysis
- Phishing indicator findings
- Risk classification records
- Evidence screenshots
- Sample comparison
- Phishing awareness and prevention guide
- Final report in PDF and DOCX formats

## Limitations
- The public samples are educational and sanitized.
- No live malicious links were opened.
- Placeholder domains and IP addresses were not treated as real threat infrastructure.
- The controlled Gmail test does not represent all legitimate emails.
- Findings are based on the supplied sample evidence.

## References
- Future Interns Cybersecurity Task 2: https://futureinterns.com/cyber-security-task-2-2026/
- Public educational phishing email examples: https://github.com/autinerd/phishing-mail-examples

## Disclaimer
This project is intended for cybersecurity education, phishing awareness, and defensive analysis only.