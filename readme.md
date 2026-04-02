# 🚀 Specialist in Automation with Ansible (4Linux)

This repository contains studies, hands-on labs, and projects developed during the  
**Specialist in Automation with Ansible** course by 4Linux.

The goal is to consolidate knowledge in infrastructure automation using Ansible, applying real-world concepts with a practical and project-oriented approach.

---

## 🎓 About the course

This project is based on the training:

➡️ Specialist in Automation with Ansible – 4Linux

The course focuses on teaching infrastructure automation in a practical way, using Ansible to manage configurations in Linux and enterprise environments.

It covers scenarios ranging from small environments to large-scale infrastructures, ensuring scalability, standardization, and automation best practices.

---

## 🎯 Repository goals

- Consolidate knowledge acquired during the course  
- Build reusable playbooks  
- Structure roles following best practices  
- Simulate real-world environments  
- Improve automation and DevOps skills  

---

## 🧱 Project structure

```bash
.
├── awx/
├── files/
├── group_vars/
├── modules/
├── others/
├── playbooks/
├── private_key/
├── roles/
│   ├── balancer/
│   ├── conf_base/
│   ├── monitoring/
│   ├── mysql_server/
│   ├── nfs_server/
│   └── web_server/
├── venv/
├── inventory
├── inventory-awx
├── ansible.cfg
└── README.md
```

### 📌 Description

- **awx/** → AWX configs and documentation  
- **files/** → static files  
- **group_vars/** → group variables  
- **modules/** → modular playbooks  
- **others/** → notes, docs, and exercises  
- **playbooks/** → main automation logic  
- **private_key/** → SSH keys (lab only)  
- **roles/** → modular and reusable components  
- **inventory / inventory-awx** → environments definitions  

---

## 🌐 Inventory

```ini
[lb]
vm-ansible01 ansible_host=192.168.40.201

[webservers]
vm-ansible02 ansible_host=192.168.40.202
vm-ansible04 ansible_host=192.168.40.204

[db]
vm-ansible05 ansible_host=192.168.40.205

[linux:children]
lb
db
webservers

[windows]
vm-ansible03 ansible_host=192.168.40.203
```

---

## 🧠 Topics covered

This repository includes the main topics from the course:

- Ansible installation and configuration  
- Playbooks and task automation  
- Roles creation and usage  
- Jinja2 templating  
- Variables management  
- AWX integration  
- Multi-tier infrastructure automation (LB, Web, DB)  

---

## ⚙️ Requirements

- Linux (Ubuntu, RHEL, etc.)  
- Python 3  
- Ansible installed  
- Basic knowledge of Linux system administration  

---

## 🚀 How to use

### 1. Clone the repository

```bash
git clone https://github.com/rafamellonh/Specialist-in-Automation-with-Ansible-4linux.git
cd Specialist-in-Automation-with-Ansible-4linux
```

---

### 2. Configure inventory

Edit the file:

```bash
inventory
```

---

### 3. Run a playbook

```bash
ansible-playbook -i inventory playbooks/main.yml
```

---

## 🔐 Privilege Escalation (sudo)

```yaml
- hosts: all
  become: true
  tasks:
    - name: Install package
      apt:
        name: nginx
        state: present
```

---

## 🛠️ Technologies used

- Ansible  
- Linux (Ubuntu / RHEL)  
- SSH  
- YAML  
- Git  
- AWX  

---

## 📦 Best practices applied

- Role-based structure  
- Infrastructure as Code (IaC)  
- Reusable playbooks  
- Dynamic templating  
- Idempotent automation  
- Clear separation of concerns  

---

## 📚 Next steps

- [ ] Improve AWX integration  
- [ ] Use Ansible Vault  
- [ ] Dynamic inventory  
- [ ] Cloud integration (Azure / AWS)  
- [ ] CI/CD pipelines with Ansible  

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the project  
2. Create a branch  
3. Commit your changes  
4. Open a Pull Request  

---

## 👨‍💻 Author

Rafael Mello  
🔗 https://github.com/rafamellonh  

---

## ⭐ If this project helped you...

Give it a ⭐ on GitHub!