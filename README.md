# NIST CSF Cybersecurity Program Assessment & 3-Year Roadmap

## Project Overview

This project is a Governance, Risk, and Compliance (GRC)-focused cybersecurity assessment for a fictional organization called **Oscorp**.

The objective of the project is to assess Oscorp’s current cybersecurity posture using the **NIST Cybersecurity Framework (NIST CSF)**, identify gaps in its cybersecurity controls, and develop a practical **3-year cybersecurity improvement roadmap**.

The project simulates a real-world cybersecurity consulting engagement where a consultant reviews the organization’s current state, evaluates control maturity, identifies key deficiencies, and provides risk-based recommendations to improve the overall cybersecurity program.

---

## Project Scenario

Oscorp is a fictional organization that wants to improve its cybersecurity posture. The organization’s leadership requested a comprehensive cybersecurity program assessment to:

1. Identify current deficiencies in cybersecurity controls.
2. Understand the risks associated with these deficiencies.
3. Receive practical recommendations for improvement.
4. Create a 3-year roadmap to uplift the organization’s cybersecurity maturity.

The assessment is based on the organization’s current-state cybersecurity environment and is mapped against the NIST Cybersecurity Framework.

---

## Framework Used

This project uses the **NIST Cybersecurity Framework**, which helps organizations manage and reduce cybersecurity risk.

[[<img width="2216" height="2075" alt="image" src="https://github.com/user-attachments/assets/2011db4d-12a9-43ca-8f7c-0cf97d503155" />
](https://github.com/lamaalshehry/nist-csf)](https://github.com/lamaalshehry/nist-csf)

The assessment is structured around the five NIST CSF core functions:

- **Identify**
- **Protect**
- **Detect**
- **Respond**
- **Recover**

Reference:  
https://www.nist.gov/cyberframework

---

## Assessment Scope

The assessment covers the following cybersecurity domains:

- Cybersecurity governance
- Asset management
- Business continuity and disaster recovery
- Vulnerability management
- Cyber risk management
- Third-party risk management
- Identity and access management
- Network security
- Physical security
- Data security
- Security policies
- Detection and response
- Security education and awareness

---

## Current-State Summary

Oscorp has some existing cybersecurity capabilities in place, including:

- Palo Alto Next Generation Firewalls
- Firewall updates and annual firewall audits
- Network segmentation using VLANs
- Up-to-date network diagrams
- Microsoft Active Directory
- Microsoft Office 365 and Microsoft Azure
- Microsoft Defender antivirus alerts
- Secure Operating Environment for laptops
- Documented business continuity plans
- Disaster recovery testing
- Regular backups and backup testing
- Strong physical security controls

However, the organization also has several major cybersecurity gaps:

- No formal cybersecurity strategy
- No clearly defined cybersecurity roles and responsibilities
- No dedicated cybersecurity manager or CISO
- No formal cyber risk management process
- No cyber risk register
- Incomplete asset inventory
- No formal asset classification
- No third-party risk management process
- No multi-factor authentication
- No privileged access management solution
- Shared administrator account password
- No formal information security policy
- No data classification or data governance policy
- No data loss prevention capability
- No SIEM solution
- No mature detection and response capability
- Limited security awareness training

---

## Assessment Methodology

The project followed the methodology below:

### 1. Review Current State

The current cybersecurity environment was reviewed across governance, asset management, IAM, risk management, data security, detection, response, and recovery.

### 2. Map Against NIST CSF

The organization’s current controls were compared against NIST CSF control expectations.

### 3. Identify Control Gaps

Controls were assessed as either implemented, partially implemented, or missing based on the available current-state information.

### 4. Perform Gap Analysis

Each missing or weak control was documented as a cybersecurity gap.

### 5. Develop Recommendations

Recommendations were developed to address the identified gaps and improve the organization’s cybersecurity maturity.

### 6. Build a 3-Year Roadmap

Recommendations were prioritized and organized into a 3-year roadmap based on risk, business impact, and implementation dependencies.

---

## Key Findings

| Domain | Current State | Gap Identified | Risk | Priority |
|---|---|---|---|---|
| Cybersecurity Governance | Cybersecurity is assigned to IT with no formal strategy. | No defined cybersecurity governance model, strategy, or roles and responsibilities. | Lack of accountability and inconsistent security decisions. | High |
| Cybersecurity Leadership | No dedicated cybersecurity manager or CISO. | No senior security leader accountable for the cybersecurity program. | Security initiatives may lack ownership, budget, and executive support. | High |
| Information Security Policy | Only one generic IT policy exists. | No comprehensive information security policy. | Employees and teams may not have clear security requirements. | High |
| Asset Management | IT maintains a spreadsheet with laptop serial numbers, models, and warranty details. | No complete CMDB covering hardware, software, SaaS, cloud assets, owners, and criticality. | Poor asset visibility and unmanaged security exposure. | High |
| Asset Classification | Assets are not classified based on criticality or sensitivity. | No formal asset classification process. | Critical assets may not receive appropriate protection. | High |
| Vulnerability Management | Qualys is used on an ad-hoc basis. | No formal vulnerability management program. | High and severe vulnerabilities may remain unremediated. | High |
| Cyber Risk Management | Financial risk activities exist, but no cyber or technology risk process. | No formal cyber risk management process or cyber risk register. | Cyber risks may not be identified, owned, assessed, or treated. | High |
| Third-Party Risk Management | Supplier contracts are reviewed by procurement and finance only. | No supplier security assessment or third-party risk process. | Vendor-related cybersecurity risks may remain unmanaged. | High |
| Identity and Access Management | Active Directory is used, but access is granted upon request. | No formal access governance process. | Users may accumulate excessive privileges. | High |
| Multi-Factor Authentication | The organization does not use two-factor authentication. | MFA is not implemented. | Increased risk of account compromise. | Critical |
| Privileged Access Management | No PAM solution exists and administrator passwords are shared. | Weak privileged access controls and lack of accountability. | Privilege misuse and unauthorized access. | Critical |
| Data Security | All data is stored in Microsoft Azure and Office 365. No DLP exists. | No DLP, data classification, or data governance policy. | Sensitive data may be leaked or mishandled. | High |
| Security Awareness | Basic induction training includes cybersecurity instructions. | No ongoing annual awareness program or phishing simulations. | Employees may not recognize phishing or social engineering attacks. | Medium |
| Detection Capability | No SIEM exists. IT responds to Microsoft Defender alerts. | No centralized logging, monitoring, or mature detection capability. | Cybersecurity incidents may go undetected. | Critical |
| Incident Response | No formal detection or response capability exists. | No enterprise-wide incident response plan or playbooks. | Incidents may be handled inconsistently or too slowly. | Critical |
| Business Continuity | Documented BCP, DR testing, and backup testing exist. | Recovery controls are relatively mature. | Lower residual risk compared with other areas. | Medium |
| Network Security | Firewalls, VLAN segmentation, updates, audits, and diagrams exist. | Network security is relatively mature but should continue to be monitored. | Residual risk if firewall rules and segmentation are not reviewed regularly. | Medium |
| Physical Security | CCTV, vetting, monitoring, and facility controls exist. | Physical security is mature. | Low residual risk compared with other domains. | Low |

---

## Risk Register Sample

| Risk ID | Risk Scenario | Impact | Likelihood | Inherent Risk | Existing Controls | Recommended Treatment | Risk Owner | Priority |
|---|---|---|---|---|---|---|---|---|
| CR-001 | Unauthorized access due to lack of MFA. | High | High | Critical | Complex passwords and VPN access. | Implement MFA for all users, starting with privileged accounts, VPN, Microsoft 365, and Azure. | IT / Security | Critical |
| CR-002 | Privileged account misuse due to shared administrator passwords. | High | High | Critical | Active Directory. | Remove shared admin passwords, create named admin accounts, implement PAM, and monitor privileged activity. | IT / Security | Critical |
| CR-003 | Cyber risks are not identified or managed due to lack of a cyber risk process. | High | Medium | High | Financial risk management only. | Establish a formal cyber risk management process and maintain a cyber risk register. | Risk Team / Security | High |
| CR-004 | Supplier-related cybersecurity incident due to lack of third-party risk management. | High | Medium | High | Procurement and finance contract review. | Create a third-party risk management process with supplier classification and periodic security assessments. | Procurement / Security | High |
| CR-005 | Data leakage due to lack of data classification and DLP. | High | Medium | High | Microsoft Azure and Office 365. | Perform data discovery, classify data, apply labels, and implement DLP controls. | IT / Data Owners / Security | High |
| CR-006 | Delayed detection of cybersecurity incidents due to lack of SIEM. | High | High | Critical | Microsoft Defender antivirus alerts. | Implement SIEM or use an MSSP to centralize monitoring and incident detection. | Security | Critical |
| CR-007 | Inconsistent incident handling due to lack of incident response plans. | High | Medium | High | IT responds to alerts as they occur. | Develop an enterprise incident response plan and playbooks for common attack scenarios. | Security / IT | High |
| CR-008 | Unmanaged vulnerabilities due to ad-hoc vulnerability scanning. | High | High | Critical | Qualys vulnerability scanner. | Establish a formal vulnerability management program with scanning frequency, remediation SLAs, ownership, reporting, and exception handling. | IT / Security | Critical |
| CR-009 | Poor asset visibility due to incomplete asset inventory. | Medium | High | High | Laptop spreadsheet with serial numbers and warranty details. | Build a complete CMDB covering hardware, software, SaaS, cloud assets, owners, criticality, and review dates. | IT | High |
| CR-010 | Employees may fall for phishing attacks due to limited security awareness. | Medium | Medium | Medium | Basic induction training. | Implement annual awareness training and phishing simulation exercises. | HR / Security | Medium |

---

## Recommendations

### 1. Cybersecurity Governance

**Finding:**  
Oscorp does not have a formal cybersecurity strategy. Cybersecurity roles and responsibilities are not clearly defined and are currently assigned to the IT team.

**Risk:**  
Without clear cybersecurity governance, there may be limited accountability, inconsistent decision-making, lack of ownership, and insufficient executive oversight.

**Recommendations:**

- Hire a Cybersecurity Manager or Chief Information Security Officer.
- Define and document cybersecurity roles and responsibilities.
- Establish cybersecurity reporting to senior management.
- Ensure senior leadership understands cybersecurity responsibilities.
- Develop a cybersecurity strategy aligned with business objectives.
- Create a comprehensive information security policy.
- Obtain senior management approval for cybersecurity policies.
- Invest in cybersecurity professionals to build and manage the cybersecurity program.

---

### 2. Asset Management

**Finding:**  
Oscorp maintains a spreadsheet containing laptop serial numbers, models, and warranty details. However, there is no complete CMDB or formal asset classification process.

**Risk:**  
Incomplete asset visibility can lead to unmanaged systems, unpatched assets, poor risk prioritization, and weak security monitoring.

**Recommendations:**

- Build a complete CMDB covering hardware, software, SaaS applications, cloud assets, and critical systems.
- Assign asset owners.
- Identify and classify assets based on criticality and sensitivity.
- Include asset location, business owner, technical owner, and data sensitivity.
- Conduct periodic CMDB reviews to ensure accuracy and completeness.
- Integrate asset inventory with vulnerability management and risk management processes.

---

### 3. Cyber Risk Management

**Finding:**  
Oscorp has a financial risk team, but there is no formal technology or cybersecurity risk management process.

**Risk:**  
Cybersecurity risks may not be identified, assessed, owned, treated, or reported to management.

**Recommendations:**

- Establish a formal cyber risk management process.
- Define risk assessment methodology, including likelihood, impact, and risk rating criteria.
- Create and maintain a cyber risk register.
- Assign risk owners and treatment owners.
- Prioritize risks based on business impact and criticality.
- Align cyber risk reporting with the existing enterprise risk management process.
- Obtain endorsement from the audit and risk committee.
- Include cybersecurity in internal audit scope.

---

### 4. Third-Party Risk Management

**Finding:**  
Oscorp does not perform third-party risk management. Supplier contracts are reviewed by procurement and finance, but not by IT or cybersecurity.

**Risk:**  
Third-party suppliers may introduce cybersecurity risks, including data exposure, service disruption, compliance issues, and supply chain compromise.

**Recommendations:**

- Create a third-party risk management process.
- Identify all suppliers and maintain a supplier inventory.
- Classify suppliers based on criticality, data access, and service dependency.
- Conduct security assessments for critical and high-risk suppliers.
- Include cybersecurity clauses in supplier contracts.
- Require suppliers to meet minimum security requirements.
- Perform periodic supplier security reviews.
- Involve cybersecurity in procurement and contract review processes.

---

### 5. Identity and Access Management

**Finding:**  
Oscorp uses Microsoft Active Directory to manage users and groups, but access is granted upon request. There is no MFA, no PAM solution, and administrator passwords are shared among senior IT staff.

**Risk:**  
Weak access management increases the risk of unauthorized access, privilege misuse, account compromise, and lack of accountability.

**Recommendations:**

- Implement multi-factor authentication across the organization.
- Prioritize MFA for privileged accounts, VPN, Microsoft 365, Azure, and remote access.
- Eliminate shared administrator passwords.
- Create named administrator accounts for accountability.
- Implement privileged access management.
- Apply role-based access control.
- Follow the principle of least privilege.
- Enforce separation of duties.
- Conduct periodic user access reviews.
- Review administrator users regularly.
- Define joiner, mover, and leaver access processes.

---

### 6. Vulnerability Management

**Finding:**  
Oscorp purchased Qualys, but it is used on an ad-hoc basis. A large number of high and severe vulnerabilities have been reported.

**Risk:**  
Without a formal vulnerability management program, critical vulnerabilities may remain unremediated and increase the organization’s attack surface.

**Recommendations:**

- Establish a formal vulnerability management program.
- Define scanning frequency.
- Ensure all assets are included in vulnerability scans.
- Prioritize vulnerabilities based on severity, exploitability, asset criticality, and business impact.
- Define remediation SLAs for critical, high, medium, and low vulnerabilities.
- Assign remediation owners.
- Track remediation status.
- Perform rescans to validate remediation.
- Report vulnerability metrics to management.
- Define an exception process for accepted risks.

---

### 7. Security Awareness

**Finding:**  
Employees complete an induction web training module that includes basic cybersecurity instructions. However, there is no mature ongoing security awareness program.

**Risk:**  
Employees may not be prepared to recognize phishing, social engineering, credential theft, or other common cyber threats.

**Recommendations:**

- Implement mandatory annual cybersecurity awareness training.
- Include topics such as phishing, password security, data handling, social engineering, remote work, and incident reporting.
- Conduct simulated phishing exercises.
- Track training completion.
- Provide targeted training for high-risk users.
- Update training content regularly based on current threats.

---

### 8. Data Security and DLP

**Finding:**  
Oscorp does not have a DLP solution. There are no data governance policies or information classification processes. All data resides in Microsoft Azure and Microsoft Office 365.

**Risk:**  
Sensitive data may be leaked, mishandled, stored incorrectly, or accessed by unauthorized users.

**Recommendations:**

- Perform a data discovery exercise.
- Classify and label data based on sensitivity and criticality.
- Define data owners.
- Create data governance and information classification policies.
- Use Microsoft Purview Information Protection or Azure Information Protection for data labeling.
- Implement DLP controls across Microsoft 365 and Azure.
- Restrict USB storage usage.
- Allow USB usage only when justified by business need and approved temporarily.
- Monitor and report data leakage incidents.

---

### 9. Detection and Response

**Finding:**  
Oscorp does not have a SIEM or mature detection and response capability. The IT team responds to Microsoft Defender antivirus alerts as they occur.

**Risk:**  
Cybersecurity incidents may not be detected, investigated, escalated, or contained in a timely manner.

**Recommendations:**

- Implement a SIEM solution or use a Managed Security Service Provider.
- Centralize logs from critical systems, firewalls, endpoints, cloud services, and identity platforms.
- Define detection use cases for common attack scenarios.
- Create an enterprise-wide cybersecurity incident response plan.
- Develop incident response playbooks for common attacks.
- Define incident severity levels.
- Define escalation and communication procedures.
- Conduct incident response tabletop exercises.
- Track incident metrics and lessons learned.

---

### 10. Business Continuity and Recovery

**Finding:**  
Oscorp has documented business continuity plans, regular disaster recovery testing, regular backups, and periodic backup testing.

**Risk:**  
The recovery capability appears relatively mature, but it should continue to be reviewed and improved.

**Recommendations:**

- Continue periodic disaster recovery testing.
- Continue regular backup testing.
- Align incident response with business continuity and disaster recovery plans.
- Include cyberattack scenarios in business continuity exercises.
- Review recovery objectives periodically.
- Document lessons learned from testing activities.

---

## 3-Year Cybersecurity Roadmap

### Roadmap Overview

The roadmap provides a phased approach to improving Oscorp’s cybersecurity posture over three years.

- **Year 1:** Build the foundation.
- **Year 2:** Implement core security capabilities.
- **Year 3:** Mature and optimize the cybersecurity program.

---

## Year 1: Build the Foundation

### Focus Areas

- Cybersecurity governance
- Cyber risk management
- Asset management
- IAM foundations
- Incident response planning
- Security policy development

| Initiative | Description | Priority |
|---|---|---|
| Appoint cybersecurity leadership | Hire or assign a Cybersecurity Manager or CISO responsible for the cybersecurity program. | Critical |
| Define cybersecurity roles and responsibilities | Document security responsibilities across IT, business, risk, procurement, and senior management. | High |
| Develop cybersecurity strategy | Create a cybersecurity strategy aligned with business objectives. | High |
| Create information security policy | Draft and approve a comprehensive information security policy. | High |
| Build asset inventory | Create a complete CMDB covering hardware, software, SaaS, cloud assets, owners, and criticality. | High |
| Classify critical assets | Classify assets based on sensitivity and business criticality. | High |
| Establish cyber risk management process | Define risk methodology, risk criteria, ownership, and reporting. | High |
| Create cyber risk register | Document key cyber risks, owners, treatment plans, and priorities. | High |
| Implement MFA for critical access | Start with privileged accounts, VPN, Microsoft 365, and Azure. | Critical |
| Remove shared admin passwords | Replace shared administrator passwords with named admin accounts. | Critical |
| Create incident response plan | Develop an enterprise-wide cybersecurity incident response plan. | High |
| Launch annual awareness training | Implement mandatory annual cybersecurity awareness training. | Medium |

### Expected Outcomes

By the end of Year 1, Oscorp should have clear cybersecurity ownership, formal governance, a cyber risk process, improved asset visibility, stronger access controls, and a documented incident response plan.

---

## Year 2: Implement Core Security Capabilities

### Focus Areas

- Privileged access management
- Vulnerability management
- Third-party risk management
- Data security
- Detection and monitoring
- Incident response playbooks

| Initiative | Description | Priority |
|---|---|---|
| Implement PAM | Deploy privileged access management for administrator accounts. | Critical |
| Implement RBAC | Define role-based access aligned with job responsibilities. | High |
| Conduct access reviews | Review user and privileged access periodically. | High |
| Formalize vulnerability management | Define scanning frequency, remediation SLAs, ownership, reporting, and exception handling. | Critical |
| Establish third-party risk management | Identify, classify, and assess suppliers based on risk. | High |
| Include security in procurement | Add cybersecurity requirements to supplier contracts and onboarding. | High |
| Perform data discovery | Identify where sensitive and critical data is stored. | High |
| Implement data classification | Classify and label data based on sensitivity and criticality. | High |
| Implement DLP | Deploy DLP controls across Microsoft 365 and Azure. | High |
| Deploy SIEM or MSSP | Centralize monitoring and improve detection capability. | Critical |
| Develop incident response playbooks | Create playbooks for phishing, malware, ransomware, credential compromise, and data leakage. | High |
| Run phishing simulations | Test and improve employee security awareness. | Medium |

### Expected Outcomes

By the end of Year 2, Oscorp should have stronger privileged access control, a formal vulnerability management program, supplier risk oversight, improved data protection, and centralized security monitoring.

---

## Year 3: Mature and Optimize

### Focus Areas

- Continuous monitoring
- Cybersecurity metrics
- Internal audit
- Incident response testing
- Third-party monitoring
- Continuous improvement

| Initiative | Description | Priority |
|---|---|---|
| Establish cybersecurity KPIs and KRIs | Track risk, control effectiveness, incidents, vulnerabilities, access reviews, and awareness metrics. | High |
| Mature SIEM use cases | Improve detection rules and monitoring for common attack techniques. | High |
| Conduct tabletop exercises | Test incident response plans with business and technical teams. | High |
| Perform cybersecurity internal audits | Include cybersecurity controls in the internal audit program. | High |
| Review third-party security posture | Reassess critical suppliers periodically. | Medium |
| Improve vulnerability reporting | Provide management dashboards and trend analysis. | Medium |
| Automate control monitoring | Automate recurring control checks where possible. | Medium |
| Review cybersecurity strategy | Update the strategy based on business changes and threat landscape. | High |
| Improve board reporting | Provide executive-level reporting on cybersecurity risks and progress. | High |
| Conduct lessons learned reviews | Use incidents, exercises, and audits to improve the program. | Medium |

### Expected Outcomes

By the end of Year 3, Oscorp should have a more mature, measurable, and continuously improving cybersecurity program with stronger governance, monitoring, reporting, and assurance capabilities.

---

## Roadmap Summary

| Year | Theme | Main Objective |
|---|---|---|
| Year 1 | Foundation | Establish governance, risk management, IAM basics, asset visibility, and incident response planning. |
| Year 2 | Implementation | Deploy core capabilities such as PAM, SIEM, DLP, vulnerability management, and third-party risk management. |
| Year 3 | Maturity | Optimize the program through metrics, audits, tabletop exercises, continuous monitoring, and executive reporting. |

---

## Skills Demonstrated

This project demonstrates practical skills in:

- GRC assessment
- NIST CSF control mapping
- Cybersecurity gap analysis
- Cyber risk management
- Third-party risk management
- Identity and access management review
- Vulnerability management planning
- Security governance
- Information security policy development
- Data protection planning
- Detection and response planning
- Incident response planning
- Cybersecurity roadmap development
- Executive reporting

---

## Tools and Concepts Used

- NIST Cybersecurity Framework
- GRC assessment methodology
- Gap analysis
- Risk register
- Control assessment
- Cybersecurity roadmap
- IAM review
- Third-party risk management
- Vulnerability management
- Incident response planning
- Data classification
- DLP planning
- SIEM planning

---

## References

- National Institute of Standards and Technology. NIST Cybersecurity Framework.  
  https://www.nist.gov/cyberframework

- NIST Cybersecurity Framework 2.0.  
  https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf

- NIST Cybersecurity Framework Profiles.  
  https://www.nist.gov/cyberframework/profiles

---

## Disclaimer

This project is based on a fictional case study created for learning and portfolio purposes. No real organization data is used.
