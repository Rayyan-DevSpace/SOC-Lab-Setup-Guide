# VM Storage Increase & Complete Wazuh Reset

> PDF version: [02-wazuh-storage-and-reset-guide.pdf](02-wazuh-storage-and-reset-guide.pdf)

---

## Part 1: VM Storage Increase

Agar aap VirtualBox mein pehle se bani hui Ubuntu VM ki HDD storage barhana chahte ho, to iske liye machine dobara banane ki zaroorat nahi hai. Existing data aur installed software bhi delete nahi karna padega.

Ye kaam do steps mein hoga:

1. VirtualBox mein virtual hard disk ka size barhana.
2. Ubuntu ke andar partition ko extend karna.

### Step 1: VirtualBox mein HDD storage barhao

1. Apni virtual machine ko completely **Shut Down** karo.
2. VirtualBox open karo.
3. **Tools → Media** ya **File → Virtual Media Manager** open karo.
4. Apni VM ki hard disk (`.vdi`) select karo.
5. Size ko increase karo, jaise 25 GB se 50 GB.
6. **Apply** par click karo.

> Ye method dynamically allocated VDI aur VHD disks ke liye supported hai.

### Step 2: Ubuntu ke andar storage extend karo

VM start karo aur terminal mein ye command lagao:

```bash
lsblk -f
```

Phir:

```bash
df -h
```

In commands se pata chalega ke Ubuntu ka disk aur partition kitni storage use kar raha hai.

Agar normal ext4 partition `/dev/sda3` hai, to commands ye hongi:

```bash
sudo growpart /dev/sda 3
sudo resize2fs /dev/sda3
```

> Agar LVM partition hai to commands different hongi.

### Step 3: Storage verify karo

```bash
df -h
```

**Example: Storage increase**

| Before | After |
|---|---|
| 25 GB | 50 GB |

> **Important:** Resize karne se pehle VM ka backup bana lo aur physical HDD/SSD ki available space check kar lo.

Agar aap Wazuh wali Ubuntu VM ki storage barha rahe ho, to pehle VirtualBox mein size increase karo aur phir `lsblk -f` aur `df -h` ka output share kar do. Exact partition ke mutabiq commands di ja sakti hain, taake data loss ka risk na ho.

---

## Part 2: Complete Wazuh Reset

Is ke liye manager, indexer, dashboard, agent (agar isi VM mein installed hai) aur Wazuh ka Filebeat bhi purge karo. Pehle wali command sirf manager aur indexer cover karti thi.

### 0. Status check karo

Install se pehle aur complete hone ke baad services check karo:

```bash
systemctl is-active wazuh-indexer wazuh-manager filebeat wazuh-dashboard
```

Agar chaaron lines mein `active` aaye, sab services running hain.

### 1. Cleanup karo

Agar purane alerts, certificates ya settings chahiye to pehle VirtualBox snapshot lo. Ye cleanup unhein delete karega. Filebeat bhi remove hoga, is liye ye block apni dedicated Wazuh VM mein chalao.

```bash
sudo dpkg --purge wazuh-dashboard wazuh-manager wazuh-indexer wazuh-agent filebeat && \
sudo rm -rf -- \
  /var/ossec \
  /etc/wazuh-indexer /var/lib/wazuh-indexer /usr/share/wazuh-indexer /var/log/wazuh-indexer \
  /etc/wazuh-dashboard /var/lib/wazuh-dashboard /usr/share/wazuh-dashboard /var/log/wazuh-dashboard \
  /etc/filebeat /var/lib/filebeat /usr/share/filebeat /var/log/filebeat \
  /etc/apt/sources.list.d/wazuh.list /usr/share/keyrings/wazuh.gpg \
  "$HOME/wazuh-install-files" "$HOME/wazuh-install-files.tar"
```

> Agar `dpkg` error de, last error lines bhejo. `&&` ki wajah se purge fail hone par folder cleanup ruk jayega.

### 2. Check karo ke ports free hain

Agar sirf header aaye, to in ports par koi process listen nahi kar raha.

```bash
sudo ss -ltnp '( sport = :443 or sport = :9200 or sport = :9300 )'
```

### 3. Fresh install

Recording start karo aur isi Ubuntu 26.04 VM par fresh install chalao:

> **Note:** The main guide lists Ubuntu 22.04 or 24.04 as supported. Confirm that Wazuh 4.14 supports the Ubuntu version you use before following this step.

```bash
curl -fsSLO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
