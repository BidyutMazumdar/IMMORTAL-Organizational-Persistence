
# IMMORTAL™ — PROPRIETARY COMMERCIAL SOFTWARE SECURITY POLICY

## SECURITY GOVERNANCE · VULNERABILITY REPORTING · RESPONSIBLE DISCLOSURE · RELEASE INTEGRITY · RISK MANAGEMENT

**PROPRIETARY COMMERCIAL SOFTWARE IP · ALL RIGHTS RESERVED · RESPONSIBLE SECURITY DISCLOSURE**

[![Proprietary Commercial IP](https://img.shields.io/badge/IP-Proprietary_Commercial_IP-8B5CF6?style=for-the-badge)](https://zenodo.org/records/25233773)
[![All Rights Reserved](https://img.shields.io/badge/Rights-All_Rights_Reserved-red?style=for-the-badge)](https://zenodo.org/records/25233773)
[![Security Policy](https://img.shields.io/badge/Security-Responsible_Disclosure-blue?style=for-the-badge)](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence/blob/main/SECURITY.md)
[![Current Release](https://img.shields.io/badge/Release-V1.1.1-success?style=for-the-badge)](https://doi.org/10.5281/zenodo.25233773)
[![ORCID](https://img.shields.io/badge/Creator-ORCID_Authority-A6CE39?style=for-the-badge)](https://orcid.org/0009-0007-5615-3558)

---

## 1. POLICY PURPOSE AND SECURITY OBJECTIVE

This document establishes the security reporting, vulnerability-handling, responsible-disclosure and software-integrity policy applicable to the **IMMORTAL™ Proprietary Commercial Software IP Portfolio**, to the extent of the software materials and associated rights lawfully owned or controlled by the rights holder.

The policy provides a defined process for identifying, reporting, assessing, documenting and addressing potential security vulnerabilities affecting the IMMORTAL™ software releases and their associated original materials.

Its principal objectives are to:

- Establish a responsible channel for reporting potential security vulnerabilities.
- Encourage coordinated and confidential vulnerability disclosure.
- Protect the integrity of proprietary software packages and release artifacts.
- Support appropriate technical assessment and risk classification.
- Distinguish confirmed vulnerabilities from unverified reports and general software defects.
- Define security-related limitations and deployment responsibilities.
- Preserve the integrity of release-specific documentation and verification records.
- Clarify the respective security responsibilities of the rights holder, authorized licensees and third-party component maintainers.

**This document is a software security and vulnerability-disclosure policy. It does not constitute a security certification, independent audit report, regulatory approval, penetration-test report or warranty of vulnerability-free operation.**

---

## 2. PROJECT AND SOFTWARE IDENTIFICATION

| Field | Official Information |
|---|---|
| Product / Software IP | IMMORTAL™ |
| Project | IMMORTAL — Organizational Persistence |
| Classification | Proprietary Commercial Software Intellectual Property |
| Resource Type | Computer Software |
| Creator and Rights Holder | Bidyut Mazumdar |
| ORCID | [0009-0007-5615-3558](https://orcid.org/0009-0007-5615-3558) |
| Official Repository | [IMMORTAL-Organizational-Persistence](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence) |
| Current Zenodo Record | [IMMORTAL™ — Consolidated Commercial IP Software Portfolio](https://zenodo.org/records/25233773) |
| Current DOI | [10.5281/zenodo.25233773](https://doi.org/10.5281/zenodo.25233773) |
| All-Versions DOI | [10.5281/zenodo.25233772](https://doi.org/10.5281/zenodo.25233772) |
| Current Release | V1.1.1 |
| Release Family | V1.0.0 · V1.1.0 · V1.1.1 |
| Runtime Target | Python 3.10 or later |
| Copyright | © 2026 Bidyut Mazumdar. All Rights Reserved, subject to applicable law and third-party rights. |

**Official security-policy location:**  
[SECURITY.md — GitHub Repository](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence/blob/main/SECURITY.md)

---

## 3. SECURITY POLICY SCOPE

This policy applies to potential security vulnerabilities affecting the following IMMORTAL™ commercial software releases and their associated original distribution materials:

| Release | Release Classification | Security Policy Coverage |
|---|---|---|
| V1.0.0 | Foundational Commercial Software Release | Included |
| V1.1.0 | Ordered Batch Evaluation Release | Included |
| V1.1.1 | Hardened Input Validation Release | Included |

The policy covers, where applicable:

- Original Python source code.
- Software-processing and evaluation logic.
- Command-line interfaces and execution pathways.
- Input validation and structured data handling.
- JSON input and output processing.
- Batch evaluation functionality.
- Contract-parameterized royalty calculation components.
- Software configuration and execution behaviour.
- Original release documentation and technical specifications.
- Package contents and distribution integrity.
- Original test code and associated verification materials.
- Security-relevant interactions between documented software components.

The policy also provides guidance for reports concerning third-party dependencies where those dependencies are distributed with, incorporated into or required by an IMMORTAL™ release.

**Scope limitation:** A vulnerability in an external dependency is not automatically a vulnerability in original IMMORTAL™ code. Such reports should identify the affected dependency, version, relevant software release and demonstrated impact wherever that information is available.

---

## 4. SECURITY REPORTING — RESPONSIBLE DISCLOSURE

Security researchers, software users, authorized licensees and other individuals who identify a potential vulnerability are encouraged to report it responsibly.

### 4.1 Preferred Reporting Channel

The preferred reporting route is GitHub's private vulnerability reporting mechanism, if it is enabled for the repository.

**Official repository:**

[IMMORTAL-Organizational-Persistence — GitHub](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence)

**Security reporting destination:**

[Open the official GitHub repository security page](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence/security)

Where GitHub private vulnerability reporting is available, submit the report through that private mechanism rather than publishing vulnerability details in a public issue.

If private vulnerability reporting is unavailable, use the repository's available contact route to request a private disclosure channel. Do not publish exploit details, sensitive information or weaponizable proof-of-concept material in a public issue.

### 4.2 Information to Include in a Security Report

A useful vulnerability report should include, where reasonably available:

1. **Vulnerability summary:** A concise description of the suspected security issue.
2. **Affected release:** The relevant IMMORTAL™ version, preferably with exact release identification.
3. **Affected component:** The file, module, function, interface or dependency involved.
4. **Environment:** Relevant operating system, Python version and execution environment.
5. **Technical explanation:** The conditions under which the issue may occur.
6. **Reproduction procedure:** A minimal, controlled set of steps sufficient to reproduce the issue.
7. **Security impact:** The potential effect on confidentiality, integrity, availability or execution safety.
8. **Evidence:** Relevant error messages, logs, screenshots or sanitized output.
9. **Suggested mitigation:** A proposed corrective measure, if available.
10. **Disclosure status:** Whether the issue has already been reported or publicly disclosed elsewhere.

Reports should avoid including passwords, access tokens, private keys, personal information, confidential licensee data or other unnecessary sensitive information.

### 4.3 Private Disclosure Requirement

Potential vulnerabilities should be reported privately before public disclosure whenever a suitable private reporting channel is available.

Reporters should:

- Avoid publishing exploit instructions before coordinated disclosure.
- Avoid exposing confidential source materials or restricted release files.
- Avoid accessing, modifying or extracting information from systems without authorization.
- Avoid testing against third-party systems without explicit permission.
- Limit testing to the minimum necessary to demonstrate the suspected issue.
- Preserve relevant technical evidence without unnecessarily collecting sensitive data.

A vulnerability report does not authorize access to restricted software packages, private systems, confidential information or any environment for which the reporter lacks permission.

---

## 5. RESPONSIBLE DISCLOSURE PRINCIPLES

IMMORTAL™ follows a coordinated and good-faith vulnerability disclosure approach.

The intended process is:

1. **Submission:** The reporter submits a potential vulnerability through an appropriate private channel.
2. **Acknowledgement:** The report may be acknowledged when it has been received and can be reviewed.
3. **Initial assessment:** The available information is examined to determine whether the report concerns a plausible security issue.
4. **Technical verification:** The issue may be assessed in a controlled environment, subject to available evidence and reproduction capability.
5. **Risk classification:** The potential impact, affected release and relevant conditions are evaluated.
6. **Mitigation assessment:** A corrective change, configuration recommendation or other mitigation may be considered.
7. **Release consideration:** Where appropriate, a corrected release or security-related update may be prepared.
8. **Coordinated disclosure:** Public disclosure may be coordinated after reasonable assessment and mitigation efforts, subject to applicable legal obligations and the circumstances of the report.

**No fixed acknowledgement deadline, remediation deadline, service-level agreement or guaranteed disclosure schedule is established by this policy.**

The timing and outcome of a report depend on its completeness, reproducibility, severity, technical complexity, affected components and available resources.

---

## 6. SECURITY ISSUE CLASSIFICATION

Reported issues may be assessed using the following general impact categories.

| Category | General Description | Illustrative Security Concern |
|---|---|---|
| Critical | Potential for severe compromise of an affected system or highly consequential unauthorized access | Demonstrable critical compromise under realistic conditions |
| High | Significant security impact affecting important software or data protections | Serious unauthorized modification or execution impact |
| Medium | Material but constrained security weakness | Input-handling weakness with demonstrable security consequences |
| Low | Limited security impact or narrowly applicable weakness | Minor security-relevant validation or configuration issue |
| Informational | Security observation without a demonstrated vulnerability | Hardening recommendation or non-exploitable design concern |

These categories are descriptive policy classifications, not a declaration that any vulnerability currently exists.

Where sufficient technical information is available, severity assessment may consider:

- Exploitability.
- Required attacker privileges.
- User interaction requirements.
- Attack complexity.
- Confidentiality impact.
- Integrity impact.
- Availability impact.
- Scope of affected components.
- Practical deployment conditions.
- Availability of effective mitigations.

A formal CVSS score should not be assumed unless an applicable version of the Common Vulnerability Scoring System has actually been used and the scoring rationale is documented.

---

## 7. SECURITY-RELEVANT SOFTWARE CHARACTERISTICS

The documented IMMORTAL™ V1.x software release family includes structural persistence evaluation, structured input processing, ordered batch evaluation and contract-parameterized royalty computation capabilities.

Security assessment may therefore consider the following areas.

### 7.1 Input Validation and Structured Data Handling

Relevant concerns may include:

- Unexpected input types or structures.
- Invalid or malformed JSON data.
- Missing or inconsistent fields.
- Unexpected values and boundary conditions.
- Improper handling of invalid single-row input.
- Unexpected batch input structures.
- Input-processing failures.
- Error-handling behaviour.

### 7.2 Batch Processing

For the V1.1.0 and subsequent release lineage, security-relevant assessment may include:

- Batch input validation.
- Preservation of processing order.
- Handling of malformed batch entries.
- Unexpected input volume.
- Resource consumption.
- Error isolation and failure handling.
- Consistency of batch output.

### 7.3 Royalty Calculation Component

Security-related assessment may include:

- Validation of supplied contractual parameters.
- Numeric input handling.
- Boundary and precision conditions.
- Unexpected or invalid calculation inputs.
- Output consistency.
- Handling of malformed calculation requests.

The presence of a royalty calculation component does not establish that the software validates the legal enforceability of a contract, verifies revenue or determines legal payment entitlement.

### 7.4 Command-Line and Runtime Behaviour

Where applicable, reports may address:

- Unexpected command-line arguments.
- Input and output path handling.
- File-processing behaviour.
- Runtime exceptions.
- Unauthorized file access caused by demonstrable software behaviour.
- Unsafe execution conditions.
- Unexpected resource consumption.

### 7.5 Package and Release Integrity

Potential concerns may include:

- Unexpected changes to release artifacts.
- Archive corruption.
- Mismatches between expected and observed checksums.
- Unexpected or duplicated archive entries.
- Unintended inclusion of sensitive files.
- Unexplained changes to release manifests.
- Distribution or provenance inconsistencies.

These areas identify reasonable security assessment subjects. They do not assert that every listed security control is implemented or independently validated.

---

## 8. RELEASE INTEGRITY AND CHECKSUM VERIFICATION

IMMORTAL™ V1.x distribution packages are accompanied by release-specific integrity information.

The consolidated Zenodo record identifies the following release archives:

| Release | Distribution Package |
|---|---|
| V1.0.0 | `IMMORTAL_V1.0.0_COMMERCIAL_IP_SOFTWARE_RELEASE.zip` |
| V1.1.0 | `IMMORTAL_V1.1.0_COMMERCIAL_IP_SOFTWARE_RELEASE.zip` |
| V1.1.1 | `IMMORTAL_V1.1.1_COMMERCIAL_IP_SOFTWARE_RELEASE.zip` |
| Integrity Register | `IMMORTAL_V1X_SHA256SUMS.txt` |

**Official distribution record:**

[IMMORTAL™ — Zenodo Record 25233773](https://zenodo.org/records/25233773)

**SHA-256 checksum register:**

[Download IMMORTAL V1.x SHA-256 Register](https://zenodo.org/records/25233773/files/IMMORTAL_V1X_SHA256SUMS.txt?download=1)

### 8.1 Independent Integrity Verification

Users should independently calculate the SHA-256 digest of a downloaded release archive and compare it with the corresponding value in the official checksum register.

For example, on a system with Python installed:

```bash
python -c "import hashlib,sys; p=sys.argv[1]; h=hashlib.sha256(); f=open(p,'rb'); [h.update(b) for b in iter(lambda:f.read(1024*1024),b'')]; print(h.hexdigest())" IMMORTAL_V1.1.1_COMMERCIAL_IP_SOFTWARE_RELEASE.zip
```

Alternatively, on a system providing `sha256sum`:

```bash
sha256sum IMMORTAL_V1.1.1_COMMERCIAL_IP_SOFTWARE_RELEASE.zip
```

A matching SHA-256 digest provides evidence that the calculated file content matches the referenced digest, subject to the integrity and authenticity of the reference value itself.

**A checksum match does not independently prove that software is secure, malware-free, correctly implemented or suitable for production deployment.**

### 8.2 Authoritative Release Identification

For release identification, users should refer to:

- The official GitHub repository.
- The relevant version-specific release documentation.
- The official Zenodo record.
- The release-specific SHA-256 manifest.
- Applicable file-level rights and licensing notices.

A file obtained from an unofficial mirror or an unidentified third-party source should not be presumed to be an authentic IMMORTAL™ release.

---

## 9. SECURITY VERIFICATION AND TESTING LIMITATIONS

The documented release packages contain software testing and verification materials.

The recorded test-execution information is:

| Release | Tests per Cycle | Cycles | Recorded Executions |
|---|---:|---:|---:|
| V1.0.0 | 30 | 10 | 300 |
| V1.1.0 | 36 | 10 | 360 |
| V1.1.1 | 41 | 10 | 410 |
| **Total** | | | **1,070** |

**Total recorded test executions: 1,070.**

These figures represent repeated test executions across documented cycles. They do not represent 1,070 distinct test cases or independent security tests.

The presence of unit tests, repeated executions, archive checks or checksum manifests should not be interpreted as proof of:

- Absence of exploitable vulnerabilities.
- Complete security coverage.
- Formal verification of the entire software.
- Independent penetration testing.
- Independent third-party security certification.
- Regulatory approval.
- Production security readiness.
- Security assurance across all operating systems and deployment environments.

Security verification claims must remain limited to the actual tests, artifacts, environments and results documented for the relevant release.

---

## 10. THIRD-PARTY DEPENDENCIES AND EXTERNAL COMPONENTS

IMMORTAL™ may incorporate, reference or depend upon third-party software, libraries, packages, tools or other external materials.

Such components remain subject to their respective:

- Copyright and ownership rights.
- Open-source licences.
- Commercial licence conditions.
- Security advisories.
- Vulnerability disclosure procedures.
- Redistribution requirements.
- Attribution obligations.
- Maintenance and update policies.
- Applicable contractual conditions.

A vulnerability in a third-party component should, where possible, be reported to the relevant upstream maintainer through its official security reporting process.

Reports involving third-party dependencies should identify:

1. The dependency name.
2. The affected dependency version.
3. The relevant IMMORTAL™ release.
4. The nature of the suspected vulnerability.
5. Whether the issue affects the documented IMMORTAL™ execution path.
6. Any available upstream advisory or vulnerability identifier.

**This policy does not replace the security policies of third-party dependency maintainers and does not transfer responsibility for third-party software ownership or maintenance to the IMMORTAL™ rights holder.**

Third-party licences and security obligations remain independent of the proprietary commercial IP rights position applicable to original IMMORTAL™ materials.

---

## 11. SECURITY RESPONSIBILITIES OF USERS AND LICENSEES

Users and authorized commercial licensees are responsible for evaluating the security implications of their intended use and deployment environment.

Depending on the applicable deployment and written licence agreement, appropriate responsibilities may include:

- Obtaining software from an authorized source.
- Verifying release identity and package integrity.
- Reviewing relevant release documentation.
- Maintaining supported runtime environments.
- Applying appropriate operating-system and dependency updates.
- Protecting local files and execution environments.
- Restricting access to sensitive inputs and outputs.
- Avoiding unnecessary exposure of confidential information.
- Reviewing software behaviour before integration.
- Maintaining appropriate backup and recovery procedures.
- Assessing operational and regulatory requirements independently.
- Reporting suspected vulnerabilities responsibly.

An authorized licensee must not assume that software publication, file access or a checksum match establishes that the software is appropriate for every operational environment.

Any additional security controls, service obligations, support arrangements, incident-response responsibilities or maintenance commitments must be expressly established in the applicable written commercial agreement.

---

## 12. SECURITY BOUNDARIES AND NON-REPRESENTATIONS

IMMORTAL™ is distributed as a proprietary commercial software portfolio within its documented implementation scope.

Unless expressly established by a separate, verifiable record or executed agreement, this policy does not represent that the software has undergone:

- Independent penetration testing.
- Independent security certification.
- Formal verification by an external authority.
- Independent source-code audit.
- Regulatory security assessment.
- Production deployment validation.
- External operational security monitoring.
- Continuous vulnerability scanning.
- A guaranteed security maintenance programme.
- A guaranteed incident-response service.
- A formal security service-level agreement.

This policy also does not represent that IMMORTAL™ operates as:

- A hosted security monitoring service.
- A managed security service.
- A security operations centre.
- A cloud-hosted SaaS platform.
- An automated incident-response platform.
- A production security enforcement service.

**Security claims must be limited to documented implementation facts and verifiable assessment results.**

The software should undergo additional security assessment appropriate to its intended environment before any consequential commercial or operational deployment.

---

## 13. SECURITY INCIDENTS AND POTENTIAL EXPOSURE

A suspected security incident involving IMMORTAL™ software should be assessed according to its actual technical circumstances.

Relevant considerations may include:

- The affected release and component.
- Whether the software was obtained from an authorized source.
- Whether package integrity can be established.
- Whether unauthorized access or modification is demonstrable.
- Whether sensitive information may have been exposed.
- Whether the incident originates from IMMORTAL™ code or a third-party dependency.
- Whether the issue is reproducible.
- Whether an affected environment requires containment or further investigation.

Where an incident may involve compromised credentials, sensitive information or unauthorized system access, affected users should take appropriate protective measures within their own systems and follow applicable organizational incident-response procedures.

Reports should not include unnecessary personal data, secrets, credentials, private keys or confidential third-party information.

This policy does not establish a managed incident-response service or guarantee investigation of incidents occurring within independently operated user environments.

---

## 14. SECURITY UPDATES AND CORRECTIVE RELEASES

Where a security issue is assessed as valid and a corrective measure is technically and commercially appropriate, the rights holder may consider:

- Corrective source-code changes.
- Input-validation improvements.
- Error-handling changes.
- Dependency-related recommendations.
- Configuration guidance.
- Updated technical documentation.
- Corrected distribution packages.
- Release-specific security notices.

Any corrective release should be identified through the applicable official publication or repository record.

A future release, patch, security advisory or maintenance commitment must not be presumed until it is actually published or expressly agreed.

**No guaranteed update frequency, long-term support period or automatic maintenance entitlement is created by this policy.**

Security-related updates and support obligations for an authorized licensee may be governed by a separate written commercial licence or support agreement.

---

## 15. PUBLIC DISCLOSURE AND SECURITY ADVISORIES

Public disclosure of a confirmed vulnerability should be approached in a manner that reduces unnecessary risk to users and affected parties.

Where appropriate, a public security notice may identify:

- The affected software release.
- The relevant component.
- The general nature of the vulnerability.
- The assessed severity and supporting rationale.
- Known affected configurations.
- Available mitigation or corrective measures.
- Relevant corrected release information.
- Any applicable third-party advisory references.

Public notices should avoid unnecessary disclosure of sensitive operational details or exploit instructions that could increase risk before appropriate mitigation is available.

A vulnerability should not be described as confirmed solely because a report has been submitted.

The publication of a security advisory does not, by itself, establish that every deployment is affected or that every reported impact is reproducible.

---

## 16. SECURITY RESEARCHER CONDUCT

Good-faith security research is encouraged within lawful and authorized boundaries.

Researchers are expected to:

- Act in good faith.
- Respect applicable law and contractual restrictions.
- Avoid unauthorized access to systems or data.
- Avoid service disruption and destructive testing.
- Avoid social engineering or deception against individuals.
- Avoid unnecessary collection or disclosure of personal information.
- Avoid accessing restricted files without authorization.
- Avoid testing third-party infrastructure without permission.
- Provide sufficient technical evidence for responsible assessment.
- Allow reasonable opportunity for coordinated disclosure.

This policy does not authorize conduct that would otherwise be unlawful, unauthorized or prohibited by applicable contractual obligations.

**No safe-harbour guarantee, immunity from legal claims or blanket authorization to conduct security testing is created by this policy.**

Any assessment of researcher conduct must consider the actual facts, applicable law and the scope of any authorization.

---

## 17. BUG BOUNTY AND RESEARCHER COMPENSATION

**No public bug bounty programme or guaranteed vulnerability-reporting reward is established by this policy.**

Submission of a vulnerability report does not automatically create:

- A payment obligation.
- A reward entitlement.
- A consulting relationship.
- An employment relationship.
- A commercial licence.
- A contractual service arrangement.
- A right to access restricted software or systems.

Any compensation, recognition, consulting engagement or other arrangement must be separately and expressly agreed in writing.

---

## 18. COMMERCIAL IP, CONFIDENTIALITY AND SECURITY REPORTS

IMMORTAL™ is maintained as proprietary commercial software intellectual property.

Security reporting must respect the applicable rights and confidentiality conditions governing:

- Proprietary source code.
- Restricted release archives.
- Confidential implementation materials.
- Non-public technical documentation.
- Licensee information.
- Third-party intellectual property.
- Personal and commercially sensitive information.

Submitting a vulnerability report does not transfer ownership of IMMORTAL™ intellectual property to the reporter or grant a licence to use, reproduce, modify, distribute or commercially exploit proprietary software materials.

Similarly, the proprietary status of IMMORTAL™ does not eliminate the independent rights of a reporter in their own original research or materials, subject to applicable law and any valid separate agreement.

Any handling of confidential vulnerability information should be limited to what is reasonably necessary for technical assessment, mitigation and responsible disclosure.

---

## 19. RELATIONSHIP WITH OTHER PROJECT POLICIES

This SECURITY.md document should be read together with the applicable project and release documentation.

Relevant official resources include:

- [Official GitHub Repository](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence)
- [IMMORTAL™ Rights Declaration — RIGHTS.md](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence/blob/main/RIGHTS.md)
- [IMMORTAL™ Commercial Licensing Documentation](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence/blob/main/docs/COMMERCIAL_LICENSING.md)
- [IMMORTAL™ Archive Distribution and Access Policy](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence/blob/main/docs/ARCHIVE_DISTRIBUTION_AND_ACCESS.md)
- [Official Zenodo Commercial Software Record](https://zenodo.org/records/25233773)
- [Current DOI](https://doi.org/10.5281/zenodo.25233773)
- [All-Versions DOI](https://doi.org/10.5281/zenodo.25233772)
- [Creator ORCID](https://orcid.org/0009-0007-5615-3558)

The relevant rights declaration governs the proprietary intellectual-property position. The applicable commercial licence agreement, where executed, governs the authorized commercial relationship.

This security policy does not supersede third-party licence conditions, mandatory statutory obligations or any valid separately executed agreement.

---

## 20. POLICY INTERPRETATION AND LIMITATIONS

This document establishes a responsible security reporting and disclosure policy for the identified IMMORTAL™ software portfolio.

It should not be interpreted as:

- A guarantee that the software contains no vulnerabilities.
- A statement that every possible security threat has been assessed.
- A certification of secure software development practices.
- An independent security audit.
- A penetration-testing report.
- A warranty of production readiness.
- A commitment to remediate every reported issue.
- A commitment to maintain every historical release indefinitely.
- A substitute for an organization's own security assessment.

The interpretation and application of this policy remain subject to applicable law, actual technical circumstances and any relevant executed commercial agreement.

Mandatory statutory rights, exceptions, limitations and obligations remain unaffected.

---

## 21. DOCUMENT AUTHORITY AND VERSION CONTROL

| Field | Value |
|---|---|
| Document | SECURITY.md |
| Project | IMMORTAL™ — Organizational Persistence |
| Document Type | Software Security and Vulnerability Disclosure Policy |
| Classification | Proprietary Commercial Software IP Policy |
| Applicable Release Family | V1.0.0 · V1.1.0 · V1.1.1 |
| Current Release | V1.1.1 |
| Rights Holder | Bidyut Mazumdar |
| ORCID | [0009-0007-5615-3558](https://orcid.org/0009-0007-5615-3558) |
| Official Repository | [IMMORTAL-Organizational-Persistence](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence) |
| Official Zenodo Record | [Record 25233773](https://zenodo.org/records/25233773) |
| Current DOI | [10.5281/zenodo.25233773](https://doi.org/10.5281/zenodo.25233773) |
| All-Versions DOI | [10.5281/zenodo.25233772](https://doi.org/10.5281/zenodo.25233772) |
| Policy Status | Project Security Policy |
| Copyright | © 2026 Bidyut Mazumdar. All Rights Reserved, subject to applicable law and third-party rights. |

**Official document location:**

[SECURITY.md — IMMORTAL™ GitHub Repository](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence/blob/main/SECURITY.md)

---

## 22. FINAL SECURITY DECLARATION

**IMMORTAL™ IS PROPRIETARY COMMERCIAL SOFTWARE INTELLECTUAL PROPERTY.**

**SECURITY REPORTING IS GOVERNED BY RESPONSIBLE DISCLOSURE, TECHNICAL EVIDENCE AND APPLICABLE LAW.**

This policy establishes the intended process for reporting and assessing potential security vulnerabilities affecting the documented IMMORTAL™ commercial software release family.

The rights holder encourages good-faith, lawful and responsible reporting through the designated private reporting route where available.

Security claims, vulnerability assessments and corrective-release statements must remain limited to verifiable technical evidence and documented implementation facts.

No independent security certification, penetration-test result, regulatory approval, guaranteed remediation schedule, bug bounty programme or production security warranty is implied by this document.

The proprietary intellectual-property position remains subject to applicable law and third-party rights. Authorized commercial deployment, integration, modification, redistribution and other commercial exploitation remain governed by the applicable separate written commercial licence.

**RIGHTS HOLDER:** Bidyut Mazumdar

**CREATOR IDENTITY:** [Bidyut Mazumdar — ORCID 0009-0007-5615-3558](https://orcid.org/0009-0007-5615-3558)

**OFFICIAL PROJECT:** [IMMORTAL-Organizational-Persistence](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence)

**OFFICIAL SECURITY POLICY:** [SECURITY.md](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence/blob/main/SECURITY.md)

**OFFICIAL ZENODO PUBLICATION:** [IMMORTAL™ — Consolidated Commercial IP Software Portfolio](https://zenodo.org/records/25233773)

**CURRENT DOI:** [10.5281/zenodo.25233773](https://doi.org/10.5281/zenodo.25233773)

**ALL-VERSIONS DOI:** [10.5281/zenodo.25233772](https://doi.org/10.5281/zenodo.25233772)

---

**IMMORTAL™**  
**PROPRIETARY COMMERCIAL SOFTWARE INTELLECTUAL PROPERTY**

**SECURITY GOVERNANCE · RESPONSIBLE DISCLOSURE · VULNERABILITY REPORTING · RELEASE INTEGRITY**

**© 2026 Bidyut Mazumdar. All Rights Reserved, subject to applicable law and third-party rights.**

[OFFICIAL CREATOR ORCID](https://orcid.org/0009-0007-5615-3558) · [OFFICIAL GITHUB REPOSITORY](https://github.com/BidyutMazumdar/IMMORTAL-Organizational-Persistence) · [OFFICIAL ZENODO RECORD](https://zenodo.org/records/25233773) · [CURRENT DOI](https://doi.org/10.5281/zenodo.25233773)
