# FTP Brute Force Attack Detection Using Wireshark

## Overview
This project demonstrates blue-team network traffic analysis using Wireshark to investigate an FTP brute-force attack.

The objective was to identify:
- attacker IP
- victim IP
- attack behavior
- evidence of compromise
- mitigation recommendations

## Tools Used
- Wireshark
- PCAP sample
- Windows host machine

## Key Findings
- Attacker IP: 192.168.56.1
- Victim IP: 192.168.56.101
- Protocol: FTP / TCP
- Attack Type: Brute Force
- Successful Login: No

## Indicators of Attack
- Repeated failed logins
- Sequential password attempts
- Same username targeted repeatedly
- High request frequency

## Detection Rule
Alert if:
- failed FTP logins > 3
- within 3 seconds
- from same source IP

## Security Recommendations
- SIEM alerting
- IP blocking
- Account lockout
- Replace FTP with SFTP/FTPS
- Rate limiting

## Skills Demonstrated
- Packet analysis
- Threat hunting
- Incident response
- Network security monitoring
- Blue-team analysis