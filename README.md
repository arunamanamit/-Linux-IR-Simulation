# Linux Log Analysis & Incident Response Simulation

## Overview

This project simulates SSH brute-force activity and demonstrates log analysis using Linux command-line tools.

The goal was to practice threat detection, incident classification, and structured response using the Incident Response lifecycle.

---

## Scenario

Simulated SSH authentication logs were analyzed to identify:

- Repeated failed login attempts
- Suspicious IP addresses
- Targeted privileged accounts
- Legitimate successful logins

---

## Tools Used

- grep
- awk
- sort
- uniq
- wc

---

## Key Findings

- 6 total failed login attempts detected
- 192.168.1.15 attempted 4 logins
- 10.0.0.8 attempted 2 logins
- Targeted accounts: root, admin
- One legitimate login detected

---

## Incident Response Lifecycle Applied

1. Preparation
2. Identification
3. Containment
4. Eradication
5. Recovery
6. Lessons Learned

---

## Security Recommendations

- Enable rate limiting
- Disable root SSH login
- Implement Fail2Ban
- Enforce MFA
- Continuous log monitoring

---

## Skills Demonstrated

- Log parsing
- Pattern recognition
- IP analysis
- Command-line proficiency
- Structured incident reporting

---

## Disclaimer

This project uses simulated logs for educational and defensive cybersecurity learning.
