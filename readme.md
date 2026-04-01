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
├── inventories/
│   ├── hosts
│   └── group_vars/
├── playbooks/
│   ├── site.yml
│   └── test.yml
├── roles/
│   └── conf_base/
├── files/
├── templates/
└── README.md
```

### 📌 Description

- **inventories/** → hosts and group definitions  
- **playbooks/** → main automation logic  
- **roles/** → modular and reusable components  
- **files/** → static files  
- **templates/** → dynamic templates (Jinja2)  

---

## 🧠 Topics covered

This repository includes the main topics from the course:

- Ansible installation and configuration  
- Playbooks and task automation  
- Roles creation and usage  
- Jinja2 templating  
- Variables management  
- Ansible Vault (security)  
- Molecule (testing)  
- Ansible Galaxy (reusability)  
- AWX integration  

The course also includes real-world scenarios such as automating full environments (e.g., LAMP stack), reinforcing Infrastructure as Code (IaC) concepts.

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
inventories/hosts
```

Example:

```ini
[webservers]
server1 ansible_host=192.168.0.10

[db]
server2 ansible_host=192.168.0.20
```

---

### 3. Run a playbook

```bash
ansible-playbook -i inventories/hosts playbooks/site.yml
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

- [ ] AWX integration  
- [ ] Use Ansible Vault in production  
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