# Test Scenario 04: Compliant Device Requirement

## 1. Objective

Validate the expected behavior of a proposed Conditional Access policy requiring users to access protected enterprise resources from compliant devices.

## 2. Test Environment

- Identity platform: Microsoft Entra ID
- Tenant license: Entra ID Free
- Test user: Alex Morgan
- Pilot group: IAM-Conditional-Access-Pilot
- Security Defaults: Enabled
- Device management and compliance: Not configured or verified in this lab
- Custom Conditional Access: Not available under the current license

## 3. Test Cases

| Test ID | Scenario | Expected Result |
|---|---|---|
| DEV-001 | User signs in from a compliant managed device | Access is allowed, subject to other access controls |
| DEV-002 | User signs in from a noncompliant device | Proposed policy blocks access |
| DEV-003 | User signs in from an unmanaged device | Proposed policy blocks access if unmanaged devices cannot meet the compliance requirement |
| DEV-004 | Device compliance status is unknown or stale | Access is denied or remediation is required according to policy |
| DEV-005 | Device becomes compliant after remediation | Access may be allowed after compliance status is refreshed and evaluated |

## 4. Execution Status

These are documented test scenarios for a proposed enterprise Conditional Access policy.

The scenarios have not been executed against an enforced custom Conditional Access policy because the lab uses Microsoft Entra ID Free.

Device compliance enforcement has not been configured or verified in this lab.

## 5. Licensing and Configuration Limitations

- Custom Conditional Access enforcement requires Microsoft Entra ID P1 or higher.
- Device compliance evaluation typically requires Microsoft Intune or another supported device-management integration.
- The expected results describe the proposed enterprise policy behavior, not verified results from this tenant.

## 6. Evidence to Capture

For a future licensed implementation, capture:

- Device compliance status in the device management portal.
- Conditional Access policy configuration.
- Sign-in logs showing the device and access evaluation.
- Access denied or allowed results for each test case.

Do not represent simulated results as actual enforcement evidence.

## 7. Acceptance Criteria

The proposed policy design is considered complete when:

- Compliant and noncompliant device behavior is documented.
- Unmanaged and unknown device scenarios are addressed.
- Remediation behavior is defined.
- Licensing and implementation dependencies are documented.
- Evidence requirements are identified.
