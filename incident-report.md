# Incident Response Report

## 1. Preparation
System logging enabled. SSH logs monitored.

## 2. Identification
Detected repeated failed login attempts from external IP addresses.

## 3. Containment
Recommended blocking suspicious IP addresses via firewall.
Suggested temporary disabling of root SSH login.

## 4. Eradication
Review system for compromise.
Reset credentials for targeted accounts.

## 5. Recovery
Ensure system integrity.
Monitor logs for further suspicious activity.

## 6. Lessons Learned
Implement:
- Rate limiting
- Account lockout policies
- Fail2Ban
- Multi-factor authentication
