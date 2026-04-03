# Incident Report Analysis — DoS ICMP Flood Attack

This is a portfolio project from the **Google Cybersecurity Certificate**.  
The project simulates analyzing a real-world network incident and applying the **NIST Cybersecurity Framework (CSF)** to improve security posture.


## 📖 Scenario

A multimedia corporation providing web design, graphic design, and social media marketing services experienced a **Denial of Service (DoS) attack** 
that affected its internal network for two hours. The attack was initiated by a flood of ICMP packets, which overwhelmed the network and stopped 
standard internal traffic from reaching resources.

The incident response team:
- Blocked incoming ICMP packets  
- Stopped non-critical services  
- Restored critical network operations  

An **unconfigured firewall** was exploited by the assault, which allowed malicious traffic to enter the network, according to an investigation.

To address the issue, the company implemented:
- ICMP rate-limiting firewall rules  
- Source IP verification  
- Network monitoring tools  
- IDS/IPS systems  


## 🎯 Scope & Goals

**Scope:**  
Use the **NIST CSF framework** to analyze the network incident and assess security vulnerabilities.

**Goals:**  
- Identify vulnerabilities that led to the attack  
- Improve protection and detection mechanisms  
- Strengthen incident response processes  
- Develop recovery strategies to ensure business continuity  

---

## 🛠️ My Work

- Analyzed the DoS attack and its root cause  
- Applied the **NIST CSF (Identify, Protect, Detect, Respond, Recover)**  
- Documented incident response actions  
- Proposed improvements to strengthen network security  

---

## 🔎 Key Findings

- ❌ Unconfigured firewall allowed ICMP flood attack  
- ❌ No rate limiting for incoming traffic  
- ❌ Limited monitoring and detection capabilities  
- ❌ Weak preventive controls for network traffic  

- ✅ Firewall improvements implemented  
- ✅ IDS/IPS and monitoring tools deployed  
- ✅ Critical services successfully restored  
- ✅ Incident response actions were effective  

---

## 📦 Deliverables

- [Incident Report Analysis](docs/Incident_Report_Analysis.md)

---

## 🧪 Skills Demonstrated

- Incident Response Analysis  
- Network Security Fundamentals  
- NIST Cybersecurity Framework (CSF)  
- Threat Detection & Mitigation  
- Security Documentation & Reporting  
