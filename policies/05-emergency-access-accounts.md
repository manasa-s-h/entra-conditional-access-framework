# Policy 05: Emergency Access Accounts

## 1. Purpose

This policy defines security requirements for emergency access accounts, commonly known as break-glass accounts. These accounts provide a controlled recovery method when normal administrative access is unavailable.

The objective is to maintain emergency access while reducing the risk of unauthorized use.

## 2. Scope

This policy applies to:

- Microsoft Entra ID emergency administrator accounts.
- Privileged identity administrators.
- Identity and Access Management personnel responsible for emergency access.

## 3. Policy Requirements

The enterprise design recommends:

- Maintain at least two independent emergency access accounts.
- Use cloud-only accounts that do not depend on on-premises identity infrastructure.
- Assign only the privileged roles necessary for emergency recovery.
- Do not use emergency accounts for routine administrative activities.
- Protect credentials using approved secure storage procedures.
- Establish documented ownership and recovery procedures.

## 4. Conditional Access Exclusions

Emergency access accounts should be carefully excluded from applicable custom Conditional Access policies when necessary to preserve emergency access.

Important safeguards:

- Exclusions must be limited to designated emergency accounts.
- Exclusions must be approved and documented.
- Excluded accounts must not be used for routine administration.
- Compensating security controls must be implemented.
- Exclusions must be reviewed regularly.

These exclusions apply to proposed custom Conditional Access policies. They do not mean that emergency accounts automatically bypass Security Defaults.

## 5. Credential Protection

Recommended controls include:

- Store credentials in an approved enterprise password vault or equivalent secure mechanism.
- Restrict credential access to authorized personnel.
- Use strong, unique credentials.
- Maintain a documented credential recovery process.
- Review credential access and rotation procedures periodically.

## 6. Monitoring and Alerting

Emergency account activity should receive enhanced monitoring.

Recommended monitoring includes:

- Alert on every emergency account sign-in.
- Review sign-in location and authentication details.
- Investigate unexpected or unauthorized activity.
- Record the business justification for legitimate emergency use.
- Review audit records after every emergency access event.

## 7. Testing and Review

Emergency access procedures should be tested periodically.

Recommended test scenarios:

1. Verify that authorized personnel can retrieve emergency credentials.
2. Validate that an emergency account can access the required administrative functions.
3. Confirm that emergency sign-in alerts are generated.
4. Verify that access activity is recorded and reviewed.
5. Confirm that recovery procedures remain documented and current.

Testing should be performed in a controlled environment and approved by the security team.

## 8. Lab Implementation Status

This is an enterprise policy design document.

The current Microsoft Entra ID Free lab has not created or configured dedicated emergency access accounts as part of this project.

Custom Conditional Access exclusions have not been deployed or tested because custom Conditional Access enforcement requires Microsoft Entra ID P1 or higher.

Security Defaults remain enabled in the lab. This document does not claim that emergency accounts are excluded from Security Defaults.

## 9. Validation Evidence

The following lab configuration has been verified:

- Microsoft Entra ID Free tenant.
- IAM-Conditional-Access-Pilot security group.
- Alex Morgan test user assigned to the pilot group.
- Microsoft Authenticator registered for the test user.
- Security Defaults enabled.

Emergency account exclusions and monitoring described in this document are proposed enterprise controls, not implemented lab configurations.

## 10. Ownership and Review

**Policy owner:** Identity and Access Management Team

**Review frequency:** Quarterly and after significant identity security changes.

**Approval:** Required before production deployment.
