🍊 Accurate Cyber Defense – Security Training Bot

A Python-based cybersecurity training and monitoring tool designed for learning, demonstrations, and controlled lab environments.
It provides common network investigation utilities, basic threat monitoring logic, logging, and Telegram bot integration for remote control and alerts.

⚠️ This project is intended only for educational use and authorized testing.

📌 Features
🔍 Network Investigation Tools

Ping an IP address

TCP port scanning

Normal scan (1–1000)

Deep scan (1–10000)

Traceroute / Tracert

IP Geolocation lookup (country, city, ISP)

🛡️ Monitoring & Alerts

Monitor selected IPs for suspicious behavior

Simulated detection of:

Port scanning activity

DOS/DDOS-style request patterns

Threat logging with timestamps

Export security reports to file

🤖 Telegram Bot Integration

Control the tool remotely via Telegram

Execute security commands from chat

Receive threat alerts in real time

Start/stop monitoring remotely

🧾 Logging & History

Automatic logging to cybersecurity_logs.txt

Command history tracking

Exportable reports for documentation or demos

🧠 What This Tool Is (and Is Not)
✅ This tool IS:

A learning & training tool

A cybersecurity demonstration project

Suitable for college projects and labs

Useful for understanding network fundamentals

❌ This tool is NOT:

A real Intrusion Detection System (IDS)

A packet sniffer or firewall

A hacking tool

Enterprise-grade security software

Threat detection logic is partially simulated and meant for conceptual understanding.

⚙️ Requirements

Python 3.8+

Windows / Linux / macOS

Administrator/root privileges (required for some network operations)

Python dependencies:
requests
scapy

🚀 Installation & SetUP

2️⃣ Create and activate virtual environment
python -m venv venv


Windows

venv\Scripts\activate


Linux / macOS

source venv/bin/activate

3️⃣ Install dependencies
pip install requests scapy

▶️ Running the Tool

⚠️ On Windows, run the terminal as Administrator

python Accurate-Cyber-Defense-Security-Training-Bot.py


You will see the interactive prompt:

#>

💻 Command-Line Usage Examples
ping 8.8.8.8
scan 127.0.0.1
deep_scan 192.168.1.1
location 8.8.8.8
traceroute 8.8.8.8
start monitoring 10.0.0.5
status
view
export

🤖 Telegram Bot Commands
Setup
config telegram token <BOT_TOKEN>
config telegram chat_id <CHAT_ID>
test telegram
start telegram bot

Telegram Commands
/ping <ip>
/scan <ip>
/deepscan <ip>
/location <ip>
/traceroute <ip>
/start_monitoring <ip>
/stop_monitoring
/status
/export
/help

📂 Project Structure
Accurate-Cyber-Defense-Security-Training-Bot/
│
├── Accurate-Cyber-Defense-Security-Training-Bot.py
├── cybersecurity_logs.txt
├── venv/
└── README.md

🔐 Legal & Ethical Disclaimer

This project is intended for:

Personal learning

Academic demonstrations

Authorized testing environments only

🚫 Do NOT use this tool to scan or monitor networks you do not own or have explicit permission to test.

The author is not responsible for misuse of this software