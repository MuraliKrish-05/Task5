Network Traffic Analysis using Wireshark

## Objective
To capture, analyze, and interpret network packets using **Wireshark**, identifying various protocols and summarizing the findings.

---

## Steps Followed

1. **Installed Wireshark**
   - Downloaded and installed Wireshark on the system.

2. **Started Packet Capture**
   - Opened Wireshark and began capturing packets on the active network interface.
![WS Capture](ws1.png)
3. **Generated Network Traffic**
   - Accessed different websites and pinged servers to produce real-time traffic.

4. **Stopped the Capture**
   - After about one minute of observation, the capture was stopped.

5. **Filtered Packets by Protocol**
   - Applied filters for specific protocols such as:
     - `http`
     - `tcp`
     - `dns`

6. **Identified Different Protocols**
   - Observed at least three distinct protocols: HTTP, TCP, and DNS.

7. **Exported the Capture**
   - Saved the session as a `.pcap` file for documentation and further analysis.

8. **Summarized Findings**
   - Noted packet counts, communication flow, and common protocol patterns.

---

## Screenshots

### HTTP Packets
![HTTP Capture](http.png)

### TCP Packets
![TCP Capture](tcp.png)




### DNS Queries
![DNS Capture](dns.png)

### Test Analysis Overview
![Test Analysis](testanalysis.pcap)

---

## Summary

| Protocol | Description | Observation |
|-----------|--------------|--------------|
| **HTTP** | Application layer protocol for web communication | Multiple GET and POST requests observed |
| **TCP** | Reliable transport protocol | Established 3-way handshake and ACK responses |
| **DNS** | Domain name resolution | Several queries and responses captured |
| **WebSocket (WS)** | Persistent communication channel | Detected during browser-based traffic |

---

## Tools Used
- **Wireshark** v4.x
- **Windows OS**

---

## Conclusion
Successfully captured and analyzed live network traffic using Wireshark. Identified multiple protocols and verified packet-level communication patterns. The `.pcap` file and screenshots serve as supporting documentation for the analysis.

---"# Task5" 
