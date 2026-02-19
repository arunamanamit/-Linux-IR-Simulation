# Log Analysis

## Objective
Analyze SSH authentication logs to identify suspicious login attempts.

## Observations

- Total failed login attempts: 6
- Repeated attempts observed from:
    - 192.168.1.15 (4 attempts)
    - 10.0.0.8 (2 attempts)
- Targeted accounts: root, admin
- One successful login from 192.168.1.20 (legitimate user).

## Interpretation

Repeated failed login attempts from the same IP addresses indicate possible brute-force activity.

Targeting of privileged accounts (root, admin) increases severity.

Conclusion:
Suspicious SSH login activity detected.
