# Policy 01: Require MFA for All Users

## 1. Policy Overview

**Policy name:** CA001 - Require MFA for All Users

**Objective:** Require multifactor authentication for users accessing organizational cloud resources.

**Security principle:** Zero Trust - verify explicitly.

**Policy status:** Proposed enterprise policy design. Not enforced in the current Entra ID Free tenant.

## 2. Scope

- Include: All workforce users.
- Exclude: Designated emergency access accounts.
- Pilot group: IAM-Conditional-Access-Pilot.
- Test identity: Alex Morgan.

## 3. Conditions

| Condition | Configuration |
|---|---|
| Users | All users |
| Target resources | All cloud applications |
| Locations | Any location |
| Device platforms | All platforms |
| Client apps | All supported client types |

## 4. Access Controls

**Grant control:**
- Require multifactor authentication.
- Deny access if the required authentication control cannot be satisfied.

**Session controls:**
- Follow organizational sign-in frequency and session management requirements.
- Review session settings against business and security requirements.

## 5. Emergency Access Exclusion

Emergency access accounts must be excluded from this policy to reduce the risk of accidental tenant lockout.

These accounts should:
- Be cloud-only accounts.
- Use strong, independently protected authentication credentials.
- Have tightly controlled and monitored access.
- Be tested periodically.

Exclusions must be documented, approved, and monitored.

## 6. Deployment Plan

1. Review policy scope and exclusions.
2. Validate the pilot group and test identities.
3. Deploy in report-only mode where licensing supports it.
4. Review sign-in logs and policy impact.
5. Resolve unexpected access failures.
6. Obtain approval before enabling enforcement.
7. Monitor policy results after deployment.

## 7. Test Scenarios

| Test ID | Scenario | Expected Result |
|---|---|---|
| MFA-001 | User signs in without completing MFA | Access blocked |
| MFA-002 | User completes MFA successfully | Access granted |
| MFA-003 | Emergency access account signs in | Excluded from this policy |
| MFA-004 | User cannot satisfy MFA requirement | Access blocked |

## 8. Licensing and Lab Limitations

Custom Conditional Access policies require Microsoft Entra ID P1 or higher.

This project uses an Entra ID Free tenant. Therefore, this policy is a documented enterprise design and is not actively enforced as a custom Conditional Access policy.

Security Defaults are enabled in the lab and provide Microsoft's baseline identity security protections. They are separate from this proposed custom policy.

## 9. Validation Evidence

The following lab configuration has been verified:

- Microsoft Entra ID Free tenant.
- IAM-Conditional-Access-Pilot security group.
- Alex Morgan test user assigned to the pilot group.
- Microsoft Authenticator registered for the test user.
- Security Defaults enabled.

Custom Conditional Access enforcement has not been tested in this tenant.

## 10. Review

**Policy owner:** Identity and Access Management Team

**Review frequency:** Quarterly or after significant identity security changes.

**Approval:** Required before production deployment.
