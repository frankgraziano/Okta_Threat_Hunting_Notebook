# Okta Threat Hunting Queries Analysis

**Source Notebook:** [PUBLIC]_Okta_Guardians_of_Identity_v1_0_2025.ipynb
**Number of Queries:** 25

## Executive Summary

This document provides a high-level analysis of the Okta threat hunting queries contained in the notebook.
The notebook contains 25 distinct threat hunting queries designed to detect various security threats and anomalies in Okta audit logs.

## Query Categories

The queries are organized into the following threat detection categories:

1. **Administrative Actions** - Detecting privilege changes and API token manipulation
2. **Authentication Policy** - Monitoring policy downgrades and manipulations
3. **Multi-Factor Authentication (MFA)** - Tracking MFA bypasses, failures, and fatigue attacks
4. **Session Security** - Identifying session hijacking and impersonation attempts
5. **Password Security** - Detecting password sprays and unauthorized resets
6. **Threat Intelligence** - Leveraging Okta's ThreatInsight and proxy detection

---

## Detailed Query Analysis

### 1. Okta Admin Privileges Revoked

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Detects when administrative privileges are removed from users or groups, which could indicate an insider threat or compromised admin account attempting to cover tracks.

---

### 2. Okta API Token Manipulation

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Identifies creation or modification of API tokens, which could be used to establish persistence or exfiltrate data programmatically.

---

### 3. Okta Application Password Reveal Events

**Query Characteristics:**
- **Complexity Level:** Simple
- **Reference:** [hunt_app_password_reveal.yml](https://github.com/okta/customer-detections/blob/master/hunts/hunt_app_password_reveal.yml)

**Detection Use Case:**
Monitors for events where application passwords are revealed, potentially indicating credential harvesting attempts.

---

### 4. Okta Auth Policy Downgrade

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Detects modifications that weaken authentication policies, such as removing MFA requirements or reducing security controls.

---

### 5. Okta Auth Policy Manipulation

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Tracks deletion, deactivation, or modification of authentication policies that could create security gaps.

---

### 6. Okta Auth Policy Deny Events

**Query Characteristics:**
- **Complexity Level:** Simple
- **Reference:** [hunt_authentication_policy_denies.yml](https://github.com/okta/customer-detections/blob/master/hunts/hunt_authentication_policy_denies.yml)

**Detection Use Case:**
Identifies authentication attempts that are denied by policy, indicating potential unauthorized access attempts.

---

### 7. Okta Failed Okta Verify Number Challenge Events

**Query Characteristics:**
- **Complexity Level:** Simple
- **Reference:** [hunt_failed_number_challenge.yml](https://github.com/okta/customer-detections/blob/master/hunts/hunt_failed_number_challenge.yml)

**Detection Use Case:**
Detects failed number challenge attempts in Okta Verify, which could indicate MFA bypass attempts.

---

### 8. Okta Failed Identity Verification Events

**Query Characteristics:**
- **Complexity Level:** Complex
- **Aggregation Methods:** Group by: actor_alternateid
- **Reference:** [hunt_failed_identity_verification.yml](https://github.com/okta/customer-detections/blob/master/hunts/hunt_failed_identity_verification.yml)

**Detection Use Case:**
Monitors failed identity verification events that may indicate account takeover attempts.

---

### 9. Okta MFA Abandonment Events

**Query Characteristics:**
- **Complexity Level:** Simple
- **Reference:** [hunt_mfa_abandonment.yml](https://github.com/okta/customer-detections/blob/master/hunts/hunt_mfa_abandonment.yml)

**Detection Use Case:**
Tracks MFA challenges that are abandoned, potentially indicating user fatigue or automated attack tools.

---

### 10. Okta MFA Disabled/Bypassed Events

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Critical detection for MFA being disabled or bypassed, which significantly weakens account security.

---

### 11. Okta MFA Push Notifications Fatigue

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Identifies patterns of repeated MFA push notifications that could indicate fatigue attacks.

---

### 12. Okta MFA Rejected Push Events

**Query Characteristics:**
- **Complexity Level:** Simple
- **Reference:** [hunt_rejected_MFA_pushes.yml](https://github.com/okta/customer-detections/blob/master/hunts/hunt_rejected_MFA_pushes.yml)

**Detection Use Case:**
Monitors rejected MFA push notifications that users did not initiate, indicating potential compromise.

---

### 13. Okta Password Reset/Updated Events

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Tracks password changes and resets that could indicate account takeover or insider threats.

---

### 14. Okta Password Spray Events

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Detects distributed password spray attacks across multiple accounts.

---

### 15. Okta Phishing Detection with FastPass

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Leverages FastPass telemetry to identify potential phishing attempts.

---

### 16. Okta Rate-Limit Related Events

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Monitors rate limit events that could indicate automated attacks or API abuse.

---

### 17. Okta Session Hijacking - Multiple Countries

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Detects sessions being used from multiple geographic locations, indicating potential hijacking.

---

### 18. Okta Session Hijacking - Multiple Source IP per Session

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Identifies sessions with multiple source IPs, a strong indicator of session theft.

---

### 19. Okta Session Hijacking - Multiple User-Agents per Session

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Tracks sessions with changing user agents, suggesting session token reuse.

---

### 20. Okta Session Impersonation

**Query Characteristics:**
- **Complexity Level:** Complex
- **Aggregation Methods:** Group by: eventtype

**Detection Use Case:**
Detects administrative impersonation events that could be abused for privilege escalation.

---

### 21. Okta Sign-in Attempts from Proxies

**Query Characteristics:**
- **Complexity Level:** Complex
- **Aggregation Methods:** Group by: actor_alternateid
- **Reference:** [hunt_sign_in_attempts_from_proxies.yml](https://github.com/okta/customer-detections/blob/master/hunts/hunt_sign_in_attempts_from_proxies.yml)

**Detection Use Case:**
Identifies authentication attempts from known proxy services, VPNs, or Tor exit nodes.

---

### 22. Okta Suspicious Activity Events
#TODO - mimic this logic

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Broad detection for various suspicious activities flagged by Okta.

---

### 23. Okta Suspicious Tenant Takeover

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Complex detection logic for identifying potential tenant-wide compromise.

---

### 24. Okta ThreatInsight Alerts

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Leverages Okta's built-in threat intelligence to identify known malicious activities.

---

### 25. Okta User Account Hijack

**Query Characteristics:**
- **Complexity Level:** Simple

**Detection Use Case:**
Comprehensive detection for various indicators of account compromise.

---

## Summary Statistics

- **Total Queries:** 25
- **Simple Queries:** 22
- **Complex Queries (with aggregation/time windows):** 3
- **Total Event Types Monitored:** 0
- **Queries with GitHub References:** 7

## Key Insights

1. **Comprehensive Coverage:** The notebook provides extensive coverage of Okta security events, from authentication anomalies to administrative actions.

2. **Multi-layered Detection:** Queries range from simple event filtering to complex aggregations with time-based analysis.

3. **Session Security Focus:** Multiple queries specifically target session hijacking scenarios using different detection methods (IP, User-Agent, Geographic).

4. **MFA Security Emphasis:** Strong focus on MFA-related threats including bypass attempts, fatigue attacks, and policy manipulations.

5. **Integration with Okta Features:** Leverages native Okta capabilities like ThreatInsight and FastPass for enhanced detection.

## Recommendations for Implementation

1. **Prioritize High-Risk Queries:** Start with MFA bypass, admin privilege, and session hijacking detections.

2. **Tune Thresholds:** Adjust detection thresholds based on your organization's baseline activity.

3. **Enable Correlation:** Combine multiple queries to create higher-fidelity alerts through correlation rules.

4. **Regular Review:** Periodically review and update queries based on emerging threats and false positive rates.

5. **Integration Planning:** Consider integrating these queries with your SIEM or SOAR platform for automated response.

## Data Requirements

The queries operate on Okta System Log data with the following key fields:
- `eventType`: The type of Okta event
- `outcome.result`: The result of the action (SUCCESS, FAILURE, etc.)
- `outcome.reason`: Detailed reason for the outcome
- `actor.alternateId`: User identifier
- `client.ipAddress`: Source IP address
- `client.geographicalContext`: Geographic information
- `client.userAgent`: Browser/client information
- `published`: Timestamp of the event
- `dtHash`: Device token hash
- Various push notification and MFA-specific fields

---

*This analysis provides a foundation for implementing comprehensive Okta threat detection. Each query should be tested and tuned in your specific environment before production deployment.*
