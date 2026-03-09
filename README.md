# 👻 Ghost Network Mapper

**Advanced WiFi/LAN Network Discovery Tool**  
Reveals every hidden device, maps all exposed ports, and creates a stunning interactive network graph.

![Network Map Example](ghost_network_map.png)  
*(Add your screenshot here after first run)*

## ✨ Features
- Automatic subnet detection
- **Hidden device detection** (ARP vs ICMP — finds firewalled/stealth devices)
- Full port scanning + service version + OS fingerprinting
- Risk scoring for exposed ports
- Beautiful interactive HTML visualization (PyVis)
- JSON report + rich console output

## 📋 Installation

1. **Install Nmap** (see detailed OS instructions in the repo wiki or above)
2. Clone or create the folder
3. `pip install -r requirements.txt`
4. Run with **sudo/admin rights** (required for ARP/OS detection)

## 🚀 Quick Usage

```bash
sudo python3 ghost_mapper.py                  # normal scan
sudo python3 ghost_mapper.py --fast           # quick scan
sudo python3 ghost_mapper.py --full-ports     # deep scan (slow)
sudo python3 ghost_mapper.py --subnet 10.0.0.0/24
