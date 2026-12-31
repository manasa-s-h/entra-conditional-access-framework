# Microsoft Entra ID Conditional Access Framework — Licensing and Project Scope

## 1. Purpose

This document defines the licensing boundaries, implementation scope, and verified configuration of the Microsoft Entra ID Conditional Access Framework lab.

It distinguishes between controls configured in the current lab and enterprise Conditional Access policies documented as proposed designs.

## 2. Current Tenant and Licensing

The lab uses a Microsoft Entra ID Free tenant.

| Component | Current Status |
|---|---|
| Identity platform | Microsoft Entra ID |
| Tenant license | Entra ID Free |
| Security Defaults | Enabled |
| Pilot security group | Created |
| Test user | Alex Morgan |
| Microsoft Authenticator | Registered on iPhone |
| Custom Conditional Access policies | Not deployed |

The project was developed using the available free tenant capabilities. No paid subscription or credit card was required to create and review the project documentation.

## 3. Implemented and Verified Configuration

The following configurations were completed and verified in the tenant:

- Created the IAM-Conditional-Access-Pilot security group.
- Created the Alex Morgan test account.
- Added Alex Morgan to the pilot group.
- Confirmed that the test account is enabled.
- Registered Microsoft Authenticator on an iPhone as an authentication method.
- Confirmed that Security Defaults are enabled.

Registration of an authentication method does not, by itself, prove that a specific MFA challenge or Conditional Access policy was executed.

## 4. Licensing Boundaries

Microsoft Entra ID licensing determines which identity security capabilities can be configured and enforced.

### Entra ID Free

The current lab uses Entra ID Free and has Security Defaults enabled.

Security Defaults provide baseline identity protection, including MFA registration and enforcement requirements for supported scenarios.

The Free tenant does not provide the custom Conditional Access policy capabilities needed to deploy the enterprise policies documented in this repository.

### Microsoft Entra ID P1

Microsoft Entra ID P1 generally provides the licensing required for custom Conditional Access policies.

A production deployment using P1 or an eligible equivalent license can implement policies such as:

- Requiring MFA for selected users or groups.
- Requiring stronger authentication for administrative roles.
- Blocking legacy authentication.
- Requiring compliant or hybrid joined devices.
- Applying policy exclusions for emergency access accounts.

Actual policy availability and prerequisites should be confirmed against Microsoft's current licensing documentation before deployment.

### Microsoft Entra ID P2

Microsoft Entra ID P2 includes advanced identity protection capabilities.

Risk-based Conditional Access using Microsoft Entra ID Protection risk signals requires the appropriate P2 licensing.

Risk-based policy enforcement is outside the implemented scope of this Free tenant lab.

## 5. Proposed Enterprise Policy Designs

The repository documents the following proposed policies:

| Policy | Purpose | Current Lab Status |
|---|---|---|
| Require MFA for all users | Strengthen authentication | Documented, not deployed |
| Require MFA for administrators | Protect privileged identities | Documented, not deployed |
| Block legacy authentication | Reduce exposure from older authentication protocols | Documented, not deployed |
| Require compliant devices | Restrict access to managed devices | Documented, not deployed |
| Emergency access account exclusions | Preserve controlled recovery access | Documented, not deployed |

These policies are design artifacts. They must not be interpreted as active enforcement in the current tenant.

## 6. Testing Scope

The repository contains six test scenario documents.

- Test Scenarios 01–05 describe planned validation cases for the proposed enterprise policies.
- Test Scenario 06 records baseline configuration checks performed against the current tenant.

The baseline checks cover the pilot group, its test user, account status, registered authentication method, and Security Defaults.

The planned policy tests have not been executed as live custom Conditional Access tests in this Free tenant.

Features such as Conditional Access Report-only mode and policy evaluation depend on the appropriate Conditional Access licensing. They are not claimed as available or tested in this lab.

## 7. Out-of-Scope Items

The following capabilities are not implemented in the current lab:

- Custom Conditional Access policy enforcement.
- Device compliance enforcement through Conditional Access.
- Risk-based Conditional Access enforcement.
- Creation of dedicated emergency access accounts.
- Custom Conditional Access legacy authentication blocking.
- Production monitoring and alerting integrations.

These items are included as enterprise design or future implementation considerations where appropriate.

## 8. Future Implementation Path

A future licensed test environment could extend this project by:

1. Assigning the appropriate Microsoft Entra licenses.
2. Reviewing emergency access requirements and preparing recovery accounts.
3. Deploying policies in a controlled pilot group.
4. Using Report-only mode where supported and licensed.
5. Validating sign-in behavior and reviewing sign-in logs.
6. Expanding policy scope after successful testing.
7. Documenting deployment evidence, exceptions, and rollback procedures.

Any production rollout should follow the organization's change management and security approval processes.

## 9. Project Scope Statement

This project demonstrates practical Microsoft Entra ID administration, MFA configuration, security baseline validation, Conditional Access architecture, policy design, and test planning.

It intentionally separates verified tenant configuration from proposed enterprise controls to ensure that the project's implementation claims accurately reflect the capabilities available under the current license.

## 10. Conclusion

The lab establishes a verified Microsoft Entra ID Free baseline and provides a documented framework for extending identity security with licensed Conditional Access capabilities.

The project demonstrates both hands-on identity administration and the ability to design enterprise IAM security controls while respecting licensing and implementation boundaries.
