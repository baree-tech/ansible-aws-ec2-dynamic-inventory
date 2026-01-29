
---

# Ansible EC2 Instance Management

This repository contains **Ansible playbooks** to create, manage, and stop EC2 instances on AWS. It includes:

* Creating multiple EC2 instances (Ubuntu and Amazon Linux).
* Adding instances to a dynamic inventory.
* Shutting down instances based on OS type.
* Separate playbook to stop instances using a static inventory (`.ini`).

This setup is useful for **learning Ansible with AWS**, automating EC2 lifecycle, and understanding dynamic inventory management.

---

## **1. Prerequisites**

* AWS account with access key and secret key.
* Ansible installed (`ansible-core` or `ansible` with `amazon.aws` collection).

  ```bash
  ansible-galaxy collection install amazon.aws
  ```
* boto3 installed on control node

  ```bash
  pip install boto3
  ```

* SSH key pair for passwordless login to EC2 (e.g., `ansible-key.pem`).
* Python 3 installed on your control machine.
* IAM permissions for EC2 creation and management.

---

## **2. Project Directory Structure

```
mini-project/
│
├── ec2_create.yaml       # Main playbook to create EC2 instances & add to inventory
├── ec2_stop.yaml         # Optional playbook to stop EC2 instances
├── inventory.ini         # Static inventory for stopped instances
├── vault.pass            # Vault password file (keep secure)
├── group_vars/
│   └── all/
│       └── pass.yml      # Contains AWS credentials (encrypted with Vault)
├── README.md
└── .ssh/
    └── ansible-key.pem   # Private key for SSH access to EC2
```
---
## **3. Setup Vault
 * create a password for vault
  ```
  openssl rand -base64 2048 > vault.pass
  ```
  * Add AWS credentials using below vault command
  ```
  ansible-vault create group_vars/all/pass.yml --vault-password-file vault.pass
  ```
  Provide access key and secret key
  ec2_access_key: <YOUR ACCESS KEY>
  ec2_secret_key: <YOUR SECRET KEY>

## **4. Main Playbook: `ec2_create.yml`**

This playbook **creates 3 EC2 instances**, shows their public IPs, adds them to a dynamic inventory, and **shuts down instances based on OS type**.

### **Key Sections**

* **Play 1: Launch EC2 Instances**

  * Loops through a list of instances (Amazon Linux or Ubuntu).
  * Sets `state: running` to ensure instances exist.
  * Adds instances to **dynamic inventory** using `add_host`.
  * Disables SSH host key verification:

    ```yaml
    ansible_ssh_common_args: '-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null'
    ```

* **Play 2: Shutdown Instances**

  * Uses dynamic inventory group `launched`.
  * Shuts down Ubuntu (`Debian`) or Amazon Linux (`RedHat`) instances selectively:

    ```yaml
    - name: Shutdown Ubuntu instances only
      ansible.builtin.command: /sbin/shutdown -t now
      when: ansible_facts['os_family'] == "Debian"
    ```

### **Example Run**

```bash
ansible-playbook ec2_launch_shutdown.yml -e "ec2_access_key=XXXX ec2_secret_key=YYYY"
```

---

## **5. Separate Stop Playbook**

If you want to **stop instances later** without recreating them:

* **Inventory (`ec2_stop.ini`)**

```ini
[launched]
ec2-18-232-XX-XX.compute-1.amazonaws.com ansible_user=ubuntu ansible_ssh_private_key_file=/home/user/ansible-key.pem
ec2-3-25-XX-XX.compute-1.amazonaws.com ansible_user=ec2-user ansible_ssh_private_key_file=/home/user/ansible-key.pem
```

* **Playbook (`ec2_stop.yml`)**

```yaml
- hosts: launched
  become: true
  tasks:
    - name: Shutdown Ubuntu instances
      ansible.builtin.command: /sbin/shutdown -t now
      when: ansible_facts['os_family'] == "Debian"

    - name: Shutdown RedHat instances
      ansible.builtin.command: /sbin/shutdown -t now
      when: ansible_facts['os_family'] == "RedHat"
```

### **Run Stop Playbook**

```bash
ansible-playbook -i ec2_stop.ini ec2_stop.yml
```

---

## **6. Notes & Tips**

1. **Idempotency**

   * EC2 instances will be **recreated if deleted manually**, because `state: running` is enforced.
   * Playbook ensures desired state: 3 instances always exist.

2. **Dynamic Inventory**

   * The main playbook adds instances to the `launched` group dynamically, so you don’t need a separate inventory for new instances.

3. **Host Key Verification**

   * To avoid SSH errors, `ansible_ssh_common_args` disables strict host key checking.

4. **OS-specific Shutdown**

   * Uses `ansible_facts['os_family']` to distinguish Ubuntu (`Debian`) and Amazon Linux (`RedHat`) for selective shutdown.

5. **Cleanup**

   * To remove instances completely:

     ```yaml
     state: absent
     ```

---

## **7. Optional: Variables File (`vars.yml`)**

```yaml
ec2_access_key: "YOUR_ACCESS_KEY"
ec2_secret_key: "YOUR_SECRET_KEY"
ssh_key_path: "/home/user/.ssh/ansible-key.pem"
region: "eu-north-1"
```

---

✅ This README makes your project **self-explanatory** and easy to understand for GitHub or personal use.

---

If you want, I can also make a **visual flow diagram** showing:

* **Play 1: Launch → Add to inventory → Shutdown**
* **Play 2: Stop using static inventory**

This will make it even easier to understand at a glance.

Do you want me to make that diagram too?
