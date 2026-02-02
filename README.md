# Ansible Project 2 – Handlers & Idempotency

## 📌 Project Overview
This project demonstrates the importance of **Ansible handlers** and how they help achieve **idempotent and efficient automation**.

The project compares two approaches:
- ❌ Automation without handlers (bad practice)
- ✅ Automation with handlers (best practice)

For learning purposes, the Ansible controller itself is used as the managed node (`localhost`).

---

## 🛠️ Tools & Technologies
- Ansible
- Linux (Amazon Linux)
- AWS EC2
- YAML

---

## 📂 Project Structure
```text
ansible-handlers-idempotency/
├── inventory/
│   └── hosts
├── playbooks/
│   ├── without-handlers.yml
│   └── with-handlers.yml
└── README.md
```
###  🔴 Without Handlers (Bad Practice)
**Description**

- In this playbook, the Apache service restarts every time, even when there is no configuration change.

**Command:**
```
ansible-playbook -i inventory/hosts playbooks/without-handlers.yml

```
**Result**

- Service restarts on every execution

- changed status appears every time

- Inefficient for production environments

**Screenshot:**
![](/img/Screenshot%20(1051).png)

### 🟢 With Handlers (Best Practice)
**Description**

In this playbook, Apache restarts only when a configuration change occurs, using Ansible handlers.

**Command**
```
ansible-playbook -i inventory/hosts playbooks/with-handlers.yml
```
**Result**

- Service restarts only when needed

- Maintains idempotency

- Production-ready automation

**Screenshot:**
![](/img/Screenshot%20(1052).png)
![](/img/Screenshot%20(1053).png)

### 🧠 Key Learnings

- Difference between tasks and handlers

- Importance of idempotency in Ansible

- Avoiding unnecessary service restarts

- Writing efficient and maintainable playbooks

### 👨‍💻 Author

## Vivek Chopde

**Aspiring DevOps Engineer | Ansible | Linux | AWS | Automation**
