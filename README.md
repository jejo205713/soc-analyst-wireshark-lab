# Wireshark SOC Analyst Practical Labs

A hands-on network traffic analysis project designed for cybersecurity students, aspiring SOC analysts, and beginners who want to develop practical packet analysis skills using **Wireshark**.

This repository contains six PCAP-based investigation scenarios. Each exercise introduces a particular network behaviour and challenges students to investigate it from a Security Operations Center (SOC) analyst's perspective.

Instead of simply learning networking concepts through theory, students can open real packet capture files, inspect individual packets, apply Wireshark display filters, identify communication patterns, and document their findings.

---

## Learning Objectives

By completing these practical exercises, students will learn how to:

- Understand network communication through packet analysis.
- Identify source and destination IP addresses.
- Investigate DNS queries and responses.
- Analyse HTTP requests and server responses.
- Understand TCP connections and three-way handshakes.
- Identify SSH connections and protocol banners.
- Recognise repeated communication patterns.
- Investigate unusual outbound data transfers.
- Understand authentication-related network activity.
- Differentiate normal network behaviour from suspicious indicators.
- Prepare basic SOC investigation reports.

## Repository Contents

| Lab | Scenario | What You Will Learn |
|---|---|---|
| 01 | Periodic HTTP Communication | Identify repeated HTTP requests and communication intervals. |
| 02 | Dummy Upload | Investigate outbound HTTP data transfers and potential exfiltration indicators. |
| 03 | Harmless Download | Analyse HTTP GET requests, responses, and file downloads. |
| 04 | Dummy Login Failures Followed by Success | Understand authentication-related traffic and the importance of log correlation. |
| 05 | SSH Connection and Banner | Investigate SSH connections, TCP handshakes, and protocol identification. |
| 06 | Mixed Network Traffic | Perform a complete investigation involving multiple network protocols. |

## Prerequisites

Before starting these labs, students should have:

- Basic knowledge of networking.
- Understanding of IP addresses and ports.
- Basic knowledge of TCP and UDP.
- Familiarity with the OSI model.
- Wireshark installed on their system.

### Required Software

**Wireshark**

Download: https://www.wireshark.org/download.html

Available for Linux, Windows, and macOS.

## Getting Started

### Step 1: Clone the Repository

Open your terminal:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

Navigate into the repository:

```bash
cd YOUR-REPOSITORY
```

### Step 2: Open a PCAP File

Launch Wireshark and open the relevant `.pcap` or `.pcapng` file.

Alternatively, use:

```bash
wireshark filename.pcap
```

Replace `filename.pcap` with the actual capture filename.

### Step 3: Start Investigating

Select a lab and begin analysing its packet capture.

Use Wireshark's Display Filter bar to isolate specific protocols and communication patterns.

---

# Practical Lab Exercises

## Lab 01 – Periodic HTTP Communication

**Objective:** Investigate repeated HTTP communication and understand why regular communication intervals may be worth examining.

Things to investigate:

- Repeated HTTP requests.
- Source and destination IP addresses.
- Request timestamps.
- Communication intervals.
- Repeated destination connections.

Useful Wireshark filters:

```wireshark
http.request
```

```wireshark
http.request.method == "GET"
```

**Investigation question:** Does the traffic show a repeated communication pattern? What evidence supports your conclusion?

## Lab 02 – Dummy Upload

**Objective:** Understand how to investigate outbound data transfers and identify potential indicators of unusual data movement.

Things to investigate:

- HTTP POST requests.
- Source and destination addresses.
- Data transfer sizes.
- TCP streams.
- Transfer timestamps.

Useful Wireshark filters:

```wireshark
http.request.method == "POST"
```

```wireshark
tcp.len > 1000
```

**Investigation question:** What characteristics would make an outbound upload worth investigating?

## Lab 03 – Harmless Download

**Objective:** Understand normal HTTP download behaviour.

Things to investigate:

- HTTP GET requests.
- HTTP response codes.
- Content-Type.
- Content-Length.
- TCP data transfer.

Useful Wireshark filters:

```wireshark
http.request.method == "GET"
```

```wireshark
http.response
```

```wireshark
http.response.code == 200
```

**Investigation question:** How can you identify a successful HTTP response?

## Lab 04 – Dummy Login Failures Followed by Success

**Objective:** Understand authentication-related traffic and recognise why repeated failed attempts followed by a successful login may deserve investigation.

Things to investigate:

- Repeated authentication requests.
- Source IP addresses.
- Destination services.
- Request timestamps.
- Related server authentication logs.

Useful Wireshark filters:

```wireshark
http.request.method == "POST"
```

```wireshark
tcp.port == 22
```

**Important:** Encrypted authentication traffic generally does not expose login outcomes in Wireshark. Correlate packet captures with server-side authentication logs.

**Investigation question:** Why is network traffic alone sometimes insufficient to confirm a successful login?

## Lab 05 – SSH Connection and Banner

**Objective:** Understand SSH communication and identify the initial connection characteristics.

Things to investigate:

- TCP three-way handshake.
- Destination port 22.
- SSH protocol identification.
- Client and server communication.
- Connection timestamps.

Useful Wireshark filters:

```wireshark
tcp.port == 22
```

```wireshark
ssh
```

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

**Investigation question:** What information can an SSH identification banner provide?

## Lab 06 – Mixed Network Traffic

**Objective:** Perform a complete network traffic investigation involving multiple protocols.

Things to investigate:

- DNS queries and responses.
- HTTP communication.
- HTTPS/TLS connections.
- SSH traffic.
- ICMP packets.
- TCP and UDP communication.
- Unusual communication patterns.

Useful Wireshark filters:

| Protocol / Activity | Display Filter |
|---|---|
| DNS | `dns` |
| HTTP | `http` |
| TLS | `tls` |
| SSH | `ssh` |
| ICMP | `icmp` |
| TCP | `tcp` |
| UDP | `udp` |
| DNS Queries | `dns.flags.response == 0` |

**Investigation question:** Can you identify the different communication patterns and determine which activities are normal, suspicious, or require further investigation?

---

# Recommended SOC Investigation Workflow

Follow this workflow for every practical exercise:

1. Open the PCAP file in Wireshark.
2. Identify the protocols using **Statistics → Protocol Hierarchy**.
3. Examine communicating systems using **Statistics → Endpoints**.
4. Inspect connections using **Statistics → Conversations**.
5. Apply relevant display filters.
6. Examine packet details and timestamps.
7. Identify interesting communication patterns.
8. Record the evidence and write your findings.
9. Classify the activity as Benign, Suspicious, or Unknown.
10. Explain whether further investigation is required.

## Student Investigation Report

For every lab, document your observations using this template:

| Field | Description |
|---|---|
| Lab Number | Exercise number |
| Scenario | Name of the investigation |
| Source IP | Originating IP address |
| Destination IP | Destination IP address |
| Protocol | Protocol identified |
| Source Port | Source port |
| Destination Port | Destination port |
| Timestamp | Relevant packet timestamp |
| Packet Number | Evidence packet number |
| Observed Behaviour | What you discovered |
| Classification | Benign / Suspicious / Unknown |
| Analyst Conclusion | Your final investigation findings |

## Important Learning Notes

- A suspicious indicator does not automatically mean a system is compromised.
- Repeated connections can be legitimate application behaviour.
- Large uploads are not automatically data exfiltration.
- A successful HTTP response does not necessarily indicate a successful application login.
- Encrypted traffic limits what can be inspected directly.
- Always correlate network evidence with endpoint, application, and authentication logs where available.

## Who Is This Repository For?

- Cybersecurity beginners.
- CSA students.
- Aspiring SOC Analysts.
- Network security students.
- Blue Team learners.
- Anyone interested in practical Wireshark packet analysis.

## Safety and Usage

These exercises are intended for educational and defensive network analysis.

Only analyse traffic that you own or have permission to inspect. Do not publish captures containing real credentials, authentication tokens, personal information, or confidential network details.

## Final Challenge

After completing all six exercises, try investigating the mixed-traffic capture without referring to the scenario description.

Approach it like a SOC analyst:

**Observe → Investigate → Correlate → Document → Conclude**

Happy Learning!

**Learn Networking. Analyse Packets. Think Like a SOC Analyst.**
