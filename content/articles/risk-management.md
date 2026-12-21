# Risk Management

Risk management is the process of identifying, assessing, treating, and monitoring uncertainty that affects objectives. In product cybersecurity, it connects a threat to a consequence for a user or system and establishes who can accept the risk that remains after treatment.

An industrial monitoring gateway illustrates the process. A technician can authenticate to the gateway and still install an unauthorized firmware image. The distinction between authorizing a person and authenticating an image determines which control addresses the risk.

- [1. Product Context](#1-product-context)
  - [1.1. Intended Purpose and Reasonably Foreseeable Use](#11-intended-purpose-and-reasonably-foreseeable-use)
  - [1.2. Architecture and Trust Boundaries](#12-architecture-and-trust-boundaries)
- [2. Risk Acceptance Criteria and Methodology](#2-risk-acceptance-criteria-and-methodology)
  - [2.1. Likelihood and Impact](#21-likelihood-and-impact)
  - [2.2. Risk Matrix and Approval](#22-risk-matrix-and-approval)
- [3. Risk Assessment](#3-risk-assessment)
  - [3.1. Asset Inventory and Cybersecurity Objectives](#31-asset-inventory-and-cybersecurity-objectives)
  - [3.2. Threat Identification](#32-threat-identification)
  - [3.3. Risk Estimation](#33-risk-estimation)
  - [3.4. Risk Evaluation](#34-risk-evaluation)
- [4. Risk Treatment](#4-risk-treatment)
  - [4.1. Treatment Options](#41-treatment-options)
  - [4.2. Verification and Residual Risk](#42-verification-and-residual-risk)
- [5. Risk Communication](#5-risk-communication)
- [6. Risk Monitoring and Review](#6-risk-monitoring-and-review)
- [7. References](#7-references)

## 1. Product Context

The product context defines the deployment for which a risk decision holds. A change in the use of a measurement can alter the consequences of its corruption even when the gateway hardware and software remain identical.

### 1.1. Intended Purpose and Reasonably Foreseeable Use

The intended purpose and reasonably foreseeable use (IPRFU) describe both the specified functions and the ways people are likely to operate or maintain the product.

- Intended Purpose
  > The gateway collects vibration measurements from industrial equipment and forwards them to a maintenance dashboard. Operators use trends to schedule inspections. Independent equipment protection operates without the gateway.

- Operational Environment
  > The gateway resides on a segmented plant network. A site integrator configures access to a local mirror that stores copies of vendor firmware for sites with intermittent connectivity.

- Users and Foreseeable Use
  > Technicians initiate updates during maintenance windows. A technician servicing several gateways may reuse a cached image across the fleet. One unauthorized image could therefore affect several machines before an operator notices a discrepancy.

### 1.2. Architecture and Trust Boundaries

The gateway contains an updater and a running firmware image. The update path crosses a trust boundary where data supplied by the site becomes executable code on the device.

```mermaid
flowchart TD
    Vendor["Vendor release service"] -->|Firmware package| Mirror["Site mirror"]
    Mirror -->|Cached package| Updater
    Technician["Maintenance workstation"] -->|Install request| Updater
    subgraph Gateway
        Updater["Firmware updater"] -->|Installation| Runtime["Running firmware"]
    end
    Sensors["Vibration sensors"] -->|Measurements| Runtime
    Runtime -->|Telemetry| Dashboard["Maintenance dashboard"]
```

The gateway authenticates the technician who requests installation from the workstation. The mirror supplies the package. Only the vendor has authority to release firmware, so the gateway needs evidence of origin that remains valid after copying.

## 2. Risk Acceptance Criteria and Methodology

The risk owner defines the assessment period, decision thresholds, and approval authority before evaluating individual scenarios. The following scales, thresholds, and review intervals illustrate a product policy for the gateway.

### 2.1. Likelihood and Impact

- Likelihood
  > Likelihood estimates whether a threat actor will cause the specified consequence in the assessed deployment over a defined period. The estimate considers motivation, capability, access, exposure, and the effectiveness of existing controls.

- Impact
  > Impact describes the consequence if the event occurs. The assessment traces a technical loss to affected users, the number of devices exposed, and the effort required to restore trustworthy operation.

Germany's Federal Office for Information Security (Bundesamt für Sicherheit in der Informationstechnik, BSI) illustrates how to classify event frequency and damage in [BSI Standard 200-3](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Grundschutz/BSI_Standards/standard_200_3.pdf?__blob=publicationFile&v=2#page=26). The gateway assessment adapts that approach to a one-year forecast for one site.

The assessor records whether exploitation is manual or automated and whether it is theoretical, demonstrated, or observed in practice. These [indicators of exploitability](../articles/threat-modeling.md#337-bsi-likelihood-of-exploit) inform the forecast alongside evidence of actor access at the site.

| Likelihood | Evidence for the Next Twelve Months |
| --- | --- |
| Unlikely | Success depends on defeating an independent control whose effectiveness has been verified. |
| Possible | A capable actor has a credible opportunity, but access or timing constrains success. |
| Likely | Repeated opportunities and observed activity indicate that success is expected. |

For a known vulnerability, the [Common Vulnerability Scoring System (CVSS) v4.0](https://www.first.org/cvss/v4.0/specification-document) distinguishes confidentiality, integrity, and availability impacts on the vulnerable system and subsequent systems. The overall severity score also incorporates exploitability. Using that score as the impact axis would count some exploitation conditions twice.

| Impact | Operational Consequence |
| --- | --- |
| Limited | A local interruption resolves without losing measurements or delaying an inspection. |
| Significant | A technician must restore a device or repeat measurements before the next inspection. |
| Severe | Unreliable measurements can conceal equipment deterioration and cause a missed inspection. |

### 2.2. Risk Matrix and Approval

The intersection of the likelihood row and impact column determines the risk priority. The labels are ordered categories. Multiplying their ranks would imply numerical relationships that the evidence does not establish.

| Likelihood × Impact | Limited | Significant | Severe |
| --- | --- | --- | --- |
| Unlikely | Low | Low | Medium |
| Possible | Low | Medium | High |
| Likely | Medium | High | High |

- Low
  > The product risk owner may accept the risk with a documented rationale and review date.

- Medium
  > Acceptance requires the product risk owner and the site operations lead to verify the fallback procedure and approve the remaining exposure for a limited period.

- High
  > The release manager blocks deployment until treatment reduces the risk below High. A transfer agreement alone cannot authorize release.

The threshold excludes a credible path to a missed inspection because operators rely on the dashboard to schedule maintenance. Even an unlikely event with severe consequences requires an independent means of checking equipment condition.

## 3. Risk Assessment

A [risk assessment](https://csrc.nist.gov/pubs/sp/800/30/r1/final) connects evidence about threats and controls to a decision. A risk register preserves the scenario, affected product version, assumptions, estimates, supporting evidence, owner, and decision history.

### 3.1. Asset Inventory and Cybersecurity Objectives

Each inventory entry associates an asset with its location and an objective that engineers can verify.

| Asset | Location | Cybersecurity Objective |
| --- | --- | --- |
| Firmware image | Site mirror and gateway | Install only images authorized by the vendor for the device model. |
| Installation privileges | Gateway management interface | Restrict installation requests to authorized technicians. |
| Vibration measurements | Gateway and dashboard | Preserve values and timestamps from acquisition to display. |

### 3.2. Threat Identification

[Threat modeling](../articles/threat-modeling.md) examines components and data flows against the objectives. The [STRIDE model](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) classifies threats as spoofing, tampering, repudiation, information disclosure, denial of service, and elevation of privilege.

Scenario `R-01` concerns unauthorized firmware that conceals equipment deterioration. One path begins when a malicious maintainer with write access to the site mirror substitutes a modified image. A technician initiates a routine update. The gateway installs the image without authenticating its origin, allowing the running firmware to suppress evidence of increasing vibration.

MITRE Adversarial Tactics, Techniques, and Common Knowledge (ATT&CK) describes the adversary's behavior. MITRE EMB3D identifies the corresponding embedded device threat. The Common Weakness Enumeration (CWE) classifies the implementation defect. All three entries describe aspects of the same tampering scenario.

| Source | Classification | Relevance to `R-01` |
| --- | --- | --- |
| MITRE ATT&CK | [T1693.001 System Firmware](https://attack.mitre.org/techniques/T1693/001/) | The adversary modifies system firmware. |
| MITRE EMB3D | [TID-211 Device Allows Unauthenticated Firmware Installation](https://emb3d.mitre.org/threats/TID-211.html) | The embedded device accepts an unauthenticated package. |
| CWE | [CWE-494 Download of Code Without Integrity Check](https://cwe.mitre.org/data/definitions/494.html) | The updater downloads and executes code without verifying its origin and integrity. |

### 3.3. Risk Estimation

The initial estimate credits only controls already in operation. In this example, the gateway authenticates technicians and the site restricts mirror access to maintenance staff.

- Likelihood — Possible
  > A maintainer seeking to conceal missed maintenance has permission to replace cached packages and knows the device format. Success depends on a technician selecting the affected image during an update window.

- Impact — Severe
  > Replacing the running firmware gives the actor complete control over the gateway's reported values. This supports a CVSS Vulnerable System Integrity impact of High (`VI:H`). The operational consequence is severe because plausible but false readings can postpone an inspection.

### 3.4. Risk Evaluation

Possible likelihood and Severe impact place `R-01` in the High category. Restricting installation privileges leaves the package source unchecked, so the release manager withholds approval. The firmware team owns the corrective action and records the evidence required for reassessment.

Uncertainty matters when it changes the decision. For Severe impact, both Possible and Likely yield High. The team can proceed with treatment while investigating reports of similar incidents. A reduction to Unlikely would change the approval requirements and needs supporting evidence.

## 4. Risk Treatment

Risk treatment selects and verifies measures that change exposure or allocate responsibility for consequences. Residual risk is the exposure that remains after those measures take effect.

### 4.1. Treatment Options

The gateway team considers the following options in order of preference. The order reflects the site's need to preserve monitoring even when a provider covers the cost of recovery.

1. Avoidance

    Removing the mirror eliminates this distribution path. The site requires offline maintenance, so removing the mirror would also prevent scheduled updates during connectivity outages.

2. Mitigation

    The vendor signs each release. The gateway uses a protected vendor public key to verify the signature covering the image and its target model. It also checks that the signed model matches the device. This [secure firmware update](https://emb3d.mitre.org/mitigations/MID-026.html) control preserves offline operation.

3. Acceptance

    The designated approvers retain the remaining exposure when the verified controls satisfy the acceptance criteria. The decision records the scope, justification, and expiration date.

4. Transfer

    A service agreement can allocate recovery costs to a provider. The possibility of a missed inspection remains with the operator and still requires evaluation.

### 4.2. Verification and Residual Risk

For `R-01`, the release test compares a valid package with three negative cases. The expected results apply to both normal installation and recovery.

| Test Package | Expected Result |
| --- | --- |
| Valid vendor signature for this model | Install the authorized image. |
| Missing signature | Reject the package and retain the current image. |
| Image altered after signing | Reject the package and retain the current image. |
| Valid signature for another model | Reject the package and retain the current image. |

In this example, both installation paths pass all four tests. Substitution at the mirror alone no longer succeeds in the tested cases. A compromise of the vendor signing process could still produce a harmful image with a valid signature. The assessor checks the signing service access list for site accounts and reviews evidence of independent release approval.

The records confirm that site staff lack signing access and that a second reviewer authorizes each release. The team therefore rates installation of unauthorized firmware as Unlikely. The impact remains Severe because signature verification cannot limit the behavior of an installed image. The resulting Medium risk requires joint approval.

For the assessed release, the product risk owner and site operations lead approve `R-01` for one quarter after a site drill confirms that technicians can check vibration independently before the inspection deadline. The register links the release identifier, test report, signing review, drill record, and approval. A failed drill leaves the acceptance condition unmet.

## 5. Risk Communication

The release documentation identifies the affected versions, the residual risk, and the site conditions required for acceptance. It assigns specific actions to the people who can detect a change in those conditions.

- Integrators
  > Integrators restrict mirror access, preserve the gateway's verification settings, and confirm rejection of unauthorized packages during commissioning. They report any alternative installation path to the product risk owner.

- Operators
  > A compromised signing process can produce a package that passes verification. Operators compare dashboard trends with independent measurements before each inspection deadline. They escalate discrepancies to maintenance and use the independent readings while the gateway is under review.

## 6. Risk Monitoring and Review

The product risk owner reviews `R-01` before each quarterly approval expires. The interval matches the site's maintenance cycle, when technicians can repeat the independent measurement drill and verify deployed versions. Renewal requires current evidence of control effectiveness.

A change to the updater, recovery path, signing service, mirror permissions, or operational use triggers immediate reassessment. A suspected signing compromise or an unexplained measurement discrepancy also reopens the decision. The owner suspends the affected approval, records the trigger, and revises the estimates.

If the independence of the signing service is in doubt, the Unlikely rating loses its justification. A return to Possible raises the risk to High and blocks further deployment pending treatment.

## 7. References

- Sentenz [Threat Modeling](../articles/threat-modeling.md) article.
- National Institute of Standards and Technology [Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) publication.
- German Federal Office for Information Security [BSI Standard 200-3, Risikoanalyse auf der Basis von IT-Grundschutz](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Grundschutz/BSI_Standards/standard_200_3.pdf?__blob=publicationFile&v=2#page=26) standard.
- Forum of Incident Response and Security Teams [Common Vulnerability Scoring System v4.0](https://www.first.org/cvss/v4.0/specification-document) specification.
- Microsoft [Microsoft Threat Modeling Tool Threats](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) documentation.
- MITRE [ATT&CK T1693.001, Modify Firmware: System Firmware](https://attack.mitre.org/techniques/T1693/001/) technique entry.
- MITRE [EMB3D TID-211, Device Allows Unauthenticated Firmware Installation](https://emb3d.mitre.org/threats/TID-211.html) threat entry.
- MITRE [CWE-494, Download of Code Without Integrity Check](https://cwe.mitre.org/data/definitions/494.html) weakness entry.
- MITRE [EMB3D MID-026, Secure Firmware Update](https://emb3d.mitre.org/mitigations/MID-026.html) mitigation entry.
