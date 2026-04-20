# SDN Controller using POX and Mininet

## 📌 Project Overview
This project demonstrates a Software Defined Networking (SDN) controller built using the POX framework and tested using Mininet.  
The controller is designed to manage network traffic and specifically block ICMP (ping) packets to demonstrate flow rule control in SDN.

---

## ⚙️ Tools Used
- POX Controller (Python-based SDN controller)
- Mininet (Network emulator)
- OpenFlow protocol
- Python

---

## 🧪 Test Cases

### ✅ Test Case 1: Normal Network Communication
- Command used: `h1 ping h2`
- Expected behavior: Hosts communicate successfully
- Result: Packets transmitted and received successfully
- Packet Loss: 0%

---

### ❌ Test Case 2: ICMP Blocked by Controller
- Command used: `h1 ping h2`
- Expected behavior: ICMP packets should be dropped
- Result: No reply received due to controller rule
- Packet Loss: 100%

---

## 🧠 Working Principle
The SDN controller uses POX to install flow rules in the switch.  
A rule is added to drop all ICMP (ping) packets.  
When a ping request is sent from one host to another, the switch drops the packet instead of forwarding it, resulting in 100% packet loss.

---

## 📸 Screenshots Included
- Successful ping (0% packet loss)
- Blocked ping (100% packet loss)

---

## 🚀 How to Run the Project

### 1. Start the controller
```bash
cd ~/pox
python3 pox.py forwarding.my_controller