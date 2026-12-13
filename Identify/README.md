# You Can't Protect What You Don't Know You Have

### Why SMEs need a living software inventory, and why it's now within reach

---

![](img/log4shell.jpg)

In 2021, a flaw nicknamed [**Log4Shell**](https://www.ibm.com/think/topics/log4shell) was found in Log4j, a small, free piece of code used for writing log files. Hardly anyone had heard of it. Overnight it became one of the most dangerous vulnerabilities in internet history, because Log4j was hidden inside thousands of products: web applications, VPN appliances, accounting and business software, even games.


Large companies with security teams started searching. Most small and medium-sized businesses had no one to search, and no list to search through. They waited for their IT provider, their software vendors, their hosting company. Some never found out for certain.

The fast organisations weren't the biggest. They were the ones that **already knew what was inside their software**.

---

## Why this matters more for SMEs, not less

It's tempting to think "we're too small to be a target". The numbers say otherwise. Most attacks aren't aimed at a specific company. They're automated scans of the whole internet for systems running a known vulnerable component. A webshop, a client portal or a forgotten test server is found the same way as a bank's.

SMEs are also exposed in particular ways:

- **No dedicated security team.** IT is often one person, a part-time role, or an external provider who also has other clients.
- **Heavy reliance on suppliers.** Your website, ERP, accounting package and cloud services are all software you didn't build and can't see inside.
- **Less room to absorb an incident.** A week of downtime or a ransomware payment can threaten a small business's survival.
- **Customers are asking.** Larger companies that fall under NIS2 must manage risk in their supply chain, so they increasingly ask their suppliers (often SMEs) to show how they manage their own security.

---

## The problem: your software is mostly other people's code

Modern applications aren't written from scratch. Most of the code in a typical application, including the software your business runs every day, comes from open-source components: libraries, frameworks and packages assembled like building blocks.

That's how software gets built quickly and cheaply. But each component brings its own vulnerabilities, its own licence obligations and its own update cycle. Most SMEs have, at best, a list of the **applications** they use. Almost none know which **components** are inside them.

So when the next Log4Shell happens, the answer is "we have a few servers, a website and some business apps", not which of them contain the vulnerable piece.

---

![](img/SBOM.jpg)

## The answer: a Software Bill of Materials (SBOM)

A [**Software Bill of Materials**](https://www.cisa.gov/topics/information-communications-technology-supply-chain-security/sbom), or SBOM, is an ingredients list for software.

On a food label you can check in seconds whether a product contains peanuts. An SBOM lets you check in seconds whether one of your systems contains a vulnerable or risky component: every library, every package, every version.

For an SME, a one-off document isn't enough. The value comes from an inventory that **keeps itself up to date**:

1. **SBOMs are generated automatically** for your servers and applications, every night.
2. **They're stored in one place**, so you can see what runs where.
3. **They're monitored continuously** against newly disclosed vulnerabilities, and the right person gets an email when something you already run becomes dangerous.

Set up properly, it needs no extra headcount on your side, and "Are we affected?" goes from days of phone calls to a search you can run in a minute.

---

## Why this is no longer optional

### 1. Regulation is reaching SMEs

- **NIS2** covers many more organisations than the old rules, including many medium-sized companies in sectors such as manufacturing, food, transport, digital services and waste management. In Belgium, the **CyberFundamentals (CyFun)** framework is a recognised way to show compliance.
- **CyFun** requires an inventory of software, services and systems that is documented, reviewed and **updated as changes occur**, with automated discovery wherever possible, and an SBOM for critical and in-house software.
- Even SMEs **outside** NIS2 feel its effects: their NIS2-covered customers must check their suppliers. Security questionnaires and contract clauses are becoming routine.
- The **EU Cyber Resilience Act** requires anyone who makes or sells products with digital elements (including many software publishers and device makers, small ones too) to maintain a machine-readable SBOM. Vulnerability reporting duties start in September 2026, and the core obligations follow through December 2027.

---

## "Isn't this only for big companies?" Not anymore

Until recently, software composition analysis meant expensive commercial platforms priced for large companies, with licence fees that grew with every server and every user.

That has changed. Mature open-source tools can now:

- automatically scan servers, containers and applications to generate SBOMs;
- collect them in a single web dashboard;
- check them every day against public vulnerability databases;
- send an email when a new vulnerability affects some thing you run.

No licence fees, then. But **free software isn't a free solution.**

Like a professional toolbox, these tools are only as good as the person using them. Deploying them badly creates new risks. A scanner with too many permissions, or a dashboard reachable from the internet, gives attackers exactly the map of your weaknesses they're looking for. And as the Trivy incident showed, even the security tools themselves have to be chosen, checked and kept up to date with care.

That's where the real value lies:

- designing an architecture that fits your environment (servers, cloud, containers);
- deploying it securely, with least-privilege access and nothing exposed to the internet;
- tuning it so alerts are relevant rather than noise;
- turning the results into clear priorities: what to fix first, and why;
- connecting it all to a documented process your auditor, insurer or customers will accept;
- maintaining it as your infrastructure changes and the tools evolve.

You avoid the licence costs of commercial platforms and invest instead in expertise that is specific to your business. The result is a professional, auditable inventory at a cost that fits an SME budget, kept on your own infrastructure so your security data stays under your control.

---

## An SBOM isn't the whole inventory

Software components are only one layer. A complete inventory, the kind a CyFun assessor or a demanding customer expects, also answers:

- **Which services do we depend on?** Microsoft 365, Google Workspace, accounting SaaS, webshop platform, cloud hosting.
- **Which business systems do we run?** ERP, CRM, HR, payroll.
- **Who is responsible for each one?** In an SME, often one name per system.
- **What is it used for, and how critical is it?**
- **Where does it run?** That links your software inventory to your hardware and cloud inventory.

Building this business layer means asking the right questions, in the right order, of the right people. It's also what makes the technical inventory meaningful: an alert only helps if you know who owns the system and how important it is.


---
I help SMEs implement CyFun controls and build practical security posture. If you’d like a SBOM implementation feel free to get in touch.

---
