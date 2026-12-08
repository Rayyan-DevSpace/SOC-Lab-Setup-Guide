# SOC Lab Setup: pfSense + Snort + Wazuh + Windows 11

Step-by-step documentation for a free SOC home lab built in VirtualBox. It covers a pfSense firewall with Snort IDS, a Wazuh SIEM on Ubuntu Server, and a Windows 11 endpoint, plus fixes for the errors you're likely to hit.

__Video walkthrough:__ [Watch Video](https://youtu.be/hhl5AvNCLvU)

## Contents

| File | Read online | PDF | What it covers |
|---|---|---|---|
| Complete SOC Lab Setup Guide | [Markdown](docs/01-complete-soc-lab-setup-guide.md) | [PDF](docs/01-complete-soc-lab-setup-guide.pdf) | Full build guide: architecture, IP plan, pfSense, Wazuh, Windows 11, Snort, agent deployment, troubleshooting, and verification tests |
| Storage and Wazuh Reset Guide | [Markdown](docs/02-wazuh-storage-and-reset-guide.md) | [PDF](docs/02-wazuh-storage-and-reset-guide.pdf) | Growing a Ubuntu VM's disk in VirtualBox, and a full Wazuh cleanup and reinstall |

## Lab at a glance

| Machine | Role | IP |
|---|---|---|
| SOC-FW (pfSense) | Firewall and Snort IDS | 192.168.10.1 |
| SOC-WAZUH (Ubuntu Server) | Wazuh SIEM | 192.168.10.10 |
| SOC-WIN (Windows 11) | Target endpoint | 192.168.10.20 (DHCP) |

Network: VirtualBox internal network `SOC-LAN`. pfSense WAN uses NAT.
- LAN uses Internal Network
- WAN uses NAT

## Requirements

- Host machine: 16 GB RAM recommended, about 70 GB free disk space

## Quick links

- VirtualBox: https://www.virtualbox.org/wiki/Downloads
- pfSense CE: https://www.google.com/goto?url=CAESjgEBxCJF1zs4cntz1LT6AWpfAfiyRttcyr1y2Eu8ch6PVZ5ktHn1dMck9uIVCXBGlNfnYLcSAjBwFuMz1S26e9rZbvk40cBerKPOpyWj89nJI4nTDN24ff94Vwrq2sXE9384ntFHfQf-LVsvNrSNBG045ntELCoHzM1BergPMDZ69Ej7yPT3C6OIWkL-0DWC&gsessionid=f8PKiryptEQTF-g0bY_YJdtuw41sjKrzxjyfw7NMYacsHQ8dr5KL-Q
- Ubuntu Server: https://ubuntu.com/download/server
- Windows 11 disk image: https://www.microsoft.com/software-download/windows11
- Wazuh documentation: https://documentation.wazuh.com/

## Troubleshooting

Start with the troubleshooting table in the main guide (Section 4). For Wazuh disk-space problems, the storage guide shows how to extend the disk and do a clean reinstall.

## Disclaimer

This is a learning lab. Don't run these steps on networks or systems you don't own or have permission to test.

## Credits

Video and guides by **Muhammad Rayyan Shehzad**. [CHANNEL LINK](https://www.youtube.com/@skyogen)
