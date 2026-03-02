# 🛡️ Linux SSH Brute-Force Detection & Mitigation Lab (Fail2Ban)

## 📌 Project Overview

This homelab demonstrates how to simulate, detect, analyze, and mitigate SSH brute-force attacks on a Linux system using Fail2Ban. The purpose of this lab was to build hands-on experience with authentication log monitoring, intrusion prevention configuration, and automated IP banning in a modern systemd-based Linux environment.

This project reflects real-world blue team defensive operations at the host level and reinforces SOC-level troubleshooting and log analysis skills.

---

## 🖥️ Lab Environment

Operating System: Ubuntu Linux (QEMU Virtual Machine)  
SSH Service: OpenSSH Server  
Intrusion Prevention Tool: Fail2Ban  
Logging System: systemd journal  
Attack Simulation: Localhost brute-force attempts  

---

## 🔹 Step 1: Update System

```bash
sudo apt update
```

---

## 🔹 Step 2: Install and Verify OpenSSH Server

Install SSH server (if not already installed):

```bash
sudo apt install openssh-server -y
```

Verify SSH service status:

```bash
sudo systemctl status ssh
```

Enable and start SSH:

```bash
sudo systemctl enable ssh
sudo systemctl start ssh
```

---

## 🔹 Step 3: Create a Test User

Create a user for brute-force simulation:

```bash
sudo adduser testuser
```

Set a password when prompted.

---

## 🔹 Step 4: Simulate SSH Brute-Force Attack

Attempt to connect via SSH:

```bash
ssh testuser@localhost
```

Enter incorrect passwords multiple times (4–5 attempts). This generates authentication failure logs.

---

## 🔹 Step 5: Monitor Authentication Logs

Since modern Ubuntu systems use systemd journal instead of `/var/log/auth.log`, logs were monitored using:

Real-time log monitoring:

```bash
sudo journalctl -f
```

Filter failed login attempts:

```bash
sudo journalctl -xe | grep Failed
```

Example log output:

```
Failed password for testuser from 127.0.0.1 port 54321 ssh2
```

This step simulates SOC-style log analysis of authentication anomalies.

---

## 🔹 Step 6: Install Fail2Ban

Install Fail2Ban intrusion prevention system:

```bash
sudo apt install fail2ban -y
```

Verify service is running:

```bash
sudo systemctl status fail2ban
```

---

## 🔹 Step 7: Configure SSH Jail for Fail2Ban

Create custom jail configuration file:

```bash
sudo nano /etc/fail2ban/jail.local
```

Add the following configuration:

```
[sshd]
enabled = true
port = ssh
backend = systemd
maxretry = 3
findtime = 600
bantime = 600
```

Configuration explanation:

enabled = true → Activates SSH monitoring  
backend = systemd → Uses journalctl logging backend  
maxretry = 3 → Ban after 3 failed attempts  
findtime = 600 → Attempts must occur within 10 minutes  
bantime = 600 → IP banned for 10 minutes  

Save and exit the file.

---

## 🔹 Step 8: Restart Fail2Ban

```bash
sudo systemctl restart fail2ban
```

Verify SSH jail is active:

```bash
sudo fail2ban-client status
```

Check SSH jail details:

```bash
sudo fail2ban-client status sshd
```

---

## 🔹 Step 9: Re-Test Brute-Force Attack

Run the attack again:

```bash
ssh testuser@localhost
```

Enter incorrect password multiple times.

---

## 🔹 Step 10: Verify IP Ban Enforcement

Check SSH jail status:

```bash
sudo fail2ban-client status sshd
```

Expected results:

- Failed attempts recorded
- IP listed under "Banned IP list"
- Jail actively enforcing ban

This confirms automated intrusion mitigation.

---

## 🔹 Step 11: Review Fail2Ban Logs

To monitor ban activity:

```bash
sudo tail -f /var/log/fail2ban.log
```

Example output:

```
Ban 127.0.0.1
```

This confirms automated IP enforcement.

---

## 🔹 Troubleshooting Performed

Initially, Fail2Ban failed to detect authentication attempts.

Root Cause:
The system was using systemd journal instead of `/var/log/auth.log`, but Fail2Ban was not configured to use the correct backend.

Resolution Steps:
- Removed default logpath configuration
- Set `backend = systemd`
- Restarted Fail2Ban
- Re-tested brute-force simulation
- Confirmed IP banning functionality

This troubleshooting process reflects real-world log ingestion and monitoring validation in security operations.

---

## 🔐 Security Concepts Demonstrated

- SSH Hardening
- Brute-Force Attack Simulation
- Host-Based Intrusion Prevention
- systemd Journal Log Monitoring
- Automated Mitigation
- Layered Security Controls

---

## 📈 Skills Demonstrated

- Linux System Administration
- Authentication Log Analysis
- Fail2Ban Configuration & Tuning
- SSH Security Controls
- Logging Backend Troubleshooting
- Defensive Security Implementation

---

## 🧠 Key Takeaways

- Modern Linux distributions rely on systemd journal for authentication logging.
- Monitoring tools must be configured to match actual log sources.
- Automated mitigation reduces exposure window during brute-force attacks.
- Log visibility and troubleshooting are critical SOC skills.
- Host-level protections strengthen overall security posture.

---

## 🚀 Future Enhancements

- Forward logs to SIEM (Splunk integration)
- Integrate UFW firewall rules
- Enforce SSH key-only authentication
- Disable root SSH login
- Change default SSH port
- Create SOC-style incident report documentation

---

## 🏁 Conclusion

This lab demonstrates detection, analysis, and automated mitigation of SSH brute-force attacks in a modern Linux environment.



By combining authentication log monitoring, Fail2Ban configuration, backend troubleshooting, and validation of automated enforcement, this project simulates real-world blue team defensive operations at the host level.
