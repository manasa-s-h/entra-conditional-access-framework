# Test Scenario 06: Pilot Group and MFA Baseline Validation

## 1. Objective

Validate the actual Microsoft Entra ID pilot configuration used to support the Conditional Access framework design.

This scenario verifies the pilot group, test user, registered authentication method, and tenant Security Defaults setting. It does not claim that custom Conditional Access policies are deployed or enforced.

## 2. Test Environment

| Component | Configuration |
|---|---|
| Identity platform | Microsoft Entra ID |
| License | Entra ID Free |
| Pilot group | IAM-Conditional-Access-Pilot |
| Test user | Alex Morgan |
| Authentication method | Microsoft Authenticator |
| Device | iPhone |
| Security Defaults | Enabled |
| Custom Conditional Access | Not available under current license |

## 3. Validation Test Cases

| Test ID | Validation | Expected Result | Lab Status |
|---|---|---|---|
| PIL-001 | Locate the pilot security group | Group exists as a cloud security group with assigned membership | Verified |
| PIL-002 | Inspect pilot group membership | Alex Morgan is a direct member | Verified |
| PIL-003 | Inspect the test user account | Alex Morgan account is enabled | Verified |
| PIL-004 | Inspect authentication methods | Microsoft Authenticator is registered | Verified |
| PIL-005 | Inspect tenant Security Defaults | Security Defaults is enabled | Verified |
| PIL-006 | Check Conditional Access licensing | Custom Conditional Access enforcement is unavailable under the current license | Confirmed |

## 4. Observed Lab Results

The following configuration was verified in the Entra admin center:

- The IAM-Conditional-Access-Pilot security group exists.
- Alex Morgan is a direct member of the pilot group.
- Alex Morgan's account is enabled.
- Microsoft Authenticator is registered on an iPhone.
- Security Defaults is enabled for the tenant.
- No custom Conditional Access policy is deployed or enforced in this lab.

## 5. Important Validation Boundaries

- Registering Microsoft Authenticator confirms that an authentication method is available; it does not prove that a specific MFA challenge was triggered during sign-in.
- Pilot group membership alone does not enforce a Conditional Access policy.
- Security Defaults is a tenant-level security baseline and is separate from custom Conditional Access policies.
- Custom Conditional Access policy enforcement requires an eligible license, such as Microsoft Entra ID P1.
- The policy scenarios elsewhere in this repository are documented designs, not active policies in this tenant.

## 6. Evidence to Capture

When collecting portfolio evidence, use genuine screenshots from the Entra admin center:

1. Pilot group overview and membership.
2. Alex Morgan's account status.
3. Alex Morgan's registered authentication methods.
4. Tenant Security Defaults configuration.
5. Tenant licensing information, if available.

Do not include passwords, authentication codes, access tokens, or other secrets in screenshots.

## 7. Conclusion

The pilot identity configuration and tenant security baseline were verified. These results provide a foundation for documenting and evaluating enterprise Conditional Access policy designs without misrepresenting unavailable licensing features as implemented controls.
