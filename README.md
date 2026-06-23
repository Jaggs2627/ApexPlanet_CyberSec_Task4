# Task 4: Exploitation & System Security

## Step 1: Penetration Testing Methodology

To conduct a structured, ethical, and thorough security evaluation, this project adheres to the industry-standard five-phase penetration testing lifecycle:

1. **Reconnaissance:** Passive and active information gathering to map out organizational assets, public profiles, and infrastructure layouts.
2. **Scanning & Enumeration:** Active network probing using tools like Nmap to discover live hosts, identify open ports, and finger-print active software service versions.
3. **Exploitation:** Mapping identified service vulnerabilities to known public exploits (CVEs) and utilizing exploitation frameworks to safely establish an unauthorized foothold.
4. **Post-Exploitation:** Evaluating system value by escalating privileges to an administrative tier, extracting operational metadata, and auditing internal system hashes.
5. **Reporting:** Aggregating empirical timeline evidence and providing actionable remediation engineering blueprints to system owners.

---

## Step 2 & 3: Exploitation with Metasploit & Post-Exploitation Analysis

### 1. Enumeration & Target Mapping
* **Target IP Address:** `10.0.2.3`
* **Vulnerable Service Identified:** Samba `smbd` (Ports 139/445)
* **Vulnerability Framework:** Samba `usermap_script` Arbitrary Command Execution

### 2. Exploitation Summary
* **Metasploit Module Used:** `exploit/multi/samba/usermap_script`
* **Payload Established:** `cmd/unix/reverse_netcat`
* **Execution Outcome:** A successful interactive command shell session was established back to the attacking machine, granting immediate unprivileged and unrestricted system-level entry.

### 3. Post-Exploitation Findings (`sysinfo` & `hashdump`)
* **Privilege Level Verification (`whoami`):** Verified as `root`, confirming maximum administrative execution control over the machine.
* **System Metrics Details (`uname -a`):**
  `Linux metasploitable 2.6.24-16-server #1 SMP Thu Apr 10 13:58:00 UTC 2008 i686 GNU/Linux`
* **Password Hash Extraction (`cat /etc/shadow`):** Extracting structural cryptographic strings directly from the highly restricted system shadow database to evaluate password encryption policies.
  * *Root Account Hash Fragment:* `root:$1$/avpfBJ1$xOz8w5UF9Iv./DR9E9Lid.:14747:0:99999:7:::`
  * *Administrative User Hash Fragment:* `msfadmin:$1$XN10Zj2c$Rt/zzCW3mLtUWA.iHZjA5/:14684:0:99999:7:::`

---
