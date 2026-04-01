# 🧠 Mapa Mental — Playbook Ansible (YAML)

## 📌 O que é um Playbook?
Um **playbook Ansible** é um arquivo `.yml` que define:

- quais hosts serão afetados
- quais tarefas serão executadas
- em que ordem
- com quais variáveis

👉 Ele funciona como um **orquestrador de automação**

---

# 🧱 Estrutura geral

```yaml
- name: Nome do play
  hosts: servidores
  become: yes

  vars:
  vars_files:
  pre_tasks:
  roles:
  tasks:
  handlers:
  post_tasks: