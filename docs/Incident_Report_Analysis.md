# Incident Report Analysis

## Summary
A flood of ICMP packets resulted in a Denial of Service (DoS) attack against the company. 
For around two hours, the breach disrupted with internal network functions, making it unable to access critical resources. 
By stopping ICMP traffic, shutting down non-essential services, and resuming critical activities, the response team 
mitigated the impact of the attack.

---

## Identify
The incident was identified as an ICMP flood attack targeting network availability.

Key risks:
- Unconfigured firewall allowing unrestricted traffic  
- Lack of rate limiting controls  
- Insufficient monitoring capabilities  

Affected assets:
- Internal network infrastructure  
- Network services and applications  

---

## Protect
Security improvements included:
- Firewall configuration with ICMP rate limiting  
- Source IP verification to prevent spoofing  
- Deployment of IDS/IPS systems  

Additional recommendations:
- Regular security audits  
- Network segmentation  
- Configuration management policies  

---

## Detect
Detection capabilities were improved through:
- Network monitoring tools for abnormal traffic  
- IDS/IPS systems for suspicious ICMP activity  

Future improvements:
- Automated alerting  
- Traffic baseline analysis  
- SIEM integration  

---

## Respond
Response actions included:
- Blocking ICMP traffic  
- Disabling non-critical services  
- Restoring critical services  

Future response strategy:
- Isolate affected systems  
- Analyze logs for attack patterns  
- Communicate incidents to stakeholders  

---

## Recover
Recovery steps included:
- Restoring critical services first  
- Bringing non-critical services back online gradually  
- Monitoring for continued attack activity  

Future improvements:
- Disaster recovery planning  
- Backup and redundancy strategies  
- System validation after incidents  

---

## What I Learned
- Importance of firewall configuration  
- Impact of DoS attacks on availability  
- Applying NIST CSF in real scenarios  
- Improving detection and response processes  
