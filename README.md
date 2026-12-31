# Microsoft Entra ID Conditional Access Framework

## Project Overview

This project demonstrates the design of a Microsoft Entra ID cloud identity security framework, focusing on Conditional Access, multifactor authentication (MFA), and Zero Trust principles.

The project uses a Microsoft Entra ID Free tenant to configure available identity security capabilities and document enterprise Conditional Access policy designs and test scenarios.

## Project Objectives

- Understand Microsoft Entra ID identity and access management.
- Configure and validate available MFA security capabilities.
- Design enterprise Conditional Access policies.
- Apply Zero Trust principles to cloud identity security.
- Document policy conditions, exclusions, and access requirements.
- Develop test scenarios for validating identity security controls.

## Environment

| Component | Configuration |
|---|---|
| Identity platform | Microsoft Entra ID |
| License | Entra ID Free |
| Pilot group | IAM-Conditional-Access-Pilot |
| Test user | Alex Morgan |
| MFA method | Microsoft Authenticator |
| MFA device | iPhone |
| Security Defaults | Enabled |
| Custom Conditional Access | Not available under current license |

## Implemented Configuration

- Created a Microsoft Entra ID pilot security group.
- Created test user Alex Morgan.
- Added Alex Morgan to the pilot group.
- Registered Microsoft Authenticator as an authentication method.
- Verified that Security Defaults are enabled.

## Conditional Access Policy Design

The project documents enterprise policy designs, including:

1. Require MFA for all users.
2. Require MFA for administrative roles.
3. Block legacy authentication.
4. Restrict access based on device compliance.
5. Define emergency access account exclusions.

**Licensing note:** Custom Conditional Access policy enforcement requires Microsoft Entra ID P1 or higher. These policies are documented with simulated test scenarios and are not actively enforced in this Entra ID Free tenant.

## Project Structure

```text
entra-conditional-access-framework/
├── docs/
│   ├── architecture.md
│   ├── implementation-guide.md
│   └── licensing-and-project-scope.md
├── policies/
│   ├── 01-require-mfa-all-users.md
│   ├── 02-require-mfa-admins.md
│   ├── 03-block-legacy-authentication.md
│   ├── 04-require-compliant-device.md
│   └── 05-emergency-access-accounts.md
├── reports/
│   └── implementation-status.md
├── screenshots/
├── test-scenarios/
│   ├── 01-mfa-enforcement-tests.md
│   ├── 02-admin-mfa-tests.md
│   ├── 03-legacy-authentication-tests.md
│   ├── 04-compliant-device-tests.md
│   ├── 05-emergency-access-tests.md
│   └── 06-pilot-group-mfa-validation.md
└── README.md
```
