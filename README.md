# Day 13 – Network Traffic Analysis Basics

##  Objective
Understand how SOC analysts monitor and analyze network traffic to detect suspicious activities and cyber threats.

---

##  What is Network Traffic?
Network traffic is the flow of data between systems over a network. It includes communication such as web browsing, emails, and file transfers.

Used to detect:
- Unauthorized access  
- Malware communication (C2)  
- Data exfiltration  
- Suspicious external connections  

---

##  Key Elements
- **Source IP** → Origin of traffic  
- **Destination IP** → Target system  
- **Port** → Service used (80, 443, etc.)  
- **Protocol** → Communication type (HTTP, DNS, TCP)  

 Unusual ports (e.g., 4444) may indicate malicious activity  

---

##  Suspicious Indicators
- Connections to unknown IPs  
- High data transfer  
- Unusual ports used  
- Repeated connections (beaconing)  

---

##  Example Log
192.168.1.10 → 45.33.32.1 Port 4444
192.168.1.10 → 45.33.32.1 Port 4444
192.168.1.10 → 45.33.32.1 Port 4444

###  Analysis
- Repeated connection → Automated behavior  
- External IP → Potential malicious server  
- Port 4444 → Suspicious (backdoor/malware)  

 **Possible C2 (Command & Control) communication**

---

## SOC Workflow
Logs → Detection → Analysis → Response → Improvement  

- **L1:** Detect unusual traffic  
- **L2:** Analyze logs  
- **L2:** Block IP / isolate system  
- **L3:** Improve detection rules  

---

## Response Steps
- Block malicious IP  
- Isolate affected system  
- Perform investigation  
- Update detection rules  
- Monitor for recurrence  

---

##  Conclusion
This session provided a foundation in analyzing network traffic to detect threats like malware communication and unauthorized access.

---

##  Author
**Adithya Raj K R**

---

##  Tags
`CyberSecurity` `SOC` `NetworkAnalysis` `ThreatDetection` `InfoSec`
