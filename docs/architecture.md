# Microsoft Entra ID Conditional Access Framework — Architecture

## 1. Purpose

This document describes the architecture of the Microsoft Entra ID Conditional Access Framework lab and its proposed enterprise security controls.

The architecture separates the controls actually configured in the Entra ID Free tenant from the proposed Conditional Access policies that require additional licensing.

## 2. Architecture Overview

The lab uses Microsoft Entra ID as its cloud identity platform.

The configured environment includes:
- A Microsoft Entra ID Free tenant.
- A pilot security group named IAM-Conditional-Access-Pilot.
- A test identity named Alex Morgan.
- Microsoft Authenticator registered as an authentication method.
- Tenant Security Defaults enabled.

The enterprise design adds proposed Conditional Access controls for MFA, administrative access, legacy authentication, device compliance, and emergency access.

## 3. Logical Architecture

```text
                 Users and Administrators
                           |
                           v
                 Microsoft Entra ID
                    Cloud Tenant
                           |
             +-------------+-------------+
             |                           |
             v                           v
       Pilot Security Group         Tenant Security
 IAM-Conditional-Access-Pilot          Defaults
             |
             v
        Alex Morgan
        Test Identity
             |
             v
    Microsoft Authenticator
       Registered on iPhone


       PROPOSED ENTERPRISE CONTROLS
           (Not enforced in this Free tenant)

             +--------------------------+
             | Conditional Access       |
             | Policy Design            |
             +--------------------------+
                         |
       +-----------------+------------------+
       |                 |                  |
       v                 v                  v
   Require MFA      Block Legacy       Require Compliant
   for Users        Authentication     Devices
       |
       v
   Require MFA for
   Administrative Roles

       SEPARATE SECURITY DESIGN

       Emergency Access Accounts Break-Glass
       Exclusion and Recovery Recommendations
```
## 4. Implemented Components

| Component | Purpose | Lab Status |
|---|---|---|
| Microsoft Entra ID | Cloud identity platform | Configured |
| Pilot security group | Organize pilot identities | Created |
| Alex Morgan | Test identity | Created |
| Microsoft Authenticator | Registered authentication method | Verified |
| Security Defaults | Tenant-level security baseline | Enabled |

## 5. Proposed Enterprise Security Controls

| Control | Security Objective | Implementation Status |
|---|---|---|
| Require MFA for all users | Reduce unauthorized account access | Design documented |
| Require MFA for administrators | Protect privileged identities | Design documented |
| Block legacy authentication | Reduce exposure from older authentication protocols | Design documented |
| Require compliant devices | Restrict access based on device compliance | Design documented |
| Emergency access accounts | Maintain controlled recovery access | Design documented |

These controls are policy designs and are not represented as active Conditional Access enforcement in the lab.

## 6. Authentication Flow

The intended enterprise authentication flow is:

1. A user attempts to access a cloud application.
2. Microsoft Entra ID authenticates the user's identity.
3. Tenant security settings and applicable access policies are evaluated.
4. Where configured, MFA and device requirements are evaluated.
5. Access is granted or denied according to the applicable controls.

In this lab, Security Defaults are enabled. The proposed custom Conditional Access policy evaluation steps describe the intended enterprise design, not a custom policy currently deployed in the tenant.

## 7. Licensing and Deployment Dependencies

- The current lab uses Microsoft Entra ID Free.
- Custom Conditional Access policy enforcement requires Microsoft Entra ID P1 or an eligible higher-level license.
- Risk-based Conditional Access capabilities require appropriate Microsoft Entra ID P2 licensing.
- Device compliance enforcement also depends on appropriate device-management capabilities and configuration.
- Enterprise deployment requires policy testing, emergency access planning, monitoring, and change approval.

No paid license or subscription is required to review the documentation in this repository.

## 8. Security Considerations

- Apply least-privilege access principles.
- Protect administrative identities with strong authentication.
- Maintain emergency access procedures.
- Review authentication and sign-in activity.
- Avoid excluding ordinary users from security controls without an approved business reason.
- Never store passwords, access tokens, or authentication codes in the repository.

## 9. Conclusion

This architecture provides a documented foundation for an enterprise Conditional Access framework.

The lab demonstrates available Entra ID configuration, while the proposed enterprise controls establish a roadmap for a future appropriately licensed implementation.
