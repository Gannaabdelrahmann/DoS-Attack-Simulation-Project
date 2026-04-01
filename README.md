# DoS Attack Simulation Project

## 🔒 Cybersecurity Educational Demonstration

This project demonstrates Denial of Service (DoS) attacks in a controlled environment for educational purposes, showcasing both offensive techniques and defensive countermeasures.

## 📋 Project Overview

A comprehensive live demonstration of DoS attacks that covers:
- Attack execution using industry-standard tools
- Real-time system monitoring during attacks
- Implementation of defense mechanisms
- Analysis of attack vectors and mitigation strategies

## 🛠️ Tools & Technologies Used

### Attack Tools
- **hping3** - SYN flooding attacks
- **Slowloris** - HTTP-based DoS attacks

### Monitoring Tools
- **htop** - Real-time CPU and memory monitoring
- **netstat** - Network connection state tracking

### Defense Mechanisms
- **SYN Cookies** - TCP connection protection
- **iptables** - Rate limiting and traffic filtering
- **fail2ban** - Automated IP blocking

## 🎯 Attack Types Demonstrated

### 1. SYN Flood Attack
- Overwhelms server's TCP connection table
- Uses hping3 to craft malicious SYN packets
- Demonstrates resource exhaustion

### 2. HTTP Slowloris Attack
- Low-bandwidth, high-impact attack
- Holds HTTP connections open indefinitely
- Exhausts server connection pool

## 🛡️ Defense Strategies Implemented

1. **SYN Cookies** - Cryptographic protection against SYN floods
2. **Rate Limiting** - Traffic throttling via iptables rules
3. **Automated Blocking** - fail2ban real-time IP banning
4. **Resource Monitoring** - Continuous system health checks

## 📊 Live Demo Features

- Real-time attack execution
- Server resource monitoring
- Defense mechanism deployment
- Recovery verification
- Audience Q&A session

## ⚠️ Educational Purpose & Disclaimer

This project is designed for:
- **Educational purposes only**
- **Authorized testing environments**
- **Cybersecurity awareness training**

**Important**: All attacks were performed in a controlled, isolated environment with proper authorization. Unauthorized DoS attacks are illegal and can result in serious legal consequences.

## 🎓 Learning Outcomes

- Understanding of DoS attack mechanisms
- Hands-on experience with security tools
- Knowledge of defense strategies
- Real-time incident response skills
- Technical presentation abilities

## 🚀 Getting Started

### Prerequisites
- Linux environment (Ubuntu/CentOS recommended)
- Root/sudo privileges
- Network access to target system
- Basic understanding of TCP/IP protocols

### Setup Instructions
```bash
# Install required tools
sudo apt update
sudo apt install hping3 htop net-tools fail2ban iptables

# Configure SYN cookies
sudo sysctl -w net.ipv4.tcp_syncookies=1

# Setup fail2ban (configure as needed)
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

## 📈 Results & Impact

- Successfully demonstrated multiple DoS attack vectors
- Showed real-time impact on server resources
- Proved effectiveness of layered defense approach
- Enhanced audience understanding of cybersecurity threats

## 🤝 Contributors

**Team Members:**
- **Ganna Mohamed Abdelrahman**
- **MennaTullah Hisham** 
- **Mariam Ahmed Mohamed**
- **Habiba Khaled**

**Project Roles:**
- **Attack Simulation** - Live demonstration execution
- **Defense** - Security implementation and monitoring
- **Presentation** - Technical analysis and audience engagement

**Note**: This project was conducted as part of cybersecurity education and all activities were performed in compliance with applicable laws and regulations in an authorized testing environment.
