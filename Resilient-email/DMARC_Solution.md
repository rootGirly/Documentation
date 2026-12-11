# Is Your Company Sending Emails You Never Wrote?
 
*Why SPF, DKIM and DMARC are no longer optional for SMEs, and why a DMARC analyser is the gold piece.*
 
![DMARC Analyser](img/dmarc_analyser.jpg)
 
## A five-second attack that needs no hacking
 
When I start working with a new client, one of the first things I check takes about five seconds: can anyone on the internet send an email that looks like it comes from their domain?
 
For most small and medium-sized businesses, the answer is **yes**.
 
No password is stolen. No server is breached. Email was designed in an era of trust, and the "From" address is just a line of text the sender can fill in freely. An attacker can send an invoice "from" your accountant, a change-of-bank-details notice "from" your finance team, or a payment request "from" your CEO, and if your domain isn't protected, the receiving server has no reliable way to tell it apart from the real thing.
 
This is the engine behind CEO fraud, invoice fraud and a large share of phishing. And the uncomfortable truth is that the victims are often not only you, but your customers, suppliers and partners who trust your name.
 
## Three DNS records that change everything
 
The fix is three standard records in your domain's DNS:
 
- **SPF** (Sender Policy Framework) lists which servers are allowed to send email for your domain.
- **DKIM** (DomainKeys Identified Mail) adds a cryptographic signature to every message, proving it really came from you and wasn't altered on the way.
- **DMARC** (Domain-based Message Authentication, Reporting and Conformance) tells the world what to do with mail that fails those checks (deliver it, send it to spam, or reject it) and asks receivers to send you reports.
 
SPF and DKIM are the identity checks. DMARC is the policy and the feedback loop. Without DMARC, the first two are only advice that receivers may or may not follow.
 
## Why this matters for your business now
 
**Fraud prevention.** With DMARC at `p=reject`, a forged email using your exact domain is refused by Gmail, Outlook, Yahoo and most professional mail systems before it reaches anyone.
 
**Deliverability.** Since 2024, Google and Yahoo require SPF, DKIM and DMARC from organisations that send email at volume. Domains without them increasingly land in spam, including your invoices and quotes.
 
**Compliance and frameworks.** Email authentication is a baseline control in security frameworks such as the Belgian CyberFundamentals (CyFun®), and it supports the risk-management duties that NIS2 places on many organisations and their supply chains. Auditors, insurers and larger clients increasingly ask for it.
 
**Reputation.** When your domain is used in a scam, it is your name in the headline, not the attacker's.
 
## A DMARC analyser: the solution for your company
 
Every day, the large mailbox providers send you DMARC aggregate reports: which servers sent mail claiming to be you, how many messages, and whether they passed SPF and DKIM. They are XML files. Nobody reads them by hand.
 
A **DMARC analyser** collects those reports and turns them into a dashboard. It answers three questions:
 
1. **Who is really sending email as us?** Most companies discover senders they didn't know about.
2. **Which legitimate senders are failing?** These must be fixed before enforcement, or real business mail will be blocked.
3. **Who is trying to impersonate us?** Unknown servers in unexpected countries are spoofing attempts: visible, measured, and, once the policy is enforced, blocked.
 
Here is a real example, anonymised, from a domain I monitor. In a single daily report from Google, a server unrelated to the client sent mail as `wfobgt.clientdomain.com`, a random, invented subdomain. It failed both SPF and DKIM for the client's domain. One message was quarantined. The other was delivered, because the policy at the time used `pct=50` and Google "sampled it out". Without the analyser, nobody would have known. With it, the fix took two minutes.
 
The analyser also gives you something an audit loves: **evidence**. Dated reports showing your policy, your legitimate senders passing, and spoofing attempts being rejected.
 
## How I roll it out for clients
 
The goal is `p=reject` without ever blocking a legitimate email. For a typical SME, it takes six to ten weeks.
 
1. **Inventory (week 0).** List every system that sends email using the company's domain: mail platform, accounting and invoicing, payroll, CRM, newsletter, website forms, scanners, external agencies.
2. **SPF and DKIM (week 1).** One clean SPF record within the 10-lookup limit. DKIM enabled with 2048-bit keys at the mail provider and in every third-party tool.
3. **DMARC in monitoring mode with an analyser (weeks 1–5).**
 
   ```
   v=DMARC1; p=none; rua=mailto:dmarc@company.com; fo=1
   ```
 
   The analyser shows what's really happening. Every legitimate sender that fails gets fixed. We wait for at least one full monthly cycle, so monthly invoices and payslips appear in the data.
4. **Quarantine (weeks 5–7).** Failing mail goes to spam while staff report anything legitimate that's missing.
5. **Reject (weeks 7–10).**
 
   ```
   v=DMARC1; p=reject; sp=reject; rua=mailto:dmarc@company.com
   ```
 
   SPF moves from `~all` to `-all`. Unused domains are locked down with `v=spf1 -all` and `p=reject`.
6. **Verify.** We send a real message through a live test tool such as [learndmarc.com](https://www.learndmarc.com/) and confirm SPF, DKIM and DMARC all pass, then run a spoof simulation and confirm it is rejected.
7. **Maintain.** Monthly review of the analyser dashboard, a simple rule that any new tool sending email goes through IT first, and periodic DKIM key rotation.
 
## Five questions to ask about your own domain
 
1. Do we have one SPF record?
2. Is DKIM enabled and passing for every service that sends as us?
3. Is our DMARC policy `quarantine` or `reject`, not `none`?
4. Does our DMARC record send reports somewhere, and does someone actually look at them?
5. Are our subdomains and unused domains covered too?
 
If the answer to any of these is "no" or "I don't know", your domain can probably be spoofed today.
 
---
 
Email authentication is one of the rare security measures that is inexpensive, measurable and protects not only your organisation but everyone who receives mail in your name. Setting the records is the easy part. Having a DMARC analyser is what turns it into real, verified protection and gives you the visibility to keep it that way.
 
*I help SMEs assess and implement email security, CyberFundamentals controls and practical security programmes. If you'd like a quick check of your domain's email authentication, feel free to get in touch.*
 