# Test Scenario 05: Emergency Access Accounts

## 1. Objective

Validate the proposed emergency access account design to ensure administrators can recover access during identity service outages or other critical authentication incidents.

## 2. Test Environment

- Identity platform: Microsoft Entra ID
- Tenant license: Entra ID Free
- Security Defaults: Enabled
- Emergency access accounts: Not created in this lab
- Custom Conditional Access: Not available under the current license
- Test type: Documented enterprise design scenario

## 3. Test Cases

| Test ID | Scenario | Expected Result |
|---|---|---|
| EMG-001 | An emergency access account signs in during a normal operating condition | Sign-in is monitored and recorded |
| EMG-002 | A primary administrator cannot access the tenant | An authorized emergency account can provide recovery access |
| EMG-003 | An emergency account is used unexpectedly | A security alert is generated and investigated |
| EMG-004 | Emergency account credentials are rotated during a scheduled review | Updated credentials are securely stored and verified |
| EMG-005 | An emergency account is no longer required or is suspected to be compromised | Security procedures are followed to secure or replace the account |

## 4. Execution Status

These test cases document a proposed enterprise emergency access process.

Emergency access accounts have not been created or tested in this lab. The expected results are design expectations, not observed test results.

## 5. Security Requirements

- Maintain at least two separately controlled emergency access accounts in an enterprise implementation.
- Protect credentials using approved secure storage procedures.
- Monitor and alert on every emergency account sign-in.
- Restrict account use to authorized emergency situations.
- Review account access and credentials regularly.
- Document ownership and incident response procedures.

## 6. Licensing and Configuration Limitations

- Custom Conditional Access exclusions require an appropriate Entra ID license.
- Emergency access account design must account for the tenant's actual authentication and security configuration.
- Excluding an account from a proposed custom policy does not automatically bypass Security Defaults.
- This lab does not implement or validate emergency access exclusions.

## 7. Evidence to Capture

For a future enterprise implementation, collect:

- Emergency account inventory and ownership records.
- Account authentication configuration.
- Sign-in logs and monitoring alerts.
- Credential review and rotation records.
- Incident or recovery exercise results.

Do not include passwords, secrets, or authentication codes in project evidence.

## 8. Acceptance Criteria

The proposed design is considered complete when:

- Emergency account ownership is documented.
- Recovery access procedures are defined.
- Monitoring and alerting requirements are documented.
- Credential protection and review procedures are established.
- Licensing and configuration limitations are clearly identified.
