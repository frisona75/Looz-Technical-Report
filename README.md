# Looz Web Server Vulnerability Report

This repository documents the discovery and analysis of security vulnerabilities found on the `wp.looz.com` web server. The investigation was conducted as part of a cybersecurity assignment focused on real-world threat identification and mitigation.

## 🔍 Summary of Findings

Two critical vulnerabilities were identified:

1. **Hardcoded Password in HTML Source**
   - A plaintext password was exposed in the source code of a public-facing HTML page.
   - This represents a severe information disclosure risk and violates secure coding practices.

2. **Weak Admin Credentials**
   - The WordPress admin account used a weak, easily crackable password.
   - This enabled unauthorized access to the admin dashboard via brute-force techniques.

## 🛠️ Remediation Steps

- Edited the `/etc/hosts` file to resolve `wp.looz.com` to `192.168.0.21` for local testing.
- Accessed the vulnerable page and extracted the exposed credentials.
- Found another admin user.
- Brute-forced the weak password using Hydra
- Documented all findings, screenshots, and recommendations in the technical report.

## 🎯 Learning Outcomes

This project demonstrates:

- Vulnerability identification through source code inspection
- Password strength evaluation and brute-force simulation
- Hands-on remediation and documentation for portfolio presentation

## 📌 Notes

This report is intended for educational purposes and ethical cybersecurity training. All testing was conducted in a controlled lab environment.

