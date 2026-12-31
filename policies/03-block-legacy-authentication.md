# Policy 03: Block Legacy Authentication

## 1. Policy Overview

**Policy name:** CA003 - Block Legacy Authentication

**Objective:** Prevent authentication through legacy protocols that do not support modern authentication and may not support strong authentication controls.

**Security principle:** Zero Trust - verify explicitly and reduce insecure access paths.

**Policy status:** Proposed enterprise policy design. Not enforced in the current Entra ID Free tenant.

## 2. Scope

- Include: All workforce users.
- Target resources: All cloud applications.
- Exclude: Designated emergency access accounts only when approved and documented.
- Pilot group: IAM-Conditional-Access-Pilot.
- Test identity: Alex Morgan.

## 3. Authentication Protocols and Client Types

The policy is designed to block legacy authentication methods, including:

- POP3.
- IMAP.
- SMTP AUTH where applicable.
- Exchange ActiveSync using legacy authentication.
- Other clients using authentication protocols that do not support modern authentication.

Modern authentication clients should continue to use supported authentication mechanisms such as OAuth 2.0 and OpenID Connect.

## 4. Conditions

| Condition | Configuration |
|---|---|
| Users | All users |
| Target resources | All cloud applications |
| Client apps | Exchange ActiveSync clients and other legacy authentication clients |
| Locations | Any location |
| Device platforms | All platforms |

## 5. Access Controls

**Grant control:**

- Block access for legacy authentication clients.
- Allow modern authentication clients to proceed subject to applicable security policies.

**Session controls:**

- Review sign-in activity for legacy authentication attempts.
- Monitor repeated authentication failures.
- Investigate unexpected legacy protocol usage.

## 6. Emergency Access Considerations

Emergency access accounts should use supported modern authentication methods wherever possible.

Any exception must:

- Have documented business justification.
- Be approved by the security team.
- Be tightly restricted.
- Be monitored and periodically reviewed.

Emergency access exclusions must not become a general workaround for legacy authentication restrictions.

## 7. Deployment Plan

1. Identify applications and services using legacy authentication.
2. Review sign-in logs to identify legacy protocol usage.
3. Notify application owners about the planned restriction.
4. Confirm that required applications support modern authentication.
5. Test the proposed policy with pilot users.
6. Deploy in report-only mode where licensing supports it.
7. Investigate unexpected application failures.
8. Obtain approval before enforcement.
9. Monitor sign-in logs after deployment.

## 8. Test Scenarios

| Test ID | Scenario | Expected Result |
|---|---|---|
| LEG-001 | User attempts POP3 legacy authentication | Access blocked |
| LEG-002 | User attempts IMAP legacy authentication | Access blocked |
| LEG-003 | User attempts authentication using an unsupported legacy client | Access blocked |
| LEG-004 | User signs in through a supported modern authentication client | Not blocked by this policy |
| LEG-005 | Application owner identifies legacy protocol dependency | Dependency reviewed before enforcement |

## 9. Security Considerations

- Legacy authentication can expose accounts to password-based attacks.
- Applications should be migrated to modern authentication.
- Review service accounts and application dependencies before enforcement.
- Monitor sign-in logs for unexpected legacy authentication activity.
- Avoid broad exclusions that weaken the policy.
- Coordinate changes with application and messaging administrators.

## 10. Licensing and Lab Limitations

Custom Conditional Access policies require Microsoft Entra ID P1 or higher.

This project uses an Entra ID Free tenant. Therefore, this policy is a documented enterprise design and is not actively enforced as a custom Conditional Access policy.

Security Defaults are enabled in the lab. They provide baseline protections against legacy authentication, but this does not mean that the custom policy described here has been deployed or independently tested.

## 11. Validation Evidence

The following lab configuration has been verified:

- Microsoft Entra ID Free tenant.
- IAM-Conditional-Access-Pilot security group.
- Alex Morgan test user assigned to the pilot group.
- Microsoft Authenticator registered for the test user.
- Security Defaults enabled.

Custom Conditional Access enforcement and legacy authentication blocking through this proposed policy have not been tested in this tenant.

## 12. Review

**Policy owner:** Identity and Access Management Team

**Review frequency:** Quarterly or after significant authentication changes.

**Approval:** Required before production deployment.
