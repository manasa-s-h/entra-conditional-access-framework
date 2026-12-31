# Policy 02: Require MFA for Administrative Roles

## 1. Policy Overview

**Policy name:** CA002 - Require MFA for Administrative Roles

**Objective:** Require multifactor authentication for users assigned privileged administrative roles.

**Security principle:** Zero Trust - use least privilege and verify explicitly.

**Policy status:** Proposed enterprise policy design. Not enforced in the current Entra ID Free tenant.

## 2. Scope

- Include: Users assigned Microsoft Entra administrative roles.
- Include administrative roles such as Global Administrator, Privileged Role Administrator, Security Administrator, and User Administrator.
- Exclude: Designated emergency access accounts.
- Pilot group: IAM-Conditional-Access-Pilot.
- Test identity: Alex Morgan.

## 3. Conditions

| Condition | Configuration |
|---|---|
| Users | Selected administrative roles |
| Target resources | All cloud applications |
| Locations | Any location |
| Device platforms | All platforms |
| Client apps | All supported client types |

## 4. Access Controls

**Grant controls:**

- Require multifactor authentication.
- Deny access if the required authentication control cannot be satisfied.
- Require administrators to use an approved authentication method.

**Session controls:**

- Apply appropriate sign-in frequency.
- Review privileged session activity.
- Require reauthentication according to organizational security requirements.

## 5. Emergency Access Exclusion

Designated emergency access accounts must be excluded to reduce the risk of accidental tenant lockout.

These accounts should:

- Be cloud-only accounts.
- Be assigned only for emergency recovery purposes.
- Use strong, independently protected credentials.
- Be monitored and tested periodically.
- Have their use investigated and documented.

## 6. Deployment Plan

1. Identify all privileged administrative roles.
2. Review administrative account assignments.
3. Confirm emergency access exclusions.
4. Validate the policy with designated pilot administrators.
5. Deploy in report-only mode where licensing supports it.
6. Review sign-in logs and policy impact.
7. Obtain security approval before enforcement.
8. Monitor administrative sign-ins after deployment.

## 7. Test Scenarios

| Test ID | Scenario | Expected Result |
|---|---|---|
| ADM-001 | Administrator signs in without MFA | Access blocked |
| ADM-002 | Administrator completes MFA | Access granted |
| ADM-003 | Emergency access account signs in | Excluded from this policy |
| ADM-004 | Administrator cannot satisfy MFA | Access blocked |
| ADM-005 | Non-administrative user signs in | This policy does not apply |

## 8. Security Considerations

- Review privileged role assignments regularly.
- Apply least privilege through role-based access control.
- Monitor administrative sign-in activity.
- Investigate unexpected authentication failures.
- Review emergency access accounts separately.
- Consider phishing-resistant authentication methods for privileged users.

## 9. Licensing and Lab Limitations

Custom Conditional Access policies require Microsoft Entra ID P1 or higher.

This project uses an Entra ID Free tenant. Therefore, this policy is a documented enterprise design and is not actively enforced as a custom Conditional Access policy.

Security Defaults are enabled in the lab. They provide baseline identity security protections but do not represent enforcement of this specific custom policy.

## 10. Validation Evidence

The following lab configuration has been verified:

- Microsoft Entra ID Free tenant.
- IAM-Conditional-Access-Pilot security group.
- Alex Morgan test user assigned to the pilot group.
- Microsoft Authenticator registered for the test user.
- Security Defaults enabled.

Custom administrative Conditional Access enforcement has not been tested in this tenant.

## 11. Review

**Policy owner:** Identity and Access Management Team

**Review frequency:** Quarterly or after significant privileged access changes.

**Approval:** Required before production deployment.
