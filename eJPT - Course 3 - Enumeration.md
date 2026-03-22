# eJPT - Course 3: Assessment Methodologies - Enumeration

#eJPT #enumeration #metasploit #nmap #pentest

---

## 📌 Overview

```
Course 3 Topics:
├── Port Scanning with Metasploit Auxiliary
├── FTP Enumeration
├── SMB Enumeration
├── Web Server Enumeration
├── MySQL Enumeration
├── SSH Enumeration
└── SMTP Enumeration
```

---

## 🚀 إعداد Metasploit (خطوات أساسية لكل Section)

```bash
service postgresql start     # تشغيل قاعدة البيانات
msfconsole                   # فتح Metasploit
workspace -a <NAME>          # إنشاء workspace جديد
```

### تحديد الـ Target عالمياً (مش محتاج تكررها)
```bash
setg RHOSTS 192.168.1.2
setg RHOST  192.168.1.2
```

---

## 🔌 Port Scanning with Metasploit Auxiliary

```bash
search portscan
use auxiliary/scanner/portscan/tcp
show options
run
```

### Pivoting (الوصول لـ Network داخلية عبر جهاز مخترق)

> [!important] لو اخترقت PC1 وعايز تعمل scan لـ PC2 جوا الـ Internal Network:
> ```bash
> run autoroute -s <IP_OF_PC2>
> ```

---

## 📁 FTP Enumeration (Port 21)

### البحث عن الـ Modules
```bash
search type:auxiliary name:ftp
```

### الـ Modules المستخدمة

| Module | الاستخدام |
|--------|-----------|
| `auxiliary/scanner/ftp/ftp_version` | معرفة الـ version |
| `auxiliary/scanner/ftp/ftp_login` | Brute-force على الـ credentials |
| `auxiliary/scanner/ftp/anonymous` | فحص Anonymous login |

### Wordlists جاهزة في Metasploit
```
/usr/share/metasploit-framework/data/wordlists/common_users.txt
/usr/share/metasploit-framework/data/wordlists/unix_passwords.txt
```

### الاتصال بـ FTP
```bash
ftp demo.ine.local
```

---

## 🖥️ SMB Enumeration (Port 445)

### الـ Modules المستخدمة بالترتيب

```bash
use auxiliary/scanner/smb/smb_version      # 1. كشف الـ Version
use auxiliary/scanner/smb/smb_enumusers    # 2. Enum المستخدمين
use auxiliary/scanner/smb/smb_enumshares   # 3. Enum الـ Shares
use auxiliary/scanner/smb/smb_login        # 4. Brute-force
```

### الاتصال بـ SMB عبر smbclient

```bash
# عرض الـ Shares مع credentials
smbclient -L \\\\target.ine.local\\ -U admin

# عرض الـ Shares بدون password (anonymous)
smbclient -L target.ine.local -N

# الدخول على Share معين بـ Anonymous
smbclient //demo.ine.local/Downloads -N

# الدخول على Share معين بـ credentials
smbclient \\\\target.ine.local\\Shared2$ -U rooty
```

---

## 🌐 Web Server Enumeration (Port 80/443)

### الـ Modules المستخدمة

| Module | الاستخدام |
|--------|-----------|
| `auxiliary/scanner/http/http_version` | كشف الـ Version |
| `auxiliary/scanner/http/http_header` | فحص الـ Headers |
| `auxiliary/scanner/http/robots_txt` | تحميل ملف robots.txt |
| `auxiliary/scanner/http/dir_scanner` | Directory Enumeration |
| `auxiliary/scanner/http/files_dir` | File Enumeration |
| `auxiliary/scanner/http/http_login` | Brute-force |
| `auxiliary/scanner/http/apache_userdir_enum` | User Enum على Apache |
| `auxiliary/scanner/http/http_put` | فحص رفع الملفات (PUT method) |
| `auxiliary/scanner/http/brute_dirs` | Brute-force على الـ Directories |
| `auxiliary/scanner/http/dir_listing` | فحص Directory Listing |

### مثال: فحص رفع الملفات
```bash
use auxiliary/scanner/http/http_put
set RHOSTS victim-1
set PATH /data
set FILENAME test.txt
set FILEDATA "Welcome To AttackDefense"
run
```

---

## 🗄️ MySQL Enumeration (Port 3306)

### البحث عن الـ Modules
```bash
search type:auxiliary name:mysql
```

### الـ Modules المستخدمة

| Module | الاستخدام |
|--------|-----------|
| `auxiliary/scanner/mysql/mysql_version` | كشف الـ Version |
| `auxiliary/scanner/mysql/mysql_login` | Brute-force (جرب root أولاً) |
| `auxiliary/admin/mysql/mysql_enum` | Enumeration بعد login |
| `auxiliary/admin/mysql/mysql_sql` | تنفيذ SQL Statements |
| `auxiliary/scanner/mysql/mysql_schemadump` | استخراج الـ Schema |
| `auxiliary/scanner/mysql/mysql_file_enum` | Enum الملفات |
| `auxiliary/scanner/mysql/mysql_hashdump` | استخراج الـ Hashes |
| `auxiliary/scanner/mysql/mysql_writable_dirs` | فحص المجلدات القابلة للكتابة |

> [!tip] في MySQL ابدأ دايماً بـ `root` كـ username في الـ Brute-force

### الاتصال بـ MySQL خارج Metasploit
```bash
mysql -h 192.156.324.53 -u root -p
```

| Flag | المعنى |
|------|--------|
| `-h` | الـ hostname |
| `-u` | الـ username |
| `-p` | الـ password |

> [!tip] لو عايز معلومات عن أي module اكتب `info` جوا msfconsole

---

## 🔐 SSH Enumeration (Port 22)

### الـ Modules المستخدمة

| Module | الاستخدام |
|--------|-----------|
| `auxiliary/scanner/ssh/ssh_version` | كشف الـ Version |
| `auxiliary/scanner/ssh/ssh_login` | Brute-force |
| `auxiliary/scanner/ssh/ssh_enumusers` | User Enumeration |

> [!important] لو `ssh_login` لقى credentials صح، هيفتح Shell Session تلقائياً!
> ```bash
> /bin/bash -i    # لتحسين الـ Shell
> ```

---

## 📧 SMTP Enumeration (Port 25 / 465 / 587)

**SMTP** = Simple Mail Transfer Protocol → نقل الإيميلات

### الـ Modules المستخدمة

| Module | الاستخدام |
|--------|-----------|
| `auxiliary/scanner/smtp/smtp_version` | كشف الـ Version |
| `auxiliary/scanner/smtp/smtp_enum` | User Enumeration |

### التفاعل مع SMTP يدوياً عبر Netcat/Telnet

```bash
nc <target> 25
# أو
telnet <target> 25
```

### أهم الـ SMTP Commands

| Command | الاستخدام |
|---------|-----------|
| `EHLO domain` | تعريف نفسك + عرض الـ Capabilities |
| `HELO domain` | تعريف نفسك (قديم) |
| `VRFY username` | التحقق من وجود مستخدم |
| `MAIL FROM:<email>` | تحديد المرسل |
| `RCPT TO:<user>` | تحديد المستقبل |
| `DATA` | بداية كتابة الإيميل |
| `.` | نهاية الإيميل |
| `QUIT` | إنهاء الاتصال |

### ⭐ إرسال Fake Mail عبر Telnet (مثال كامل)

```
HELO attacker.local
MAIL FROM:<attacker@test.com>
RCPT TO:<root>
DATA
Subject: Test Mail

Hello root,
This is a test email.
.
QUIT
```

---

## 🗂️ Quick Reference - كل الـ Modules

### FTP
```
auxiliary/scanner/ftp/ftp_version
auxiliary/scanner/ftp/ftp_login
auxiliary/scanner/ftp/anonymous
```

### SMB
```
auxiliary/scanner/smb/smb_version
auxiliary/scanner/smb/smb_enumusers
auxiliary/scanner/smb/smb_enumshares
auxiliary/scanner/smb/smb_login
```

### HTTP
```
auxiliary/scanner/http/http_version
auxiliary/scanner/http/http_header
auxiliary/scanner/http/robots_txt
auxiliary/scanner/http/dir_scanner
auxiliary/scanner/http/files_dir
auxiliary/scanner/http/http_login
auxiliary/scanner/http/apache_userdir_enum
auxiliary/scanner/http/http_put
auxiliary/scanner/http/brute_dirs
auxiliary/scanner/http/dir_listing
```

### MySQL
```
auxiliary/scanner/mysql/mysql_version
auxiliary/scanner/mysql/mysql_login
auxiliary/admin/mysql/mysql_enum
auxiliary/admin/mysql/mysql_sql
auxiliary/scanner/mysql/mysql_schemadump
auxiliary/scanner/mysql/mysql_file_enum
auxiliary/scanner/mysql/mysql_hashdump
auxiliary/scanner/mysql/mysql_writable_dirs
```

### SSH
```
auxiliary/scanner/ssh/ssh_version
auxiliary/scanner/ssh/ssh_login
auxiliary/scanner/ssh/ssh_enumusers
```

### SMTP
```
auxiliary/scanner/smtp/smtp_version
auxiliary/scanner/smtp/smtp_enum
```

---

## 🔗 Related Notes

- [[eJPT - Course 2 - Footprinting & Scanning]]
- [[eJPT - Course 4 - Vulnerability Assessment]]
- [[Metasploit Basics]]
- [[Nmap Cheatsheet]]

---

*Last Updated: 2025 | Source: eJPT Course 3 Notes*
