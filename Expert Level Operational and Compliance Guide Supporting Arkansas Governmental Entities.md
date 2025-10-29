
This report establishes the mandatory legislative, operational, and forensic standards required for a Managed Service Provider (MSP) engaging with Arkansas governmental entities. The objective is to unify the MSP’s proprietary technical procedures, specifically the **Automated Incident Response (AIR) and System Tune-Up Protocol** 1, with stringent Arkansas state laws (Acts 846, 504, 260) and federal guidelines (NIST, CISA). Strict adherence to these integrated policies is necessary to ensure client compliance, mitigate MSP liability, and maintain the integrity of forensic evidence required for regulatory audits.

## Section 1: The Arkansas Regulatory Imperative and MSP Risk Management

Any partnership between an MSP and an Arkansas public entity operates under a highly codified legislative framework designed to enforce statewide cybersecurity resilience. This framework dictates policy development, risk management requirements, and mandatory post-incident reporting protocols.

### 1.1. Governing Frameworks: Act 846, Act 504, and the Role of the State Cybersecurity Office (SCSO)

The Arkansas General Assembly enacted two key pieces of legislation in 2023 that fundamentally define the compliance responsibilities of public entities and their service providers.2

#### Act 504 of 2023: Mandatory Policy Development

Act 504 mandates that all Arkansas public entities must develop two critical, documented policies 2: one governing the authorized use of technology resources, and a second dedicated to addressing comprehensive cybersecurity concerns. Furthermore, state entities are required to submit their finalized cybersecurity policy to the State Cyber Security Office (SCSO) for formal approval by October 1 of every even-numbered year.2 This submission requirement ensures centralized oversight and standardization across state operations.

The SCSO itself plays a strategic and operational role, functioning as a 24/7/365 front line of defense against cyber threats. The SCSO is vested with statutory authority to monitor, restrict, and protect state information assets. This office is responsible for providing structured governance for cybersecurity awareness training, incident response training, and statewide cyber risk assessments.4 The necessity for the state entity’s cybersecurity policy to align with the SCSO's standards means the MSP’s service delivery model must be transparent and documented to support the client’s compliance submission.

#### Act 846 of 2023: The Cyber Response Program and Compliance Criteria

Act 846 established the Arkansas Cyber Response Board (the Board) and the Arkansas Self-Funded Cyber Response Program.2 This program is designed to provide protection against covered, tangible losses or damages—up to an amount not to exceed $100,000—resulting from a cyberattack targeting participating governmental entities.3 Participation is mandatory for public school districts and public charter schools, while counties, municipalities, and higher education entities may choose to join.2 The Board began receiving claims on July 1, 2024.2

### 1.2. MSP Obligations Under the Act 846 Minimum Cybersecurity Criteria

The most significant implication of Act 846 is the establishment of minimum cybersecurity criteria by the Board.2 Participating governmental entities are granted a period of **12 months** to achieve and maintain compliance with these standards.5

The failure to meet these minimum standards within the stipulated timeframe carries a significant financial penalty: the governmental entity **may result in a reduction in program coverage** for the noncompliant entities.2 This provision creates a direct financial and liability exposure for the MSP. The service offering must be demonstrably aligned with the Cyber Response Board’s criteria, as this alignment is a mandatory prerequisite for the client to retain full financial protection under the state program.

If a client suffers a covered loss, and the investigation reveals that the MSP’s provided security services (or lack thereof, such as failure to deploy mandatory Multi-Factor Authentication (MFA) or poor patching of known vulnerabilities) caused the client to fall short of the Act 846 minimum criteria, the MSP could face contractual liability for the reduction in state-funded insurance coverage. Therefore, the MSP must act as a co-fiduciary of the client's cyber insurance eligibility, ensuring that proactive risk management measures are implemented and auditable, thereby mitigating potential legal exposure for both parties.

### 1.3. Alignment with Federal Mandates: CISA and NIST Standards

Arkansas state requirements are generally framed within broader federal cybersecurity guidance provided by the Cybersecurity and Infrastructure Security Agency (CISA) and the National Institute of Standards and Technology (NIST).

#### CISA Foundational Practices

CISA stresses that organizational resilience begins with foundational "cyber hygiene." These basics, applicable to both individuals and organizations, include using strong passwords, ensuring software is regularly updated, exercising caution before clicking suspicious links, and turning on Multi-Factor Authentication (MFA).6 The MSP must treat these foundational elements, particularly MFA, not merely as recommendations but as baseline requirements for all Arkansas public sector engagements.

#### NIST Framework Integration

All MSP procedures, particularly those related to incident response (IR), must align with relevant NIST standards.7 Specific NIST publications govern forensic integrity (NIST SP 800-86, detailing volatile data acquisition 9) and the management of risks introduced by third-party software and services (NIST SP 800-161, concerning supply chain risk management 10). Adherence to these standards is crucial for maintaining the necessary audit trail and credibility during a legal or regulatory review of an incident response operation.

The following table summarizes the primary compliance statutes governing MSP operations in Arkansas:

Table 1.1: Arkansas State Compliance Requirements Overview

|**Legislative Act**|**Applicable Entity Types**|**Primary Mandate**|**Compliance Consequence**|**Source**|
|---|---|---|---|---|
|Act 846 (2023)|Counties, Municipalities, School Districts (Mandatory Participation)|Adhere to Minimum Cybersecurity Criteria set by Cyber Response Board.|Failure may result in reduction of Cyber Response Program coverage.|2|
|Act 504 (2023)|All Public Entities, State Entities|Develop policies for Authorized Technology Use and Cybersecurity.|State entities must submit policies to SCSO for approval biannually.|2|
|Act 260 (2021)|All Public Entities|Mandatory Reporting of Security Incidents.|Initial report to ALA required within 5 business days of discovery.|2|

## Section 2: Proactive Security Management and Compliance Services

The MSP must transition from reactive remediation to a proactive compliance model. This requires rigorous vulnerability management, formalized risk assessments for all tools used, and continuous system diagnostics.

### 2.1. Vulnerability Management Strategy: Leveraging the CISA KEV Catalog

Effective vulnerability management in the government sector requires more than routine patching; it demands targeted prioritization based on active threat intelligence. CISA maintains the Known Exploited Vulnerabilities (KEV) Catalog, which serves as the authoritative source of vulnerabilities that have already been exploited in the wild.13

The MSP’s patching and vulnerability management framework must utilize the KEV Catalog as the primary input for prioritizing all remediation efforts on government assets. A vulnerability must possess a CVE ID, be actively exploited, and have remediation guidelines to qualify for inclusion in the KEV Catalog.13 Therefore, patching KEV-listed vulnerabilities must take absolute precedence over all other routine updates, as these represent the most immediate, proven threat vector. This proactive approach is critical to effective external attack surface management (EASM).13

The AIR Protocol supports this proactive compliance through automated system hygiene checks.1 Scripts for system integrity checks (`sfc /scannow`) and deployment image servicing (`Dism /Online /Cleanup-Image /RestoreHealth`) ensure core OS file integrity. Furthermore, scripts to force update checks (`UsoClient.exe StartInteractiveScan`) can be leveraged to expedite patching cycles for identified KEVs, helping the client maintain continuous compliance.

### 2.2. Cybersecurity Supply Chain Risk Management (C-SCRM) for MSP Tooling

Government entities, and by extension their service providers, are required to manage risks associated with the distributed and interconnected nature of information technology supply chains, aligning with NIST standards like Special Publication (SP) 800-161r1.10 C-SCRM addresses threats such as the insertion of malicious software or hardware, unauthorized production, tampering, and poor development practices.10

The MSP’s AIR Protocol relies on a mix of commercial, proprietary, and open-source software (OSS) tools, including RKill, ClamAV, BleachBit, and the Chris Titus Toolbox.1 OSS tools often lack the formal FedRAMP accreditation typically required for proprietary government software. The deployment of unvetted, open-source tools on a regulated government system introduces a direct supply chain risk, as the MSP assumes explicit responsibility for the integrity, functionality, and security posture of these tools.

Before deploying the AIR Protocol on any Arkansas public entity network, a formal, documented risk assessment (C-SCRM Vetting Report) must be conducted for each OSS tool. This assessment must thoroughly document source integrity, developer reputation, and impact assessment based on NIST guidelines. For instance, a tool like BleachBit, which performs destructive actions (data deletion), carries a high functional risk, while RKill, which aggressively terminates processes, carries a high forensic risk if run prematurely. The MSP must verify that the deployment of these tools complies with necessary security baselines, ensuring the MSP does not inadvertently introduce a supply chain vulnerability that could compromise the client's information systems.10

The following table summarizes the required C-SCRM analysis for the primary AIR Protocol tools.

Table 2.1: AIR Protocol Tool Vetting and C-SCRM Risk Assessment

|**Tool Name**|**License Type**|**Primary Function**|**C-SCRM Risk Status**|**Accreditation Requirement**|
|---|---|---|---|---|
|RKill|Freeware/OSS|Pre-scan Malware Kill/Process Suspension|High: Aggressive process termination carries forensic risk.|Mandatory C-SCRM Vetting and Legal Review.|
|ClamAV|OSS|Signature-based Antivirus Scan|Medium: Open-source AV requires documented integrity and update validation process.|Verify update source integrity against NIST SP 800-161.|
|BleachBit|OSS|System Sanitization/Junk File Cleaner|Critical: Destructive action (data deletion) can impede forensic investigation.|Must only be run _after_ full forensic imaging is completed and confirmed.|
|Malwarebytes|Proprietary|Advanced Anti-Malware Solution|Medium: Commercial vetting needed, but generally trusted in IR community.|Document license compliance and vendor security assurances.|
|PowerShell/WinGet|Microsoft Native|Automation/Deployment|Low: OS-native tool, reliance is on the OS security baseline.|Ensure scripts are signed and controlled via robust change management.|
|Process Explorer|Microsoft Sysinternals|Process and Handle Viewer|Low: Diagnostic tool.|Ensure only authorized, standard versions are utilized.|

### 2.3. Detailed System Health Monitoring and Diagnostics

The MSP must maintain continuous situational awareness of system health. The PowerShell script integrated into the AIR protocol provides a comprehensive system health report, capturing over 25 key metrics, including CPU load, RAM utilization, disk usage, logged-in users, and a computed Health Score.1

This diagnostic capability provides critical pre- and post-IR metrics, serving multiple compliance and auditing functions. It establishes a verifiable operational baseline, quantifies potential system degradation caused by malware (e.g., abnormally high process counts or RAM usage), and serves as auditable proof that system performance and stability were successfully restored post-incident, thereby documenting the efficacy of the "System Tune-Up" portion of the protocol.1

## Section 3: Technical Incident Response (IR) Protocol: The AIR Protocol for Government

The MSP’s standardized AIR protocol, designed for rapid cleanup, must be fundamentally adapted to comply with government requirements for evidence preservation and chain of custody. Any remediation action that alters the state of a compromised system before forensic data acquisition can be construed as the destruction of evidence, jeopardizing future legal or investigative actions.

### 3.1. Phase I: Preparation and Chain of Custody Establishment (The Forensic Mandate)

The order of operations is sacrosanct in government incident response.

#### 3.1.1. Isolation and Notification

The initial steps remain critical: immediately disconnect the compromised device from all networks (unplug Ethernet, disable Wi-Fi) to prevent the spread of infection.1 Simultaneously, the IR Checklist must include the immediate internal notification of the MSP’s Security, CISO, or Reporting Team upon confirmation of a security incident. This initiates the clock for statutory reporting timelines.1

#### 3.1.2. CRITICAL STEP: Forensic Acquisition (Volatile and Persistent Data)

Before running any remediation tools, volatile and persistent data must be acquired to preserve the system’s state at the moment of compromise. According to NIST guidance, acquiring volatile data should be prioritized.9 Volatile OS data, such as a memory dump, can only be collected from a live system that has not been rebooted or shut down since the event occurred.9 This captures active malware processes, communication channels, and command histories that would otherwise be lost upon system alteration.

This procedure must precede the execution of any cleaning or process-killing tool. If RKill, which aggressively terminates malicious processes 1, is run before a memory dump, vital evidence showing the attacker's activities (e.g., specific memory addresses, active C2 connections) is immediately destroyed. Such an action compromises the chain of custody required for formal legal review or official government investigation. Therefore, the standard AIR Checklist order must be modified: **Isolate Device $\rightarrow$ Acquire Volatile Data $\rightarrow$ Perform Full Disk Image $\rightarrow$ Mandatory Password Reset $\rightarrow$ Run RKill.**

Following the memory dump, a full bit-for-bit image of the persistent storage must be initiated. This preserves the original state of the machine for legal or investigative purposes before any data alteration occurs.1

#### 3.1.3. Mandatory Password and Credential Reset

After the initial forensic acquisition steps, all passwords for accounts used on or accessed from the compromised device (email, network, etc.) must be immediately changed using a separate, known-clean device.1 The technician must also thoroughly scrub the local **Windows Credential Manager** and review browser extensions to remove or update all stored credentials for network resources and applications that may have been harvested by malware.1

### 3.2. Phase II: Technical Remediation and Eradication (Forensically Protected)

Once forensic acquisition is secured, the technical remediation phase may begin.

#### 3.2.1. Tool Deployment and Execution

The rapid deployment of vetted tools (ClamAV, Malwarebytes, Process Explorer, etc.) should utilize the bulk WinGet installation script defined in the AIR Protocol.1 The eradication sequence then proceeds:

1. **Run RKill:** Suspend detected malicious processes.1
    
2. **Run Malwarebytes/ClamAV Scans:** Perform deep, full-system scans for eradication, including scans of user files and core Windows directories.1
    

#### 3.2.2. Conditional System Sanitization

The use of file deletion tools like **BleachBit** must be strictly conditional on explicit approval and only executed _after_ the successful and verified completion of full forensic imaging and confirmation that no legal or regulatory holds are pending.1 Running BleachBit pre-forensics is an unacceptable risk of evidence destruction. Once forensic needs are satisfied, BleachBit can be used for system cleanup (e.g., cleaning system.tmp and system.logs), but this action must be meticulously documented as post-incident system tuning, distinct from evidence handling.1

### 3.3. Phase III: Post-Eradication Verification and Audit Trail

#### 3.3.1. Log File Preservation (Audit Requirement)

For every scan performed by the remediation tools (ClamAV, Malwarebytes), the full scan log file must be saved and stored on a designated, secure network file share.1 This storage location must be external to the remediated local machine. This is a mandatory audit requirement, providing proof that the scan ran, detailing what artifacts were found, and documenting what was deleted or quarantined to satisfy audit and reporting needs.1

#### 3.3.2. System Integrity and Performance Verification

Following eradication, mandatory operating system integrity checks must be run, including the System File Checker (`sfc /scannow`) and the Deployment Image Servicing and Management tool (`Dism /Online /Cleanup-Image /RestoreHealth`).1 These steps ensure core operating system files are intact and uncorrupted. The comprehensive system health script (Section 2.3) should be run again to confirm restoration of normal performance metrics.1

#### 3.3.3. Tool Decommissioning

The final step is to restore the system to a compliant production state by removing temporary forensic and utility tools. The bulk uninstall script must be executed to remove all specialized utilities (e.g., ClamAV, Malwarebytes, Process Explorer) deployed via WinGet.1

## Section 4: Mandatory Legal and Regulatory Reporting

Arkansas law mandates swift and accurate reporting of cyber incidents, establishing tight deadlines that MSPs must help clients meet. The type of reporting required depends strictly on the nature of the compromise.

### 4.1. Incident vs. Breach: Defining Terms under Arkansas Law

The definition of a "Security Incident" required for reporting to the Legislative Auditor is broad, covering any unauthorized access to an information system, destruction of data, or acquisition of data.12 A "Data Breach," required for reporting to the Attorney General, is a specific type of incident that involves the compromise of personal information (PII), triggering requirements under the Arkansas Personal Information Protection Act (PIPA).15

### 4.2. Reporting to the Arkansas Legislative Auditor (ALA)

Act 260 of 2021 (codified at Ark. Code Ann. § 10-4-429) imposes a strict reporting obligation on all public entities.2

#### Mandatory Timeline and Procedure

A public entity experiencing a security incident must disclose, in writing, an initial report of the known facts to the Legislative Auditor within **five (5) business days** after learning of the security incident.2 The MSP’s rapid assessment and forensic documentation (Section 3) are crucial to meeting this narrow deadline.

#### Required Report Content

The MSP must assist the client in completing the ALA Information Security Incident Report, which is submitted via the official state portal.16 Key fields requiring technical input from the MSP include:

- **Incident Details:** Type of Incident (Access, Destruction, Acquisition, or Other), Date/Time of Incident, and Method of Detection.16
    
- **Resulting Harm:** Including the specific type of information compromised.16
    
- **Initial Action Taken:** The MSP must explicitly cite forensic acquisition (volatile data capture and full imaging) as the priority action taken to secure the system and preserve evidence.16
    
- **Corrective Action Plan:** A detailed outline of how the MSP will prevent future recurrence of the incident.16
    

The public entity holds an ongoing obligation to provide regular updates of the security incident to the Legislative Auditor until the investigation is formally closed.2

### 4.3. Reporting to the Arkansas Attorney General (AG) (Data Breach)

If the security incident constitutes a data breach involving the compromise of unencrypted personal information, the Arkansas Personal Information Protection Act requires notification to the Attorney General.15

#### MSP Support and Documentation

The MSP must gather and summarize the forensic evidence required for the AG Data Breach Reporting Form.15 This involves detailed data point collection, including:

- The Date the Breach Incident Began, the Date it was Discovered, and the Date it was Contained.15
    
- A verified count of how many Arkansas residents were affected.15
    
- An explanation of the Personal Information Involved (e.g., Social Security Numbers, financial data, health records).15
    
- Details of corrective actions taken, such as the completion of the forensic investigation, notification of law enforcement, and amendment of administrative or technical safeguards.15
    

The submission also requires notification artifacts, specifically a sample copy of the customer notification letter provided to affected individuals.15

### 4.4. Reporting to Federal Agencies (FBI IC3)

For cyber-enabled crimes, such as ransomware attacks, large-scale financial fraud, or intrusions identified during the incident response process, the MSP should advise the client to file a complaint with the FBI Internet Crime Complaint Center (IC3).17 While the IC3 does not guarantee a response to every complaint, filing a report is recommended as it helps law enforcement aggregate and track threat activity.18

### 4.5. The Crucial Role of Communication: Client Interaction Scripts

When dealing with governmental entities, the language used during initial client interaction carries regulatory weight. Using terms such as "breach," "compromise," or "major cyberattack" during triage, before the facts are fully confirmed, could prematurely trigger mandatory legal reporting requirements (ALA, AG).12

To manage this legal exposure while maintaining transparency, communication must be standardized and compliance-vetted. The MSP should utilize language that justifies access without escalating the incident prematurely. The standardized communication script uses neutral terms like a "**critical virus/security scan and system tune-up**" to schedule the remote session, ensuring the client is informed of the necessary work while preserving the MSP’s ability to conduct a preliminary, non-disclosable forensic assessment.1

Table 4.1: Arkansas State Incident Reporting Matrix and MSP Action

|**Affected Entity/Data Type**|**Reporting Body**|**Regulatory Trigger**|**Mandatory Timeline**|**Required Action (MSP Role)**|**Source**|
|---|---|---|---|---|---|
|All Public Entities (Security Incident)|Legislative Auditor (ALA)|Unauthorized Access, Data Destruction, System Compromise|Within 5 Business Days of Discovery|Assist POC with initial facts and coordinate updates (must cite forensic actions).|2|
|Business/Agency (Data Breach involving PII)|Attorney General (AG)|Compromise of unencrypted personal information (PIPA)|Timely Notification (As stipulated by PIPA)|Prepare forensic summary, affected count, PII type, and sample customer notice documentation.|15|
|Cyber-enabled Crime (Ransomware/Fraud)|FBI Internet Crime Complaint Center (IC3)|Cyber-enabled fraud, loss of funds, major cybercrime|Recommended (For investigative support)|Advise client on filing and support the investigation with technical findings.|18|

## Section 5: The MSP Compliance Roadmap and Future Strategy

The analysis of regulatory requirements and proprietary technical procedures yields a clear strategic roadmap focused on risk mitigation and verifiable compliance for Arkansas governmental entities.

### 5.1. The Critical Threat Landscape in Arkansas (Data-Driven Strategy)

The MSP’s service model must be dynamically adjusted to defend against the highest-frequency threats reported by Arkansas public entities. The Legislative Audit Report covering the period from July 1, 2023, through June 30, 2024, identified 132 incidents across 71 entities.2

The three most frequently reported incident types were:

1. **Spam or Phishing Attack:** 41 incidents
    
2. **Fraudulent Transaction:** 29 incidents
    
3. **Unauthorized Access:** 27 incidents 2
    

This data demonstrates that the majority of incidents stem not from advanced zero-day attacks, but from successful social engineering (phishing) leading directly to unauthorized access or fraudulent transactions. This suggests that the highest value service the MSP can deliver is not reactive endpoint cleaning but proactive defense through security awareness training and the widespread implementation of foundational controls.6 The MSP must prioritize the deployment and enforcement of Multi-Factor Authentication (MFA) across all client access points to directly combat unauthorized access resulting from successful phishing attempts, thereby addressing Arkansas’s dominant threat vectors and aligning with CISA’s foundational cybersecurity practices.6

### 5.2. MSP Deliverables Roadmap

For clients participating in the Act 846 Cyber Response Program, the MSP must structure its service delivery to provide auditable evidence of continuous compliance with the Cyber Response Board’s minimum criteria. This includes providing clients with a quarterly compliance report documenting:

- Evidence that all CISA KEV-listed vulnerabilities were patched within acceptable timeframes.
    
- Documentation of mandatory MFA deployment and enforcement across the client environment.
    
- Verification that required policies (Act 504) are in place and, for state entities, approved by the SCSO.
    
- Log file archival proving that scheduled scans and integrity checks (SFC/DISM) are routinely executed.
    

### 5.3. Executive Summary of Critical IR Best Practices for Arkansas Entities

To summarize the requirements for robust and compliant incident response in the Arkansas public sector, three directives are paramount:

1. **Forensic First Mandate:** Procedural integrity demands that forensic acquisition—specifically the capture of volatile memory data and full disk imaging—must precede the execution of any destructive or process-altering remediation tool, including RKill or BleachBit.1 Failure to adhere to this order constitutes the destruction of evidence and compromises the regulatory audit trail.
    
2. **C-SCRM Vetting:** A formal Cybersecurity Supply Chain Risk Management assessment must be conducted and documented for all non-proprietary MSP tools utilized on government systems, mitigating the liability associated with deploying open-source software like ClamAV or the Chris Titus Toolbox.10
    
3. **The Five-Day Clock:** The initiation of the Legislative Auditor (ALA) reporting process must occur immediately upon confirmation of a security incident, ensuring the initial report of known facts is filed within the mandatory **five (5) business days** as required by state statute.2 This timeline dictates the necessary speed and accuracy of the MSP’s initial triage and forensic summary.