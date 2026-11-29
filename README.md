# Linux Security Monitoring Lab

## Project Overview
This project demonstrates beginner-level Linux security monitoring and investigation using Kali Linux.

The practical work focuses on SSH authentication log analysis and manual File Integrity Monitoring (FIM) using SHA-256 checksums.

## Environment
- Operating System: Kali Linux
- Log Management: systemd journal (`journalctl`)
- Log Filtering: `grep`
- File Integrity: `sha256sum`
- SSH Service: OpenSSH

## Project Tasks

### 1. SSH Service Monitoring
- Started and verified the OpenSSH service.
- Inspected SSH service logs using `journalctl`.
- Monitored SSH activity in real time.

### 2. SSH Authentication Investigation
- Generated a controlled invalid username login attempt.
- Identified the invalid username: `invaliduser`.
- Observed source IP: `127.0.0.1`.
- Filtered authentication-related log entries using `grep`.
- Checked for successful authentication entries.

### 3. Manual File Integrity Monitoring
- Created a test file.
- Generated and saved its SHA-256 baseline checksum.
- Modified the test file.
- Used `sha256sum -c` to identify the checksum mismatch.

## Project Structure
linux-security-monitoring-lab/
├── README.md
├── ssh-investigation-report.txt
└── fim/
    ├── baseline.sha256
    ├── fim-report.txt
    └── testfile.txt



## Key Findings
- Successfully identified a controlled invalid SSH username attempt.
- No matching successful SSH authentication entry was found in the searched logs.
- Detected file modification through SHA-256 checksum verification.

## Learning Outcomes
- Linux SSH service monitoring
- Linux authentication log investigation
- Log filtering with grep
- SHA-256 checksum verification
- Basic File Integrity Monitoring concepts

## Limitations
This project uses manual Linux monitoring and investigation techniques. Wazuh SIEM integration, centralized log collection, and automated alerting have not been configured.

## Disclaimer
This project was created for educational purposes in a controlled lab environment. The SSH login attempt was intentionally generated for security monitoring practice.
