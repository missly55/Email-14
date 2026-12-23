# Email #14: Account Verification Email

**Investigation Date:** December 8, 2026

*Email investigation completed as part of my cybersecurity learning through MyDFIR Forge.*

Reviewed the sender information, email headers, URLs, and domain reputation. Investigated the account-verification request, including the urgency of the message and the results from URL and domain analysis.


**Findings (What did you find)**

- **Return Path:** `0107019f9efe1c05-9dad463d-bd45-4e5b-be66-027e5586ffef-000000[@]eu-central-1[.]amazonses[.]com`
- **From:** `noreply[@]cngexpo[.]com`
- **Subject:** Action required: Please confirm your contact info.
- **Date:** Sun, 26 Jul 2026 15:14:41 +0000
- **Recipient:** `training[@]mydfir[.]com`

- **URL 1:** `hxxp://venaminebeauty[.]com/images/3ADo5PV[.]png`
- **URL 2:** `hxxp://venaminebeauty[.]com/images/3AyGfAF[.]png`
- **URL 3:** `hxxp://venaminebeauty[.]com/images/3ADzHQf[.]png`

- **URL 4:** `hxxps://951k7s9t[.]r[.]eu-central-1[.]awstrack[.]me/L0/https:%2F%2Faltmailer[.]net%2Fwww.whc[.]ca%2F%3Frp=%2Fuser%2Fverify%2Fe5c0fa169f278a2f9246a87e630br70d/1/0107019f9efe1c05-9dad463d-bd45-4e5b-be66-027e5586ffef-000000/9o5CRkrR-PU3y_tJdU8pidqjHe8=258`
- **URL 5:** `hxxps://951k7s9t[.]r[.]eu-central-1[.]awstrack[.]me/L0/https:%2F%2Faltmailer[.]net%2Fwww[.]whc[.]ca%2F%3Frp=%2Fuser%2Fverify%2Fe5c0fa169f278a2f9246a87e630br70d/2/0107019f9efe1c05-9dad463d-bd45-4e5b-be66-027e5586ffef-000000/3OH8CgV66pkq0Tt8Reh_Y2qlWFY=258`
- **URL 6:** `hxxps://altmailer[.]net/www[.]whc[.]ca/?rp=/user/verify`
- **URL 7:** `hxxps://951k7s9t[.]r[.]eu-central-1[.]awstrack[.]me/I0/0107019f9efe1c05-9dad463d-bd45-4e5b-be66-027e5586ffef-000000/JpZ2SgQrWRn5stNb9Dv2ecz9R4Q=258`
  
**Investigation Summmary:**

On Sun, 26 July 2026, an email was received instructing the user to verify their account information. The email states that the recipient’s domain will be put on hold if the recipient’s account details is not verified. The message sense of urgency within the language of the email content, to the recipient to take action has a link expiration date 48 hours.

**Who, What, When, Where, Why, How**
 * Who  - The email was received from `noreply[@]cngexpo[.]com`, and the recipient of this email was `training[@]mydfir[.]com`.
 * What - An email was received from `noreply[@]cngexpo[.]com`. Within the email the sender asks the recipient to verify their account and warns that their domain will be locked if verification does not take place. A link was included within the message to verify the account with a 48 hours expiration period.
 * When - Sun, 26 Jul 2026 15:14:41 UTC.
 * Where - The email was sent to the `training[@]mydfir[.]com` mailbox and received by the mail server `srv7[.]swhc[.]ca`.
 * Why - The email is suspicious because it creates urgency by asking the recipient to verify their account information within 48 hours or risk having their domain put on hold. It also contains multiple URLs that need to be examined to identify their destinations. 
 * How - The email was received through the mail server `srv7[.]swhc[.]ca`. It contains multiple URL links, including image links, a 48 hour deadline and an urgency request for the recipient to verify.

  **Recommendations:**

- Verify the identity of the sender and whether the account verification request is legitimate.
- Avoid click links directly from the email.
- Investigate the URLs using security tools to check their destinations.
- Open links in an isolated environment so that malicious content will not affect other systems or resources.
- Use threat intelligence tools to check whether the links have been identified as malicious.

**Analysis:**
**Indicator Examined:** 

**Domain:** `altmailer[.]net`

![Malicious URL](screenshot/altmailer.png)

![Phishing URL](screenshot/Virustotal.png)

![Redirects URL](screenshot/URL-5.png)

**Results**
Based on the results from VirusTotal and urlscan.io, along with the email content, which used urgency and a deadline to get the recipient to verify their account, I would classify this email as phishing.

**Verdict:** True Positive – Phishing.

**Recommendation:** Block the domain altmailer[.]net.

