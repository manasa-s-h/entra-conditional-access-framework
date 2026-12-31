# Test Scenario 01: MFA Enforcement

## 1. Objective

Validate the expected behavior of multifactor authentication (MFA) for standard users accessing enterprise cloud resources.

## 2. Test Environment

- Identity platform: Microsoft Entra ID
- Tenant license: Entra ID Free
- Test user: Alex Morgan
- Pilot group: IAM-Conditional-Access-Pilot
- Registered authentication method: Microsoft Authenticator
- Security Defaults: Enabled

## 3. Test Cases

| Test ID | Scenario | Expected Result |
|---|---|---|
| MFA-001 | User signs in with valid credentials and completes MFA when prompted | Authentication succeeds |
| MFA-002 | User cannot complete the required MFA challenge | Authentication is interrupted or denied |
| MFA-003 | User accesses an application after successful MFA | Access proceeds subject to other security controls |
| MFA-004 | User attempts authentication without a registered MFA method | User may be required to register an authentication method |
| MFA-005 | User attempts to bypass MFA using an unsupported authentication method | Authentication is not treated as satisfying the required MFA challenge |

## 4. Execution Status

These are test cases for the enterprise MFA policy design.

The lab has verified that Security Defaults are enabled and Microsoft Authenticator is registered for Alex Morgan.

The individual outcomes above have not yet been independently executed and verified. They must not be reported as completed test results.

## 5. Licensing Limitation

The proposed custom Conditional Access MFA policy cannot be deployed in the current Entra ID Free tenant.

Security Defaults provide baseline MFA protections but are separate from the proposed custom Conditional Access policy.

## 6. Evidence to Capture

For future validation, collect:

- Entra ID sign-in logs.
- Authentication requirement details.
- Authentication method details.
- Relevant error or failure information.
- Test date and execution result.

## 7. Acceptance Criteria

The test is considered successful when the observed authentication behavior matches the expected result and supporting evidence is recorded.
