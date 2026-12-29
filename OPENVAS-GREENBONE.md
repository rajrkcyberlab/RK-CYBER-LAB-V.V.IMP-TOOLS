
# 🛡️ GREENBONE / OPENVAS

Greenbone OpenVAS is a vulnerability assessment solution used to identify security weaknesses in authorized systems.

## 🎯 Purpose
- Vulnerability assessment.
- Security configuration checking.
- Network asset assessment.
- Vulnerability reporting.
- Risk prioritization.
- Security remediation support.

## 💻 Installation (Kali Linux)

```bash
sudo apt update
sudo apt install gvm -y
```

## ⚙️ Initial Setup

```bash
sudo gvm-setup
```

## 🔍 Check Installation

```bash
sudo gvm-check-setup
```

## 🚀 Start Services

```bash
sudo gvm-start
```

## 🛑 Stop Services

```bash
sudo gvm-stop
```

## 📊 Dashboard

After setup, open the local web interface shown by the setup instructions.

## 🧪 Authorized Testing Workflow

1. Open Greenbone Dashboard.
2. Configure an authorized target.
3. Create a vulnerability scan task.
4. Run the scan.
5. Review detected vulnerabilities.
6. Prepare a remediation report.

## 🛡️ Security Guidelines

- Scan only authorized systems.
- Obtain permission before scanning.
- Avoid disrupting production systems.
- Keep vulnerability reports confidential.
- Fix critical vulnerabilities first.

## 🔗 Official Resources

- https://www.greenbone.net/
- https://github.com/greenbone
- https://www.kali.org/tools/gvm/

---
RK CYBER LAB | OPENVAS DOCUMENTATION
