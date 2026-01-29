# Ansible AWS EC2 Dynamic Inventory & Instance Lifecycle Management

**Author:** Bareera Mushthak  
**LinkedIn:** https://www.linkedin.com/in/bareera-mushthak

---

## 📌 Project Overview

This project demonstrates **end-to-end AWS EC2 lifecycle management using Ansible with Dynamic Inventory**.

It automates the creation, management, and shutdown of EC2 instances on AWS while following **DevOps best practices** such as idempotency, secure credential handling, and inventory automation.

### What this project demonstrates

- Launching multiple EC2 instances (Amazon Linux & Ubuntu)
- Dynamic inventory management using `add_host`
- OS-based shutdown using Ansible facts (`os_family`)
- Secure AWS credential storage using **Ansible Vault**
- Optional instance shutdown using a **static inventory**
- Idempotent playbook execution (safe to run multiple times)

This project is ideal for **learning Ansible with AWS**, understanding EC2 lifecycle automation, and showcasing practical DevOps skills.

---

## 1. Prerequisites

Make sure the following are available on your control node:

* AWS account with EC2 permissions
* Python 3
* Ansible installed
* AWS Python SDK (`boto3`)
* SSH key pair for EC2 access (example: `ansible-key.pem`)

### Install Required Ansible Collection

```bash
ansible-galaxy collection install amazon.aws
```

### Install boto3

```bash
pip install boto3
```

---

## 2. Project Directory Structure

```
mini-project/
│
├── ec2_create.yaml        # Main playbook (create + dynamic inventory + shutdown)
├── ec2_stop.yaml          # Optional playbook to stop instances later
├── inventory.ini          # Static inventory (optional)
├── vault.pass             # Vault password file (DO NOT COMMIT)
├── group_vars/
│   └── all/
│       └── pass.yml       # AWS credentials (encrypted)
├── README.md
└── .ssh/
    └── ansible-key.pem    # SSH private key
```

---

## 3. Setup Ansible Vault (Secure AWS Credentials)

### Step 1: Create Vault Password File

```bash
openssl rand -base64 2048 > vault.pass
```

---

### Step 2: Create Encrypted Credentials File

```bash
ansible-vault create group_vars/all/pass.yml --vault-password-file vault.pass
```

Add the following inside the file:

```yaml
ec2_access_key: <YOUR_AWS_ACCESS_KEY>
ec2_secret_key: <YOUR_AWS_SECRET_KEY>
```

Save and exit.
The file is now **encrypted**.

---

### Step 3: Verify Vault (Optional)

```bash
ansible-vault view group_vars/all/pass.yml --vault-password-file vault.pass
```

---

## 4. Main Playbook: `ec2_create.yaml`

This playbook performs **two plays**:

### 🔹 Play 1: Create EC2 Instances

* Launches **3 EC2 instances**

  * 1 Amazon Linux (RedHat family)
  * 2 Ubuntu (Debian family)
* Ensures instances are in `running` state
* Fetches public IPs
* Adds instances to **dynamic inventory group `launched`**
* Disables SSH host key verification

Key snippet:

```yaml
ansible_ssh_common_args: '-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null'
```

---

### 🔹 Play 2: Shutdown Instances (OS-based)

* Uses dynamic inventory group `launched`
* Gathers facts
* Shuts down instances **based on OS family**

Example:

```yaml
- name: Shutdown Ubuntu instances only
  command: /sbin/shutdown -t now
  when: ansible_facts['os_family'] == "Debian"
```

---

### Run the Main Playbook

```bash
ansible-playbook ec2_create.yaml --vault-password-file vault.pass
```

---

## 5. Separate Stop Playbook (Optional)

Use this if instances are already running and you **don’t want to recreate them**.

### Static Inventory (`inventory.ini`)

```ini
[launched]
ec2-51-20-XX-XX.eu-north-1.compute.amazonaws.com ansible_user=ubuntu ansible_ssh_private_key_file=/home/user/.ssh/ansible-key.pem
ec2-16-16-XX-XX.eu-north-1.compute.amazonaws.com ansible_user=ec2-user ansible_ssh_private_key_file=/home/user/.ssh/ansible-key.pem
```

---

### Stop Playbook (`ec2_stop.yaml`)

```yaml
- hosts: launched
  become: true
  tasks:
    - name: Shutdown Ubuntu instances
      command: /sbin/shutdown -t now
      when: ansible_facts['os_family'] == "Debian"

    - name: Shutdown Amazon Linux instances
      command: /sbin/shutdown -t now
      when: ansible_facts['os_family'] == "RedHat"
```

---

### Run Stop Playbook

```bash
ansible-playbook -i inventory.ini ec2_stop.yaml
```

---

## 6. Execution Flow (Very Important)

### First Run

* Instances are **created**
* Added to dynamic inventory
* Selected OS instances are shut down

### Second Run

* If an instance was stopped or deleted manually:

  * `state: running` **recreates or restarts it**
* Playbook always enforces **desired state**

➡️ This is **Ansible idempotency in action**

---

## 7. Notes & Best Practices

1. **Dynamic Inventory**

   * No manual inventory needed for new instances

2. **Host Key Errors**

   * Solved using `ansible_ssh_common_args`

3. **OS Detection**

   * Ubuntu → `Debian`
   * Amazon Linux → `RedHat`

4. **To Permanently Delete Instances**
   Change:

```yaml
state: absent
```

5. **Security**

   * Never commit `vault.pass`
   * Rotate AWS keys regularly
   * Use IAM least privilege

---

## 8. Learning Outcome

This project covers:

* Ansible + AWS EC2 automation
* Dynamic inventory usage
* Vault-secured credentials
* OS-aware task execution
* Real-world DevOps patterns

---


