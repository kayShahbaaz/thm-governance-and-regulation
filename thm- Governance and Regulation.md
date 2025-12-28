# THM - Governance & Regulation

Cyber security is not just about tools and techniques. A big part of it is understanding how organisations govern their security, what laws they have to follow, and how they make sure everything stays compliant. This room covers all of that.

---

## What You Will Learn

- Why governance and regulation actually matter in cyber security
- What international laws, regulations, and standards exist and what they cover
- How the GRC (Governance, Risk Management and Compliance) framework works
- How to improve your own security posture using standards like ISO 27001, NIST 800-53, and others

**Recommended prerequisite rooms** (not mandatory but helpful):
- Principles of Security
- Web Application Security

---

## T2 - Why Is It Important?

Before getting into the details, you need to understand three terms that keep coming up everywhere in this space.

**Governance** is the internal framework an organisation sets up for itself. Think of it as how the organisation runs things — its policies, roles, responsibilities, and decision-making processes. Leadership owns this.

**Regulation** is external. These are the rules, laws, and guidelines that governments or industry bodies impose on organisations. You do not get to choose whether to follow them.

**Compliance** is simply proving that you are following both — the internal governance policies and the external regulations.

A simple way to remember it:
- Governance = how we run the organisation
- Regulation = what external rules we must follow
- Compliance = how we show we are following all of it

### Information Security Governance

Information security governance is the structure an organisation puts in place to make sure its information assets stay private, reliable, and accessible. It sits under top-level management and covers these areas:

>The five core components of information security governance
![alt text](images/image.png)
The five components: Strategy, Policies and Procedures, Risk Management, Performance Measurement, and Compliance. Each feeds into the overall governance program.

- **Strategy** - Building a security strategy that actually aligns with what the business is trying to do, not just a generic plan slapped on top.
- **Policies and procedures** - Writing the actual rules for how information is used and protected inside the organisation.
- **Risk management** - Identifying what threats exist to your information assets and figuring out how to reduce those risks.
- **Performance measurement** - Setting up KPIs and metrics so you can actually tell whether your security program is working.
- **Compliance** - Making sure you are meeting all the relevant regulations and industry standards.

### Information Security Regulation

Governance is how you manage yourself. Regulation is the rules others impose on you.

Regulations are legal and regulatory frameworks that dictate how information assets must be used and protected. They are mandatory — enforced by governments or regulatory bodies. If you do not comply, there are consequences.

Some common examples you will run into:

| Law / Regulation | Domain | What It Covers |
|---|---|---|
| GDPR | Data Privacy and Protection | How organisations handle personal data of EU citizens and residents |
| HIPAA | Healthcare | Protecting sensitive health information of US citizens |
| PCI-DSS | Financial | Secure handling, storage, and transmission of cardholder data |
| GLBA | Financial | Financial companies must protect customers' nonpublic personal information |

### Key Benefits of Governance and Regulation

>Key benefits of implementing security governance and regulation
![alt text](images/image-1.png)
The main advantages organisations get from implementing proper governance and staying compliant. Here is what those benefits actually are:

- **Stronger security posture** - Reduces the risk of breaches and protects sensitive data from unauthorised access.
- **Increased stakeholder confidence** - When you can show customers and partners that you take security seriously, trust goes up.
- **Regulatory compliance** - Avoiding the legal fines and reputational damage that come from non-compliance with things like GDPR or HIPAA.
- **Better alignment with business objectives** - Security stops being a blocker and starts supporting what the business actually wants to achieve.
- **Informed decision-making** - Decision-makers get the information they need to allocate security resources where they matter most.
- **Competitive advantage** - Organisations that can demonstrate good security practices stand out, especially when competing for enterprise clients.

---

## T3 - Information Security Frameworks

An information security framework is basically a set of documents that defines how an organisation approaches security — how it is implemented, managed, and enforced. The main document types are:

- **Policy** - A formal statement of what must be done. Example: "All data must be protected."
- **Standard** - Defines exactly how to meet the policy. Example: "Use AES-256 encryption."
- **Procedure** - Step-by-step instructions for performing a specific task. Example: "How to encrypt a file."
- **Guideline** - Recommendations and best practices, but not mandatory. Example: "Prefer secure cloud storage."
- **Baseline** - The minimum acceptable level of security that must be met or exceeded. Example: "All servers must have antivirus enabled."

Think of it like this:
- Policy = What
- Standard = How (strict)
- Procedure = Step-by-step
- Guideline = Suggestions
- Baseline = Minimum level

### How to Develop Governance Documents

>Steps to develop governance documents
![alt text](images/image-2.png)
Full lifecycle of developing a governance document, from identifying scope to reviewing and updating it. The steps are:

1. **Identify the scope and purpose** - What is this document for and what will it cover? A password policy exists to make sure users have strong, secure passwords. Start there.
2. **Research and review** - Look at relevant laws, industry standards, and best practices. Also check what documents already exist so you are not duplicating or contradicting them.
3. **Draft the document** - Write it clearly and specifically. It needs to be actionable and aligned with the organisation's goals.
4. **Review and approval** - Get it in front of subject matter experts, legal and compliance teams, and senior management. Incorporate their feedback and get final sign-off.
5. **Implementation and communication** - Roll it out to all relevant employees. Build training programs so people actually understand and follow it.
6. **Review and update** - Revisit it regularly. The threat landscape changes, regulations change, and your document needs to keep up.

### Real-World Examples

**Preparing a Password Policy**

- Define what a valid password looks like — minimum length, complexity requirements, expiration rules.
- Set usage guidelines — no shared passwords, no defaults, unique passwords per account.
- Define storage and transmission rules — passwords must be encrypted at rest, secure connections required for transmission.
- Set change and reset guidelines — how often passwords must be changed and how the reset process works.
- Communicate it to employees and build training around it.
- Monitor compliance and update the policy as needed.

**Making an Incident Response Procedure**

- Define what counts as an incident — unauthorised access, malware, data breach, etc.
- Assign roles — who is on the incident response team, what does IT do, when does legal get involved, when does senior management get notified.
- Write detailed steps for each incident type:
  - Initial response: contain the incident, preserve evidence
  - Analysis: identify root cause, assess impact
  - Recovery: mitigate, report, restore normal operations
- Document everything and report to management.
- Communicate the procedures to all relevant staff.
- Review and update them regularly.

One thing worth noting — organisations do not always build frameworks from scratch. Most of the time they adopt an existing standard relevant to their industry. Healthcare follows HIPAA. Finance follows PCI-DSS and GLBA. What framework you use depends on your geography, scope, objectives, and available resources.

---

## T4 - Governance, Risk and Compliance (GRC)

The GRC framework is a holistic approach that ties governance, risk management, and compliance together into one integrated program. The goal is to make sure the organisation is well-governed, managing its risks effectively, and staying compliant — all at the same time, rather than treating each as a separate effort.

>The three components of the GRC framework
![alt text](images/image-3.png)
How the three components of GRC relate to each other.

### The Three Components

**Governance Component**
This is about setting direction. It involves defining the information security strategy, creating the policies and standards, and putting in place the monitoring methods to measure whether the program is working.

**Risk Management Component**
This is about identifying, assessing, and prioritising risks and then implementing controls to manage them. It is not a one-time thing — you need to continuously monitor, report on, and refine the risk management program.

**Compliance Component**
This is about meeting your legal, regulatory, and industry obligations. It includes developing compliance programs, running audits and assessments, and reporting compliance status to stakeholders.

### How to Build a GRC Program

**Step 1 - Define scope and objectives**
Decide what the GRC program covers and what it is trying to achieve. For example: reduce cyber risks to the customer data management system by 50% over the next 12 months.

**Step 2 - Conduct a risk assessment**
Identify and assess the actual cyber risks. You might find the system is vulnerable to external attacks because of weak access controls or outdated software. Prioritise those risks and develop a strategy to address them.

**Step 3 - Develop policies and procedures**
Write the rules. For example, a strong password policy. Logging and monitoring procedures for detecting suspicious activity.

**Step 4 - Establish governance processes**
Set up the structures that keep the GRC program running. For example, a security steering committee that meets regularly to review risks and make decisions about security investments. Everyone needs to know their role.

**Step 5 - Implement controls**
Deploy both technical and non-technical controls based on what the risk assessment identified. Firewalls, IPS, IDS, SIEM systems — and also employee security awareness training to reduce the human error risk.

**Step 6 - Monitor and measure performance**
Track metrics. Monitor compliance with security policies. Use the data to identify where the program is working and where it needs adjustment.

**Step 7 - Continuously improve**
Review and refine the program on an ongoing basis. If there is a security incident, do a post-incident analysis, find the root cause, and fix what allowed it to happen.

### GRC in the Financial Sector - A Real Example

**Governance activities** - Nominate executives at the governance level. Create financial-related policies: bank secrecy act, anti-money laundering policy, financial audit policies, crisis management, financial reporting.

**Risk management activities** - Identify and assess risks like financial fraud, fraudulent transactions through cyber attacks, credential theft through phishing, fake ATM card skimming. Define countermeasures for each.

**Compliance activities** - Meet PCI-DSS and GLBA requirements. Implement SSL/TLS to prevent MITM attacks. Enforce automatic patch management. Run user awareness campaigns against phishing.

---

## T5 - Privacy and Data Protection

Every sector — financial, healthcare, government, and more — deals with citizens' Personally Identifiable Information (PII). Privacy and data protection regulations exist to make sure that information is handled responsibly and ethically. They also build trust and keep organisations legally compliant.

### General Data Protection Regulation (GDPR)

GDPR is a data protection law the EU introduced in May 2018. It is one of the strictest privacy regulations in the world.

Personal data under GDPR means "any data associated with an individual that can be used to identify them either directly or indirectly."

The key principles are:
- You must get prior approval before collecting any personal data.
- Only collect the minimum data necessary.
- Implement adequate measures to protect stored personal data.

>Overview of GDPR key principles and tier structure
![alt text](images/image-4.png)
This image gives a visual overview of GDPR's structure and the two penalty tiers.

Non-compliance comes with real financial consequences split into two tiers:

- **Tier 1** (more severe violations — like collecting data without consent, sharing with third parties without permission): maximum fine of 4% of annual global revenue or 20 million euros, whichever is higher.
- **Tier 2** (less severe violations — like failing to properly notify of a breach): maximum fine of 2% of annual global revenue or 10 million euros, whichever is higher.

### Payment Card Industry Data Security Standard (PCI-DSS)

PCI-DSS is all about keeping card transactions secure and preventing data theft and fraud. It was established by the major card brands — Visa, MasterCard, and American Express — and is used by any business that handles card-based transactions, especially online.

The standard requires strict access control to cardholder data, monitoring for unauthorised access, and measures like web application firewalls and encryption.

---

## T6 - NIST Special Publications

### NIST 800-53

NIST 800-53, titled "Security and Privacy Controls for Information Systems and Organisations," is a publication from the National Institute of Standards and Technology in the US. It provides a comprehensive catalogue of security controls designed to protect the CIA triad — Confidentiality, Integrity, and Availability — of information systems.

It pulls from multiple sources including industry standards, guidelines, and international frameworks, making it one of the most thorough references available.

The controls cover protection against:
- Intentional attacks
- Unintentional errors
- Natural disasters
- Infrastructure failures
- Foreign intelligence activity
- Privacy concerns

NIST 800-53 Revision 5 organises all of its controls into 20 families, each addressing a specific security concern.

>The 20 control families in NIST 800-53 Revision 5
![alt text](images/image-5.png)
This image shows all 20 control families from Section 2.2 of the publication. Worth familiarising yourself with these.

### Building an Information Security Program with NIST 800-53

One of the most important controls in the framework is **Program Management**. It mandates that organisations establish, implement, and monitor organisation-wide programs for both information security and privacy — covering everything processed, stored, or transmitted through their systems.

>Subcontrols under Program Management in NIST 800-53
![alt text](images/image-6.png)
This shows the required subcontrols under Program Management that organisations need to implement.

### Compliance Best Practices for NIST 800-53

>Compliance best practices for NIST 800-53 implementation
![alt text](images/image-7.png)
This image summarises the four best practice steps for implementing NIST 800-53 effectively.

Here is what those steps actually involve:

1. Start with a thorough discovery process. Map out all data assets, information systems, and associated threats. Understand your data flows, system dependencies, and where vulnerabilities exist.
2. Map the NIST 800-53 control families to your identified assets and risks. This creates a structured way to match controls to what your organisation actually needs.
3. Create a governance structure. Assign responsibilities. Define clear procedures for implementing and maintaining controls. Monitor all measures regularly.
4. Set up effective monitoring systems to catch and respond to security issues. Run routine evaluations and audits. Keep improving control implementation over time.

### NIST 800-63B

NIST 800-63B is a separate publication focused on **digital identity practices**. Its main concern is authenticating and verifying the identities of people who access digital services, systems, and networks.

It covers:
- Different levels of identity assurance, from basic to high
- Guidance on authentication factors — passwords, biometrics, tokens
- How to securely manage and store user credentials

---

## T7 - Information Security Management and Compliance

Information Security (IS) management is the ongoing planning, execution, and administration of security measures to protect information assets from unauthorised access, use, disclosure, interruption, alteration, and destruction. It covers risk assessment, security controls, incident response planning, and security awareness training.

Compliance in this context means adhering to legal, regulatory, contractual, and industry-specific standards related to information security.

Two key standards sit at the core of IS management and compliance.

### ISO/IEC 27001

ISO 27001 is an internationally recognised standard that defines the requirements for planning, developing, running, and updating an organisation's Information Security Management System (ISMS). It was developed jointly by the International Organization for Standardization (ISO) and the International Electrotechnical Commission (IEC).

Core components of ISO 27001:

- **Scope** - Defines the boundaries of the ISMS, including which assets and processes are covered.
- **Information security policy** - A high-level document that sets out the organisation's overall approach to information security.
- **Risk assessment** - Identifying and evaluating risks to the confidentiality, integrity, and availability of information.
- **Risk treatment** - Selecting and implementing controls to bring identified risks down to an acceptable level.
- **Statement of Applicability (SoA)** - Documents which controls from the standard apply to the organisation and which do not.
- **Internal audit** - Periodic audits of the ISMS to check it is working as intended.
- **Management review** - Regular reviews of ISMS performance by leadership.

>ISO 27001 ISMS Benefits
![alt text](images/image-8.png)

Building an ISMS on ISO 27001 is not a small job. It requires a thorough evaluation of existing security procedures, identifying gaps, and a full risk assessment. You need to create policies and processes for areas like access control and incident response, all aligned to ISO 27001 requirements. Leadership buy-in and proper resource allocation are non-negotiable for it to work. And once it is up, you need to keep monitoring, measuring, and improving it continuously.

### Service Organisation Control 2 (SOC 2)

SOC 2 was developed by the American Institute of Certified Public Accountants (AICPA). It is a compliance and auditing framework that evaluates how effective a company's data security controls are, based on the CIA triad.

It is especially relevant for service providers that interact with client data or offer solutions that process, store, or transmit sensitive information. SOC 2 gives customers, stakeholders, and business partners confidence that adequate controls are in place.

A few important things to know about SOC 2:

- It evaluates controls related to confidentiality, availability, integrity, and privacy.
- Audits are conducted by independent auditors.
- SOC 2 reports are used by customers and regulators to assess a service organisation's security and privacy practices.
- A cloud computing company that stores customer data, for example, might undergo a SOC 2 audit covering physical security, network security, data encryption, backup and recovery, and employee training.

### Planning a SOC 2 Audit

Here is the general process an organisation goes through:

1. **Determine the scope** - Which systems, processes, or locations are relevant to the security and privacy of customer data?
2. **Choose a suitable auditor** - Pick someone with real SOC 2 experience and a solid reputation. Check their availability too.
3. **Plan the audit** - Work with the auditor on the timeline, scope, and criteria.
4. **Prepare** - Review your existing controls, policies, and procedures. Find the gaps and fix them before the auditors do.
5. **Conduct the audit** - The auditor reviews controls, interviews key personnel, reviews documentation, and runs tests.
6. **Receive the report** - The final report describes your controls, flags any deficiencies, and provides recommendations for improvement.

>Generic controls checked during a SOC 2 audit for a financial company
![alt text](images/image-9.png)
What controls typically come under scrutiny in a SOC 2 audit, based on the scope. Beyond what is shown here, there are also technical controls like data encryption in transit, network security, and incident management.

---

## T8 - Conclusion

This room covered a lot of ground. Here is a quick recap of what you should take away from it:

- Governance, regulation, and compliance are distinct but deeply connected. You need all three.
- Laws like GDPR and PCI-DSS are not optional — know what applies to your organisation and what the consequences of non-compliance are.
- The GRC framework gives organisations a structured, integrated way to manage governance, risk, and compliance together rather than in silos.
- Standards like ISO 27001, NIST 800-53, and NIST 800-63B exist to give you a proven blueprint — you do not have to figure everything out from scratch.
- SOC 2 is what you look for when you need to evaluate or demonstrate the security of service providers handling sensitive data.

One thing I keep coming back to — 100% security is not a realistic goal. The threat landscape keeps evolving. What matters is having a proactive, structured approach that continuously improves. The frameworks and regulations covered here are the foundation of that.

---

_@kayShahbaaz (kayn0x)_