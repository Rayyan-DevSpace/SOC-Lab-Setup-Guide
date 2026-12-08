# Complete SOC Lab Setup Guide

**pfSense Firewall (Snort IDS) + Wazuh SIEM + Windows 11 Endpoint: Architecture & Implementation**

> PDF version: [01-complete-soc-lab-setup-guide.pdf](01-complete-soc-lab-setup-guide.pdf)

---

## 1. Architecture Overview: Hum Bana Kya Rahe Hain?

Socho tum ek choti si company chala rahe ho jisme sirf 3 main hissay hain. Koi extra complexity (Kali, Apache, ya 5 NICs) nahi, sirf ye 3 components tumhara pura SOC Lab hain:

| Company Analogy | Lab Component | Real-World Role |
|---|---|---|
| Guard (Gatekeeper) | pfSense Firewall + IDS | Traffic filter karta hai aur logs CCTV ko bhejta hai. |
| CCTV Room | Wazuh (Ubuntu Server) | SIEM hub jahan Guard aur Boss ke PC ke logs aur alerts aate hain. |
| Boss ka PC | Windows 11 | Target workstation jisme kaam hoga aur jis par attack simulate hoga. |

```
 [ Internet / WAN ]
        |
        v
 +------------------+
 | pfSense Firewall |  <-- (Snort IDS yahan chal raha hai)
 |  (192.168.10.1)  |
 +------------------+
        |
        |  (Internal Network: SOC-LAN)
        +--------+--------+
        |                 |
        v                 v
 +------------------+  +------------------+
 |   Wazuh Server   |  |  Windows 11 (PC) |
 |  (CCTV / SIEM)   |  | (Target / Boss)  |
 |  192.168.10.10   |  |  192.168.10.20   |
 +------------------+  +------------------+
        ^                    |
        |__(Syslog Logs via Port 514)__|
```

---

## 2. Network Topology & IP Plan

VirtualBox mein ek virtual kamra (Internal Network) banega jiska naam **SOC-LAN** hoga. Teeno machines isi kamre mein baithengi, aur kamre ka darwaza pfSense hoga jo bahar internet se jura hoga.

| Machine | IP |
|---|---|
| Virtual Network Name | `SOC-LAN` |
| pfSense (Guard): Gateway & DNS | `192.168.10.1` |
| Wazuh (CCTV Room): Static IP | `192.168.10.10` |
| Windows 11 (Boss PC): DHCP ya Static | `192.168.10.20` |

---

## 3. Step-by-Step Chronological Implementation

### Step 0: Adapter Settings

| Machine (VM) | Adapter | Attached To (Mode) | Network Name | Kis Se Connect Hoga / Kaam Kya Hai |
|---|---|---|---|---|
| SOC-FW (pfSense) | Adapter 1 | NAT (Default / N/A) | N/A | WAN: Bahar internet (aap ke Windows Wi-Fi/LAN) se internet lega. |
| SOC-FW (pfSense) | Adapter 2 | Internal Network | SOC-LAN | LAN: Andar ke kamre ka gateway (`192.168.10.1`) banega aur Wazuh + Windows ko internet dega. |
| SOC-WAZUH (Ubuntu) | Adapter 1 (Phase 1) | NAT (Default / N/A) | N/A | Sirf Ubuntu install karte waqt (taake OS packages foran install ho jayein). |
| SOC-WAZUH (Ubuntu) | Adapter 1 (Phase 2) | Internal Network | SOC-LAN | Ubuntu install hone ke baad: SOC-FW ke Adapter 2 (SOC-LAN) se jurega aur static IP `192.168.10.10` lega. |
| SOC-WIN (Windows 11) | Adapter 1 | Internal Network | SOC-LAN | Target PC: SOC-FW ke Adapter 2 (SOC-LAN) se jurega aur IP `192.168.10.20` lega. |

---

### Step 1: Guard (pfSense Firewall) Setup

Sab se pehle pfSense banayenge kyunki iske baghair SOC-LAN network, DHCP, aur internet routing nahi chalegi.

**1. Create VM in VirtualBox**
- Name: `SOC-FW`
- Type: BSD | Version: FreeBSD (64-bit)
- ISO: pfSense ISO image
- Hardware: 1 GB RAM (512 MB bhi chal jayegi agar host RAM kam ho) | 10 GB Hard Disk

**2. Configure Network Adapters (Settings > Network)**
- Adapter 1 (WAN): Attached to NAT (Guard ko bahar se internet dene ke liye)
- Adapter 2 (LAN): Attached to Internal Network | Name: `SOC-LAN` (Kamre se jorne ke liye)

**3. Install & Assign Interfaces**

Installation complete karke reboot karein (ISO unmount karna na bhoolen).

Console menu par **Option 1 (Assign Interfaces)** select karein:

```
Should VLANs be set up now? n
WAN interface name: em0
LAN interface name: em1
```

Console menu par **Option 2 (Set interface(s) IP address)** select karein:

```
Select LAN ( 2 ):
Configure IPv4 address LAN interface via DHCP? [y/n]: n
```

> Iska matlab hota hai ke kya aap LAN interface ko khud kisi aur router se IP lene dena chahte hain (DHCP client), ya khud static IP dena chahte hain. Yahan static dena hai, is liye `n` press karein.

```
Enter LAN IPv4 address: 192.168.10.1
Subnet bit count: 24
Upstream gateway (LAN ke liye blank chhor dein): Enter
IPv6 address: Enter (blank)
Enable DHCP server on LAN? y
Start IP: 192.168.10.20  |  End IP: 192.168.10.50
Revert to HTTP as the webConfigurator protocol? n
```

---

### Step 2: CCTV Room (Wazuh SIEM) Setup

Wazuh ko install hone mein 15–20 minute lagte hain, is liye isay pehle laga kar chhor denge.

**1. Create VM in VirtualBox**
- Name: `SOC-WAZUH`
- Type: Linux | Version: Ubuntu (64-bit)
- ISO: Ubuntu Server 22.04 LTS / 24.04 LTS ISO
- Hardware: 4 GB RAM (minimum 3.5 GB) | 2 CPU Cores | 25 GB Hard Disk

**2. Configure Network (Settings > Network)**
- Adapter 1: Attached to Internal Network | Name: `SOC-LAN` (NAT bilkul nahi lagana)

> Shuru mein Ubuntu install aur hardware update hone ke liye NAT par set karein, aur install hone ke baad SOC-WAZUH ka Network Adapter Internal Network par set karein. Iska Name bilkul SOC-FW (pfSense) ke Adapter 2 ke Name se match karein, taake Wazuh ko pfSense se internet aur LAN IP mil sake.

**3. Install Ubuntu Server**

Installation ke dauran jab network DHCP se fail ho (agar pfSense band ho), to "Continue without network" kar dein. Hum baad mein static IP denge.

Username `wazuh` (usually `vboxuser`) aur ek asaan password set karein, phir login karein.

**4. Configure Static IP (`192.168.10.10`)**

Pehle apna network interface name check karein (aksar `enp0s3` hota hai):

```bash
ip -br a
```

Netplan config file open karein:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

> Agar ye file khali ho to `ls /etc/netplan/` chalayein, file ka naam `00-installer-config.yaml` ho sakta hai.

File mein exact ye configuration paste karein (indentation mein sirf spaces use karein, Tab bilkul nahi):

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.10.10/24]
      routes:
        - to: default
          via: 192.168.10.1
      nameservers:
        addresses: [8.8.8.8, 192.168.10.1]
```

**Har line ke shuru mein spaces ka hisab:**

| Line | Spaces |
|---|---|
| `network:` | 0 (bilkul shuru se) |
| `version: 2` | 2 |
| `ethernets:` | 2 |
| `enp0s3:` | 4 |
| `dhcp4: false` | 6 |
| `addresses: [192.168.10.10/24]` | 6 |
| `routes:` | 6 |
| `- to: default` | 8 (aur `-` ke baad 1 space) |
| `via: 192.168.10.1` | 10 |
| `nameservers:` | 6 |
| `addresses: [8.8.8.8, 192.168.10.1]` | 8 |

Save karein (`Ctrl + O`, phir `Enter`, phir `Ctrl + X`) aur apply karein:

```bash
sudo chmod 600 /etc/netplan/*.yaml
sudo netplan apply
```

Guard aur internet connectivity verify karein (ye pass hona zaroori hai, warna Wazuh download nahi hoga):

```bash
ping -c 3 192.168.10.1
ping -c 3 google.com
```

**5. Install Wazuh Server**

Disk space check karne ke liye (optional):

```bash
df -h / && sudo vgdisplay
```

Installer script download aur Wazuh installation run karein (15–20 minutes lagenge. `-sO` mein capital letter O hai, zero nahi):

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash wazuh-install.sh -a
```

> **Note:** Purane version ke liye 4.8 ya 4.14 use kar sakte hain. 4 GB memory aur 2 CPU cores required hote hain, lekin agar kam RAM/CPU par phir bhi continue karna ho to `-a` ke aage `-i` lagayein: `sudo bash wazuh-install.sh -a -i`.

> **Time & size:** Ye process thoda time taking hai, kyunki is mein takreeban 900 MB ka Wazuh Indexer aur 300 MB ka Dashboard download aur configure hota hai.

**Important: Admin password nikalna.** Installation complete hone par screen par `User: admin` aur `Password: <random_password>` aayega. Uska screenshot lazmi le lein. Agar screen scroll ho jaye ya bhool jayein to is command se dobara sirf admin password dekh sakte hain:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt | grep -A 1 "indexer_username: 'admin'"
```

**6. Wazuh Dashboard Login & Password File Security**

Apne Windows browser (ya pfSense LAN se judi kisi bhi machine ke browser) mein ye URL kholein:

```
https://192.168.10.10
```

"Your connection is not private" warning aane par **Advanced > Proceed to 192.168.10.10 (unsafe)** par click karein.

- Username: `admin`
- Password: Upar nikala gaya indexer password darj karein.

**Verification:** Wazuh ka main overview dashboard khul jayega.

**Security ke liye password file safe karein:** Login check karne ke baad server par mojood temporary password archive ko delete kar dein (ya pehle phone se photo le lein):

```bash
sudo rm -f wazuh-install-files.tar
```

---

### Step 3: Boss ka PC (Windows 11) Setup

Jab tak Wazuh install ho raha hai, Windows 11 VM ready kar lein taake hum browser se pfSense aur Wazuh Dashboard access kar sakein.

**1. Create VM in VirtualBox**
- Name: `SOC-WIN`
- ISO: Windows 11 ISO
- Hardware: 3 GB RAM | 2 CPU Cores | 30 GB Hard Disk

**2. Configure Network (Settings > Network)**
- Adapter 1: Attached to Internal Network | Name: `SOC-LAN`

**3. Bypass Windows 11 Hardware/Internet Checks (Common Errors)**

- **TPM / Secure Boot error aaye to:** Installation screen par `Shift + F10` dabayein, `regedit` likhein, `HKEY_LOCAL_MACHINE\SYSTEM\Setup` mein `LabConfig` key banayein aur 3 DWORD (32-bit) values (`BypassTPMCheck`, `BypassSecureBootCheck`, `BypassRAMCheck`) bana kar sab ko `1` set karein.
- **Internet maange to:** `Shift + F10` dabayein aur `OOBE\BYPASSNRO` likh kar Enter karein. System reboot hoga aur "I don't have internet" ka option aa jayega.

**4. Enable Ping (ICMP) in Windows Firewall**

By default Windows ping block karta hai. Testing aasaan banane ke liye Windows mein CMD (Run as Administrator) kholein aur ye command chalayein:

```cmd
netsh advfirewall firewall add rule name="Allow ICMPv4-In" protocol=icmpv4:8,any dir=in action=allow
```

---

### Step 4: Guard ki Bandooq (Snort IDS) & Syslog Setup

Ab Windows 11 ke browser se pfSense kholein aur Snort + Wazuh logging setup karein.

**1. Access pfSense Web GUI**

Windows browser mein open karein: `https://192.168.10.1` (Advanced > Proceed to 192.168.10.1 par click karein).

- Default Login: Username `admin` | Password `pfsense`
- Initial Setup Wizard ko Next > Next karke finish kar dein.

**2. Install Snort Package**

Navigate to: **System > Package Manager > Available Packages**. Search `Snort` aur **Install** par click karein.

**3. Enable Ruleset (Error-Free Method)**

Navigate to: **Services > Snort > Global Settings** tab:
- **Install Emerging Threats Open Rules** par tick lagayein (is mein kisi Oinkcode/account ki zaroorat nahi hoti aur free rules foran download ho jate hain).
- Neeche **Save** dabayein.
- Ab **Updates** tab mein jayein aur **Update Rules** par click karein (jab tak status green/updated na ho jaye).

**4. Configure Snort on LAN Interface**

- **Snort Interfaces** tab mein jayein > **Add** par click karein:
  - Enable: Checked
  - Interface: LAN
  - **Save** dabayein.
- Ab LAN interface ke samne **Edit (Pencil icon)** dabayein > **LAN Categories** tab mein jayein:
  - Tick lagayein: `emerging-icmp.rules`, `emerging-scan.rules`, `emerging-web_client.rules`, aur `emerging-malware.rules`.
  - **Select All na karein** warna RAM full ho jayegi. Sirf ye 4 se 5 select karein.
  - **Save** dabayein.
- Wapas **Snort Interfaces** tab mein aayein aur LAN ke samne **Start (Play icon)** dabayein. Kuch seconds mein green **RUNNING** icon aa jayega.

**5. Send pfSense Logs to Wazuh (CCTV Integration)**

Navigate to: **Status > System Logs > Settings** tab. Bilkul neeche scroll karein aur **Enable Remote Logging** par tick lagayein:

- Source Address: `LAN`
- Remote log servers: `192.168.10.10:514`
- Remote Syslog Contents: `Everything` (ya Firewall Events + System Events)
- **Save** dabayein.

> **Note:** Wazuh manager ko syslog port 514 par logs lene ke liye bhi configure hona chahiye. Is guide mein ye step shamil nahi hai. Agar aap pfSense logs Wazuh Dashboard mein nahi dekh paa rahe, to Wazuh manager par remote syslog listener enable karna zaroori hai.

---

### Step 5: Deploy Wazuh Agent on Windows 11

CCTV room ko Boss ke PC se jorne ke liye Windows mein Wazuh Agent install karein.

1. Windows ke browser mein Wazuh Dashboard kholein: `https://192.168.10.10`
2. Username `admin` aur Step 2 wala password daal kar login karein.
3. Upar menu mein jayein: **Agents > Deploy new agent**.
4. Select OS: **Windows**
5. Server address: `192.168.10.10`
6. Agent name: `SOC-WIN`
7. Generated PowerShell command copy karein.
8. Windows 11 mein PowerShell (Run as Administrator) kholein aur command paste karke run karein.
9. Agent service start karein:

```powershell
NET START WazuhSvc
```

---

## 4. Troubleshooting Common Errors (Quick Fixes)

| Error / Issue | Wajah (Cause) | Fori Hal (Solution) |
|---|---|---|
| Wazuh Dashboard nahi khul raha (Connection Refused) | Wazuh services abhi boot ho rahi hain ya IP galat hai. | Ubuntu mein `sudo systemctl status wazuh-manager` check karein; boot ke baad 1–2 min wait karein. |
| Windows mein internet nahi chal raha | pfSense mein DNS ya NAT issue. | Windows CMD mein `ipconfig /all` dekhein: Default Gateway aur DNS dono `192.168.10.1` hone chahiye. |
| Snort RUNNING nahi ho raha (Red Cross) | Rules update nahi huay ya RAM kam par gayi. | Services > Snort > Updates mein rules dobara update karein aur categories kam rakhein. |
| Wazuh Agent Disconnected show ho raha hai | Windows service ruki hui hai ya port 1514/1515 block hai. | Windows PowerShell (Admin) mein `Restart-Service -Name WazuhSvc` run karein. |
| Laptop bohat slow/hang ho raha hai | Teeno VMs ek sath zyada RAM le rahi hain. | pfSense ko 512 MB, Windows ko 3 GB aur Wazuh ko 3.5 GB RAM dein. |

---

## 5. Final Verification & Attack Simulation Test

**Step A: Connectivity Verification (Windows CMD)**

```cmd
ping 192.168.10.1
ping 192.168.10.10
```

Dono se reply aana chahiye aur browser mein google.com khulna chahiye.

**Step B: Live Alert Test (For Demo / PPT)**

1. Windows CMD se pfSense ko ping karein: `ping 192.168.10.1 -t`
2. pfSense mein **Services > Snort > Alerts** tab kholein. Wahan ICMP/Ping alert detect hota nazar aayega.
3. Windows par 3 to 4 baar galat password daal kar login fail karein. Wazuh Dashboard (Security Events) mein Authentication Failure ka alert aa jayega.

---

## Required Screenshots for Presentation (PPT)

1. **Wazuh Dashboard** (`https://192.168.10.10`): jisme `SOC-WIN` agent Active nazar aa raha ho.
2. **pfSense Dashboard** (`https://192.168.10.1`): jisme Snort service RUNNING state mein nazar aa rahi ho.
3. **Snort Alerts / Wazuh Security Events**: jisme live attack/ping alert capture hua nazar aa raha ho.
