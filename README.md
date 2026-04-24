# SOC-Lab-BruteForce-Detection

A self-paced SOC lab using Splunk to detect brute force attacks and analyze post-incident measures.

---

## 1. Architecture of the Lab

- Kali Linux — Attacker  
- Windows 10 — Victim  
- Splunk — SIEM  

---

## 2. Attack Simulation

I built my own lab using VMs running Windows 10 and Kali Linux. I deliberately made the Windows machine vulnerable by modifying firewall rules and opening required ports to simulate an attack environment.

### Steps followed:

A. Installed Splunk SIEM on Kali Linux to monitor and analyze logs  

B. Installed Splunk Universal Forwarder on Windows 10 to forward logs to Kali  

C. Configured Kali as the receiver and created `outputs.conf` to send logs to the SIEM  

![Splunk Setup](https://github.com/user-attachments/assets/a1426369-9d5d-47c6-a61c-ba5f894afef8)

D. Enabled RDP on Windows (port 3389) and configured firewall rules to allow inbound and outbound connections  

E. Attempted brute-force attack on RDP using Hydra, but due to limitations switched to Ncrack  

![Brute Forcing RDP](https://github.com/user-attachments/assets/37fefe18-18ec-488a-8082-841287c0a2a6)  
![Brute Force RDP 2](https://github.com/user-attachments/assets/65547dad-664e-4b61-8c3d-94a415641f86)

F. Added the password `victim123` into `passwords.txt` and successfully authenticated using RDP from Kali  

![RDP Success Log](https://github.com/user-attachments/assets/542fe8d9-fcc8-48a3-8852-3da363c180d0)  
![Successful RDP](https://github.com/user-attachments/assets/c0a86f7b-a6c1-4627-81de-50ead35d0575)

---

## 3. Detection Logic

Windows logs were forwarded to Splunk and used to analyze authentication activity.

### Queries used:

```
index=main EventCode=4625
```

```
index=main EventCode=4624
```

```
index=main Source_Network_Address=192.168.29.173
```

```
index=main EventCode=4625 LogonType=10
| bin _time span=1m
| stats count by _time, Source_Network_Address
| where count > 10
```

```
index=main EventCode=4625
| stats count by Source_Network_Address, Account_Name
| where count > 5
```

![Splunk Detection](https://github.com/user-attachments/assets/02e89175-f47a-4a30-880c-47b859f40ae0)  
![RDP 4624 Logs](https://github.com/user-attachments/assets/6f0c8e4c-5980-4d9b-a55b-fc18b9585d32)

These queries were used to identify brute-force behavior and create alerts in Splunk.

![Alert Setup](https://github.com/user-attachments/assets/5168fb4c-36d2-465d-b39a-cdb22024198a)

---

## 4. Findings

Multiple failed login attempts were detected from a single source IP (192.168.29.173), which corresponds to the Kali attacker machine.  

Correlation with successful login events (Event ID 4624) indicates a brute-force attack scenario where valid credentials were eventually used.

---

## 5. Post Incident Measures

To prevent brute-force attacks in future:

- Implement Multi-Factor Authentication (MFA)  
- Configure account lockout policies  
- Apply rate limiting mechanisms  
- Use tools like Fail2Ban  
- Monitor authentication logs continuously  

---
