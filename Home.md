# Again Tool Wiki

## Overview
**Again** is a modular penetration testing framework designed for security professionals and ethical hackers. It integrates multiple security tools into a unified interface, allowing automation of reconnaissance, vulnerability scanning, and exploitation tasks.

## Features
- **Automation** – Run security tools like Nessus, Armitage, and Akto.
- **Reconnaissance** – Perform domain enumeration and scanning using Dirb, SSLScan, Feroxbuster, Gobuster, and Nmap.
- **Vulnerability Scanning** – Detect security flaws with Nikto and Skipfish.
- **Exploitation** – Identify and exploit vulnerabilities using SQLMap.
- **Global Execution** – Use the `again` command to run the tool from anywhere.

## Installation
### Prerequisites
Ensure the following dependencies are installed:
- **Python 3.8+**
- **Git**
- **Required Security Tools** (e.g., Nessus, Nikto, Armitage)

### Installation Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/c01d43am/Again.git
   cd Again
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Set up the tool globally:
   ```bash
   chmod +x install.sh && ./install.sh
   ```
4. Run the tool:
   ```bash
   again
   ```

## Usage
### Main Menu Structure
```
1. Automation Tool
   ├── Nessus
   ├── Armitage
   ├── Akto
   └── Back to Main Menu

2. Domain (Recon & Scanning)
   ├── Dirb
   ├── SSLScan
   ├── Feroxbuster
   ├── Gobuster
   ├── Nmap
   └── Exit

3. Vulnerability Scanning
   ├── Nikto
   ├── Skipfish
   └── Exit

4. Exploits
   ├── SQLMap
   └── Return to Main Menu

5. Exit
```

## Security Policy
### Reporting Vulnerabilities
To report security issues, please open a **private security advisory** on GitHub or contact the project maintainer at [[security@example.com](mailto:security@example.com)](mailto:security@example.com).

### Fixing Vulnerabilities
1. Open a **draft security advisory**.
2. Discuss the issue privately with collaborators.
3. Develop a fix in a **temporary private fork**.
4. Merge the patch and publish the advisory.

## Contribution
### How to Contribute
1. **Fork the Repository**
2. **Create a New Branch** (`feature-new-tool`)
3. **Commit Your Changes**
4. **Submit a Pull Request**

### Guidelines
- Code should follow **PEP8** standards.
- Submit issues and feature requests in the **GitHub Issues** section.
- Always test new modules before submission.

## License
**Again** is licensed under the **GNU General Public License v2.0**.

## Disclaimer
This tool is for educational and ethical hacking purposes only. The author is not responsible for misuse.