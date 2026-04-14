# Connecting airlab to gcloud: Cross-Project Migration Guide

This guide details the "Key-Inject" methodology for migrating AI projects between local environments, Google Cloud (GCP) A100 instances, and the **airlab** server (`161.6.60.26`).

## 🚀 The Scenario
You have developed a project on a high-cost GCP A100 instance and want to migrate the code, Git history, and large datasets (e.g., 7,000+ samples) to the permanent **airlab** server for long-term training.

## 🛠 Prerequisites
- **Local/Source Machine**: A machine with `gcloud` installed and the project data.
- **Target Machine**: airlab server (`161.6.60.26`).
- **Permissions**: `dsoc@2026` password for the `airlab` user.

---

## 🏗 Step 1: Non-Interactive Authentication (SSH Key Injection)
To automate transfers and avoid PTY errors, install a temporary SSH key on airlab from your source machine.

```python
# scripts/setup_ssh_key.py (Run locally)
import paramiko

host = "161.6.60.26"
user = "airlab"
password = "dsoc@2026"
pub_key = "PASTE_YOUR_PUBLIC_KEY_HERE"

ssh = paramiko.SSHClient()
ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
ssh.connect(host, username=user, password=password)
ssh.exec_command('mkdir -p ~/.ssh && chmod 700 ~/.ssh')
ssh.exec_command(f"echo '{pub_key}' >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys")
```

---

## 📦 Step 2: Full Project Packaging
Instead of cloning from GitHub (which requires interactive auth on the remote), package the **entire local state** including the `.git` folder.

```bash
# On source machine
tar -czf full_project_backup.tar.gz .
```

---

## 🚚 Step 3: Secure Migration
Transfer the package using the newly installed SSH key.

```bash
# On source machine
scp -i ./your_key -o StrictHostKeyChecking=no full_project_backup.tar.gz airlab@161.6.60.26:~/
```

---

## 🏗 Step 4: Remote Reconstruction
SSH into airlab and unpack.

```bash
# On source machine
ssh -i ./your_key airlab@161.6.60.26 "mkdir -p My-Project && mv ~/full_project_backup.tar.gz My-Project/ && cd My-Project && tar -xzf full_project_backup.tar.gz"
```

## ✅ Benefits
1.  **Non-Interactive**: Works within AI agents and automation scripts.
2.  **Auth-Bypass**: No need to configure GitHub PATs on the remote server.
3.  **State-Preserving**: Keeps all Git history, processed data, and local scripts intact.

---
*Created for the AI-NWS Project Team.*
