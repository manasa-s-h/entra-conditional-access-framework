# Test Scenario 02: Administrative MFA

## 1. Objective

Validate the expected multifactor authentication requirements for privileged administrative accounts accessing enterprise cloud resources.

## 2. Test Environment

- Identity platform: Microsoft Entra ID
- Tenant license: Entra ID Free
- Test user: Alex Morgan
- Pilot group: IAM-Conditional-Access-Pilot
- Registered authentication method: Microsoft Authenticator
- Security Defaults: Enabled
- Custom Conditional Access: Not available under current license

## 3. Test Cases

| Test ID | Scenario | Expected Result |
|---|---|---|
| ADM-001 | Administrator signs in with valid credentials and completes MFA | Authentication succeeds |
| ADM-002 | Administrator cannot complete the MFA challenge | Authentication is interrupted or denied |
| ADM-003 | Administrator signs in without a registered MFA method | Registration or another supported verification step may be required |
| ADM-004 | Non-administrative user attempts to access an administrative resource | Access is evaluated against assigned permissions and other security controls |
| ADM-005 | Administrator signs in from an unfamiliar location | Additional verification may be required depending on configured security controls |

## 4. Execution Status

These test cases document the expected behavior of the proposed administrative MFA policy.

The lab has verified that Security Defaults are enabled and Microsoft Authenticator is registered for Alex Morgan.

The individual administrative MFA outcomes have not been independently executed or verified.

## 5. Licensing Limitation

Custom Conditional Access policies targeting administrative roles require Microsoft Entra ID P1 or higher.

The current Entra ID Free tenant does not support deployment of the proposed custom administrative MFA policy.

Security Defaults provide baseline protections but are separate from this custom policy design.

## 6. Evidence to Capture

For future validation, collect:

- Administrative sign-in logs.
- Authentication requirement details.
- Authentication method details.
- User role assignments.
- Relevant authentication failure information.
- Test date and execution result.

## 7. Acceptance Criteria

The test is successful when observed administrative authentication behavior matches the expected result and supporting evidence is recorded.
