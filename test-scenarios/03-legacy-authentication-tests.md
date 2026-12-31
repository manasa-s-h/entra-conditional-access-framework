# Test Scenario 03: Block Legacy Authentication

## 1. Objective

Validate the expected behavior of an enterprise policy designed to block legacy authentication protocols that do not support modern authentication and MFA requirements.

## 2. Test Environment

- Identity platform: Microsoft Entra ID
- Tenant license: Entra ID Free
- Test user: Alex Morgan
- Pilot group: IAM-Conditional-Access-Pilot
- Security Defaults: Enabled
- Custom Conditional Access: Not available under current license

## 3. Test Cases

| Test ID | Scenario | Expected Result |
|---|---|---|
| LEG-001 | User attempts authentication through a legacy protocol | Authentication is blocked by the proposed policy |
| LEG-002 | User signs in using a modern authentication client | Authentication proceeds subject to other security controls |
| LEG-003 | User attempts legacy authentication with valid credentials | Valid credentials do not bypass the proposed block |
| LEG-004 | Administrator reviews sign-in logs for legacy authentication attempts | Legacy authentication attempts can be identified where sign-in log details are available |
| LEG-005 | User repeatedly attempts legacy authentication | Attempts are recorded for investigation and monitoring |

## 4. Execution Status

These test cases document the expected behavior of the proposed legacy authentication blocking policy.

The lab has verified that Security Defaults are enabled.

The individual test cases have not been independently executed or verified. Custom Conditional Access enforcement has not been deployed in this tenant.

## 5. Licensing Limitation

The proposed custom Conditional Access policy for blocking legacy authentication requires Microsoft Entra ID P1 or higher.

Security Defaults provide baseline protections against legacy authentication, but they are separate from the proposed custom policy.

The test cases above do not establish that the custom policy is active in the lab.

## 6. Evidence to Capture

For future validation, collect:

- Entra ID sign-in logs.
- Client application details.
- Authentication protocol information, where available.
- Sign-in status and failure reason.
- Policy evaluation details, when available.
- Test date and execution result.

## 7. Acceptance Criteria

The test is successful when legacy authentication attempts are blocked as designed, modern authentication remains available subject to other controls, and supporting evidence is recorded.
