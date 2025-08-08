### Ethical-Hacking-Assessment-5
___
# MITM Attack Lab – Kali Linux & Windows 7 (Ettercap + Wireshark)

This project demonstrates a **Man-in-the-Middle (MITM)** attack using **ARP poisoning** in a VirtualBox lab with **Kali Linux** and **Windows 7**.  
The attack captures HTTP credentials via **Ettercap** and **Wireshark**.

---

## 📌 Prerequisites

- VirtualBox installed
- **Kali Linux** VM
- **Windows 7** VM
- Ettercap installed on Kali:
  ```bash
  sudo apt update
  sudo apt install ettercap-graphical -y
  ```
- Wireshark installed on Kali:
  ```bash
  sudo apt install wireshark -y
  ```

---

## 🖥 Step 1 – Configure VirtualBox Network

1. **Shut down** both Kali and Windows VMs.
2. Open **VirtualBox** → **Settings → Network** for each VM.
3. For **Adapter 1**:
   - Set **Attached to** → `Host-Only Adapter` (or `Internal Network`).
   - Ensure both VMs use the same network name.
4. (Optional) Add **Adapter 2** as `NAT` if you want internet access in Kali.

**Network Diagram:**
```
[Windows 7 (Victim) 192.168.56.102]  <--->  [Kali Linux (Attacker) 192.168.56.101]  <--->  [Gateway/Internet]
```

---

## 🌐 Step 2 – Get IP Addresses

### On Kali Linux:
```bash
ip a
```
Example output:
```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    inet 192.168.56.101/24 brd 192.168.56.255 scope global eth0
```

### On Windows 7:
```cmd
ipconfig
```
Example output:
```
IPv4 Address. . . . . . . . . . . : 192.168.56.102
```

---

## 📡 Step 3 – Start Wireshark

On Kali:
```bash
wireshark &
```
1. Select the Host-Only/Internal Network interface (e.g., `eth0`).
2. Click **Start Capture**.

---

## 🔄 Step 4 – Enable IP Forwarding in Kali

Edit `sysctl.conf`:
```bash
sudo nano /etc/sysctl.conf
```
Uncomment or add:
```
net.ipv4.ip_forward=1
```
Apply changes:
```bash
sudo sysctl -p
```

---

## 🕵 Step 5 – Run Ettercap

Start Ettercap GUI:
```bash
sudo ettercap -G
```

In Ettercap:
1. **Sniff → Unified Sniffing** → select `eth0`.
2. **Hosts → Scan for Hosts**.
3. **Hosts List** → Add:
   - **Target 1**: Windows 7 IP (`192.168.56.102`).
   - **Target 2**: Gateway IP (if using internet) or leave blank for direct attack.
4. **MITM → ARP Poisoning** → check *Sniff Remote Connections*.
5. Click **Start** to begin poisoning.

---

## 🌍 Step 6 – Test with an HTTP Login Page

On **Windows 7**:
- Open Internet Explorer or Firefox.
- Visit:
```
http://testphp.vulnweb.com/login.php
```
- Enter:
```
username: demo
password: demo
```

---

## 📜 Step 7 – View Captured Credentials in Ettercap

- Ettercap GUI will display usernames/passwords in the lower panel.
- You can also check logs:
```bash
cat /var/log/ettercap/ettercap.log
```

---

## 📥 Step 8 – Extract Credentials from Wireshark

1. Stop the capture in Wireshark.
2. Apply filter:
```
http.request
```
3. Locate the HTTP `POST` request.
4. Right-click → **Follow → HTTP Stream**.
5. Look for:
```
username=demo&password=demo
```

---

## 📸 Step 9 – Take Screenshots

Screenshots to include in GitHub repo:
- Ettercap credentials capture  
  ![Ettercap Output](screenshots/ettercap.png)
- Wireshark POST data capture  
  ![Wireshark Output](screenshots/wireshark.png)

---

## 💾 Step 10 – Save Evidence

Save Wireshark capture:
```
File → Save As → mitm-capture.pcap
```
Save screenshots in `screenshots/` folder.

---

