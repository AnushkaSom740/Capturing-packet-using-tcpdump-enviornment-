📡 Packet Capture with TCPdump – Portfolio Activity
📌 Overview
This project demonstrates my ability to capture and analyze network traffic using TCPdump, a powerful command-line packet sniffing tool. The activity highlights practical skills in packet capture, filtering, and exporting data for further analysis in tools like Wireshark.

🎯 Objectives
Showcase hands-on packet capturing skills.

Apply filters to capture specific traffic (IP, port, protocol).

Export captured traffic for deeper analysis.

Document findings and highlight anomalies.

🛠️ Tools & Techniques
TCPdump – for command-line packet capture.

Wireshark – for visualization and protocol analysis.

Linux CLI – for scripting and automation.

Applied OSI Model & TCP/IP concepts during analysis.

🔍 Methodology
Captured live traffic using TCPdump:

bash
sudo tcpdump -i eth0 -w capture.pcap
Applied filters to capture specific traffic:

Capture HTTP traffic:

bash
sudo tcpdump -i eth0 tcp port 80 -w http_traffic.pcap
Capture traffic from a specific IP:

bash
sudo tcpdump -i eth0 host 192.168.1.10 -w host_traffic.pcap
Exported .pcap files for analysis in Wireshark.

Examined packet headers and payloads for anomalies.

Documented suspicious activity such as repeated failed connections or unusual port scanning.

📑 Key Findings
Detected abnormal DNS queries to external IP addresses.

Observed repeated TCP SYN packets indicating possible port scanning.

Identified unencrypted HTTP traffic exposing sensitive information.

📈 Outcome / Impact
Strengthened ability to capture and filter packets using CLI tools.

Improved understanding of traffic patterns and anomalies.

Enhanced ability to integrate TCPdump with Wireshark for deeper analysis.

▶️ How to View/Run
Run TCPdump with:

bash
sudo tcpdump -i eth0 -w capture.pcap
Open the .pcap file in Wireshark for detailed analysis.

Refer to analysis_report.pdf for documented findings.

🔮 Future Improvements
Automate packet capture with scheduled scripts.

Integrate TCPdump with Suricata IDS for real-time detection.

Use Splunk/Chronicle SIEM for centralized log correlation.
