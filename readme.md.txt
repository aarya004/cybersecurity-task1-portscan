# Task 1 – Scan Your Local Network for Open Ports

## 🔍 Objective
To scan my local network using Nmap and identify open ports and potential security risks.

## 🛠 Tools Used
- Nmap (using Zenmap GUI)
- Operating System: Windows 10

## 🖥️ Target IP Address
`192.168.240.1`

## 🧪 Nmap Command Used



## 📋 Scan Results Summary
Here are the open ports found on the target:

| Port     | State | Service         |
|----------|-------|-----------------|
| 135/tcp  | open  | msrpc           |
| 139/tcp  | open  | netbios-ssn     |
| 445/tcp  | open  | microsoft-ds    |
| 902/tcp  | open  | iss-realsecure  |
| 912/tcp  | open  | apex-mesh       |
| 1521/tcp | open  | oracle          |
| 2030/tcp | open  | device2         |
| 3306/tcp | open  | mysql           |

## ⚠️ Security Observations
- SMB ports (135, 139, 445) are often targeted in Windows attacks (e.g., EternalBlue).
- Database ports (1521 for Oracle, 3306 for MySQL) should be firewalled if unused.
- Unknown services like `device2` and `apex-mesh` need further investigation.

## 📚 What I Learned
- How to run a SYN scan using Nmap
- Interpreting port scan results
- Basic network reconnaissance
- How open ports may expose network services

---

**Submitted by**: Aarya Chavan  
**Date**: August 4, 2025  
