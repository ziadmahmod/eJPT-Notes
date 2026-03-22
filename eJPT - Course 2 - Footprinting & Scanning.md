# eJPT - Course 2: Footprinting & Scanning

#eJPT #nmap #scanning #footprinting #pentest

---

## 📌 Overview

```
Course 2 Topics:
├── Host Discovery (fping + nmap)
├── Port Scanning
├── Service & OS Detection
├── Nmap Scripting Engine (NSE)
├── Firewall Detection & IDS Evasion
├── Optimizing Scans
└── Output Formats & Metasploit Integration
```

---

## 🔍 Host Discovery

### fping (أفضل من ping العادي)

```bash
fping -a -g 10.10.23.0/24
```

| Flag | المعنى |
|------|--------|
| `-a` | اعرض الأجهزة الشغالة بس (alive) |
| `-g` | اعمل list من الـ targets تلقائياً |

---

### Nmap - Host Discovery

#### Scan من list ملفات
```bash
nmap -sn -iL targets.txt
```

#### TCP-SYN Ping
```bash
nmap -sn -PS 10.4.23.227
nmap -sn -PS1-1000 10.4.23.227   # scan على ports معينة
```

#### TCP-ACK Ping
```bash
nmap -sn -PA 10.4.23.227
nmap -sn -PA1-1000 10.4.23.227
```

#### ICMP Echo Request
```bash
nmap -sn -PE 10.4.23.227
nmap -sn -PE 10.4.23.227 --send-ip   # لو على localhost network
```

#### ⭐ الطريقة المثلى لـ Host Discovery
```bash
nmap -sn -PS21,22,25,80,443,3389,8080 -T4 -PU137,138 10.4.20.217
```

| Flag | المعنى |
|------|--------|
| `-sn` | Host discovery فقط، بدون port scan |
| `-PS` | TCP-SYN Ping |
| `-PA` | TCP-ACK Ping |
| `-PE` | ICMP Echo Request |
| `-PU` | UDP Ping |
| `-T4` | زيادة سرعة الـ scan |

> [!tip] `--send-ip` مهم لما تشتغل على localhost network مع `-PE`

---

## 🔌 Port Scanning

### Scan كل الـ Ports
```bash
nmap -Pn -p- -T4 10.4.24.205
```

### SYN Stealth Scan
```bash
nmap -Pn -sS -F 10.4.24.205
```

### TCP Full Scan
```bash
nmap -Pn -sT 10.4.24.205
```
> عملية TCP Scan: `SYN → SYN-ACK → ACK → RST-ACK`
> لو شغّلت nmap بدون `sudo`، ده الـ default scan

### UDP Scan
```bash
nmap -Pn -sU 10.4.24.205
nmap -Pn -sU -p53,137,138,139 10.4.24.205   # الأهم لـ UDP
```

---

### 🚨 قراءة نتائج الـ Scan المهمة

| النتيجة | المعنى |
|---------|--------|
| `933 closed ports` | 90% مفيش Firewall |
| `933 filtered ports` | 99% في Firewall |

---

### Flags الـ Port Scanning

| Flag | المعنى |
|------|--------|
| `-Pn` | تخطي ICMP ping وـ host discovery |
| `-p-` | scan كل الـ ports (1-65535) |
| `-F` | scan الـ ports الشائعة بسرعة |
| `-sS` | SYN Stealth Scan |
| `-sT` | TCP Full Scan |
| `-sU` | UDP Scan |
| `-T4` | زيادة السرعة |

---

## 🖥️ Service Version & OS Detection

### كشف الـ Version بس
```bash
nmap -sS -Pn -T4 -p- -sV 10.4.2.205
```

### كشف الـ OS
```bash
nmap -sS -Pn -T4 -p- -sV -O --osscan-guess 10.4.2.205
```

### كشف الـ Version بدقة عالية + OS
```bash
nmap -sS -Pn -T4 -p- -sV --version-intensity 8 -O --osscan-guess 10.4.2.205
```

| Flag | المعنى |
|------|--------|
| `-sV` | كشف version الـ services |
| `-O` | كشف نوع الـ OS |
| `--osscan-guess` | تخمين الـ OS بنسبة مئوية |
| `--version-intensity 8` | أعلى دقة لكشف الـ version |

---

## 📜 Nmap Scripting Engine (NSE)

### استخدام الـ Default Scripts
```bash
nmap -sS -sV -sC -p- -T4 10.2.4.224
```

### تشغيل Script معين
```bash
nmap -sS -sV --script=mongodb-info -p- -T4 10.2.4.224

# أكتر من script
nmap -sS -sV --script=mongodb-databases,mongodb-info -p- -T4 10.2.4.224
```

### تشغيل كل scripts فئة معينة (wildcard)
```bash
nmap -sS -sV --script=ftp-* -p21 -T4 10.2.4.224
```

### Aggressive Scan (كل حاجة مع بعض)
```bash
nmap -sS -A -p- -T4 10.2.4.320
```
> `-A` = OS Detection + Version Detection + Script Scanning معاً

### فحص نوع Script قبل تشغيله
```bash
nmap --script-help=mongodb-databases
```

| Flag | المعنى |
|------|--------|
| `-sC` | تشغيل الـ default scripts |
| `--script=` | تشغيل script بعينه |
| `-A` | Aggressive scan شامل |

---

## 🛡️ Firewall Detection & IDS Evasion

### كشف لو الـ Port مفلتر أو لا
```bash
nmap -Pn -sA -p445,3389 10.4.27.83
```
> `-sA` = ACK Scan لتحديد filtered / unfiltered

### تفتيت الـ Packets (Fragmentation)
```bash
nmap -sS -Pn -p80,445,8080 -f 10.4.27.83
```
> `-f` = تقسيم الـ packets (default: 2 fragments)

### ⭐ أقوى Command لتخطي الـ Firewall وIDS
```bash
nmap -Pn -sS -sV -p445,3389 -f --data-length 200 -g 53 -D 10.10.23.1,10.10.23.2 <Target_IP>
```

#### مثال حقيقي:
```bash
nmap -Pn -sS -sV -p3306 -f --data-length 200 -g 53 -D 192.173.18.1,192.173.18.2 192.173.18.3
```

| Flag | المعنى |
|------|--------|
| `-sA` | ACK Scan لفحص الـ Firewall |
| `-f` | تفتيت الـ packets |
| `--data-length 200` | إضافة data عشوائية للـ packets |
| `-D` | Decoy Scan (يظهر كأن IPs تانية بتعمل scan) |
| `-g 53` | تحديد source port |

---

## ⚡ Optimizing Nmap Scans

### Host Timeout
```bash
nmap -sS -Pn -F --host-timeout 5s 10.5.2.215
```
> لو السيرفر مردش في 5 ثواني، يعدي للـ target الجاي

### تأخير بين الـ Packets
```bash
nmap -sS -Pn -F --scan-delay 15s 10.5.2.215
```
> مفيد لتخطي الـ IDS اللي بتحدد rate الـ packets

| Flag | المعنى |
|------|--------|
| `--host-timeout` | أقصى وقت انتظار للـ host |
| `--scan-delay` | تأخير بين كل packet |

> [!tip] الـ Timing Templates أحسن من التحديد اليدوي: `-T1` (بطيء جداً) → `-T5` (أسرع ما يكون)

---

## 💾 Nmap Output & Metasploit Integration

### حفظ النتيجة في Metasploit

```bash
# 1. ابدأ PostgreSQL
service postgresql start

# 2. افتح Metasploit
msfconsole

# 3. عمل workspace جديد
workspace -a pentest_1

# 4. استورد ملف الـ nmap (لازم يكون .xml)
db_import <FILE_NAME>
```

> [!warning] لو ظهرت مشكلة "Database Not Connected":
> ```bash
> sudo msfdb reinit
> ```
> وكرر الخطوات من الأول

### استخدام nmap جوا Metasploit
```bash
db_nmap -sS -sV -sC -Pn -F 10.2.2.123
```
> النتيجة بتتحفظ تلقائياً في الـ Metasploit database

---

## 🗂️ Quick Reference - أهم الـ Commands

```bash
# Host Discovery
fping -a -g 10.10.23.0/24
nmap -sn -PS21,22,25,80,443,3389,8080 -T4 -PU137,138 10.0.0.0/24

# Full Port Scan
nmap -Pn -p- -T4 -sV -sC 10.0.0.1

# OS + Version Detection
nmap -sS -Pn -T4 -p- -sV --version-intensity 8 -O --osscan-guess 10.0.0.1

# Aggressive Scan
nmap -sS -A -p- -T4 10.0.0.1

# IDS/Firewall Evasion
nmap -Pn -sS -sV -p445,3389 -f --data-length 200 -g 53 -D DECOY1,DECOY2 TARGET
```

---

## 🔗 Related Notes

- [[eJPT - Course 1 - Introduction]]
- [[eJPT - Course 3 - Vulnerability Assessment]]
- [[Nmap Cheatsheet]]
- [[Metasploit Basics]]

---

*Last Updated: 2025 | Source: eJPT Course 2 Notes*
