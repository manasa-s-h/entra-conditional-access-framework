# Policy 04: Require Compliant Devices

## 1. Policy Overview

**Policy name:** CA-004 - Require Compliant Devices

**Objective:** Require users to access protected cloud resources from devices that meet the organization's security and compliance requirements.

**Policy type:** Proposed Conditional Access policy design.

**Enforcement status:** Design only. Not deployed in the Microsoft Entra ID Free lab.

## 2. Business Justification

Unmanaged or noncompliant devices can expose corporate information to unauthorized access, malware, and data leakage.

Requiring compliant devices helps organizations strengthen endpoint security and enforce Zero Trust access principles.

## 3. Scope

**Included users:**
- Standard employees.
- Contractors with approved access.
- Privileged administrators, subject to separate administrative policies.

**Target resources:**
- Microsoft 365.
- Microsoft Azure management portals.
- Other approved enterprise cloud applications.

**Excluded accounts:**
- Designated emergency access accounts.
- Approved service accounts where interactive Conditional Access is not applicable.

All exclusions must be documented and reviewed.

## 4. Device Conditions

The proposed policy evaluates device compliance using Microsoft Intune and Microsoft Entra device identity.

A compliant device should meet organizational requirements such as:

- Device encryption enabled.
- Supported operating system version.
- Active endpoint protection.
- Required security updates installed.
- Device not marked as compromised.
- Compliance status reported by Microsoft Intune.

## 5. Access Controls

**Grant control:** Require device to be marked as compliant.

**Expected behavior:**

- Compliant device: Access permitted when all other access requirements are satisfied.
- Noncompliant device: Access blocked.
- Unknown device compliance state: Access denied until compliance can be established.
- Unregistered device: Access denied where device compliance is required.

## 6. Zero Trust Considerations

This policy follows the principle of never automatically trusting a device based only on network location.

Access decisions should consider:

- User identity.
- Device identity.
- Device compliance.
- Authentication strength.
- Application sensitivity.
- Additional organizational security requirements.

## 7. Deployment Plan

1. Confirm Microsoft Intune licensing and device-management readiness.
2. Define device compliance requirements.
3. Enroll supported corporate devices.
4. Validate compliance reporting.
5. Create the Conditional Access policy in report-only mode.
6. Review sign-in logs and policy impact.
7. Resolve legitimate access issues.
8. Obtain security approval before enforcement.

## 8. Test Scenarios

| Test ID | Scenario | Expected Result |
|---|---|---|
| DEV-001 | User signs in from a compliant device | Access permitted |
| DEV-002 | User signs in from a noncompliant device | Access blocked |
| DEV-003 | Device compliance status is unknown | Access blocked |
| DEV-004 | User signs in from an unmanaged device | Access blocked |
| DEV-005 | Emergency access account signs in | Exclusion behavior follows approved emergency access design |

## 9. Security Considerations

- Do not treat network location as proof of device trust.
- Monitor device compliance changes.
- Review exclusions regularly.
- Avoid enforcing the policy before device enrollment and compliance reporting are operational.
- Maintain documented emergency access procedures.

## 10. Licensing and Lab Limitations

Custom Conditional Access policy enforcement requires Microsoft Entra ID P1 or higher.

Device compliance integration also requires appropriate Microsoft Intune licensing and configuration.

The current lab uses Microsoft Entra ID Free. This policy is an enterprise design and has not been deployed or enforced in the lab.

## 11. Validation Evidence

The following lab configuration has been verified:

- Microsoft Entra ID Free tenant.
- IAM-Conditional-Access-Pilot security group.
- Alex Morgan test user assigned to the pilot group.
- Microsoft Authenticator registered for the test user.
- Security Defaults enabled.

Device compliance enforcement through this proposed custom Conditional Access policy has not been tested.

## 12. Review

**Policy owner:** Identity and Access Management Team

**Review frequency:** Quarterly or after significant endpoint security changes.

**Approval:** Required before production deployment.
