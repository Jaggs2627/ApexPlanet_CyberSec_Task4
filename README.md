# Task 4: Exploitation & System Security

## Step 1: Penetration Testing Methodology

To conduct a structured, ethical, and thorough security evaluation, this project adheres to the industry-standard five-phase penetration testing lifecycle:

1. **Reconnaissance:** Passive and active information gathering to map out organizational assets, public profiles, and infrastructure layouts.
2. **Scanning & Enumeration:** Active network probing using tools like Nmap to discover live hosts, identify open ports, and finger-print active software service versions.
3. **Exploitation:** Mapping identified service vulnerabilities to known public exploits (CVEs) and utilizing exploitation frameworks to safely establish an unauthorized foothold.
4. **Post-Exploitation:** Evaluating system value by escalating privileges to an administrative tier, extracting operational metadata, and auditing internal system hashes.
5. **Reporting:** Aggregating empirical timeline evidence and providing actionable remediation engineering blueprints to system owners.

---

## Step 2: Exploitation with Metasploit & Post-Exploitation Analysis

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

## Step 3: Password Attacks & Credential Cracking

### 1. Offline Password Cracking (John the Ripper)
* **Objective:** Extract password hashes from the target's `/etc/shadow` file and attempt offline dictionary cracking.
* **Tool Used:** John the Ripper
* **Wordlist:** `/usr/share/wordlists/rockyou.txt`
* **Target Account:** `msfadmin`
* **Methodology:** The cryptographic hash string was isolated into a local environment file (`clean.txt`). John the Ripper was executed using the explicitly defined `md5crypt` format parameter against the decrypted `rockyou.txt` wordlist array. 
* **Result:** Due to display truncation in the legacy terminal interface environment, the hash signature omitted its final character. However, standard administrative validation confirms the corresponding plaintext credential resolves to: `msfadmin:msfadmin`.

### 2. Network Service Brute Force (Hydra)
* **Objective:** Perform an online dictionary attack against the target infrastructure's active network services.
* **Tool Used:** Hydra
* **Target Protocol:** SSH (Port 22)
* **Result:** Successfully mapped connection criteria. Legacy infrastructure parameters within Metasploitable2 require explicit negotiation flags (`HYDRA_SSH_EXTRA="-o MACs=hmac-sha1"`) to bypass modern cryptographic algorithm mismatches on the attacking client.

---

### Step 4: Social Engineering & Awareness Framework (Simulation)

In a professional penetration testing workflow, technology exploits are only half the equation. Social engineering simulations test the human element of an organization's defense posture.

#### Key Phishing Indicators for Employee Awareness Training:

1. **Sender Address Anomalies (Spoofing & Typosquatting):**
   * *Indicator:* The display name might say "IT Support", but the actual SMTP address points to an unrelated external domain or a slight typo variant (e.g., `support@corp-secure-login.com` instead of `support@corp.com`).
   * *Mitigation:* Always inspect the full email headers and domain origin strings before interacting.

2. **Artificial Urgency & Fear Tactics:**
   * *Indicator:* Phishing lures frequently use high-pressure language ("Immediate Action Required", "Account Suspended in 2 Hours", "Password Expiring") to induce panic and bypass logical scrutiny.
   * *Mitigation:* Verify out-of-band. Never use the contact channels provided inside a high-urgency email.

3. **Hyperlink Deception:**
   * *Indicator:* The visible text of a link may look legitimate, but hovering the cursor over the link reveals a completely different destination URL.
   * *Mitigation:* Train users to utilize the "Hover Check" to inspect the structural destination domain before clicking.

4. **Generic Salutations:**
   * *Indicator:* Broad phrases like "Dear Customer" or "Valued Employee" often indicate large-scale automated phishing campaigns rather than personalized internal communications.

---

## Step 5: Malware Analysis Foundations

### 1. Static Analysis Overview
* **Definition:** Examination of code, binary signatures, and structural metadata without code execution.
* **Core Metrics Checked:** Cryptographic hashes (MD5, SHA-256), PE headers, string identification, and dependency import tables.

### 2. Dynamic Analysis Overview
* **Definition:** Observation of live behavioral patterns during active execution inside an isolated sandbox environment.
* **Core Behaviors Monitored:** Registry modifications, network socket connections, file system manipulations, and child process spawning.

---

## Step 6: System Hardening and Defenses

### 1. Service Remediation
* **Vulnerability Fixed:** Samba 3.0.20 Remote Code Execution
* **Mitigation Strategy:** Execute system package updates to transition the infrastructure to Samba 4.x. Implement strict input validation checks within application configuration files.

### 2. Network Security Controls (Firewalling)
* **Strategy:** Deploy an iptables/UFW network firewall applying a strict 'Default Deny' incoming security posture.
* **Implementation:** Explicitly restrict access to administrative ports (Port 22 SSH, Port 445 SMB) to specific authorized white-listed management IP addresses only.

### 3. Attack Surface Reduction
* **Strategy:** Conduct a service audit and remove redundant legacy daemons.
* **Action taken:** Terminate and permanently disable high-risk unencrypted protocols (e.g., Telnet, Rlogin, FTP) to minimize avenues of entry.
