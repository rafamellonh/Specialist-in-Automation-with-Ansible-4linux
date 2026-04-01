# Instalação do Ansible e Configuração para Automação (Linux e Windows)

Este guia descreve:

* Instalação do **Ansible**
* Configuração de acesso **SSH para servidores Linux**
* Configuração de **Windows para automação via WinRM**
* Uso de **Ansible Vault para proteger senhas**

---

# 1. Instalar o Ansible (Linux)

No Ubuntu:

```bash
sudo apt update
sudo apt install ansible -y
```

Verificar instalação:

```bash
ansible --version
```

---

# 2. Criar chave SSH

Gerar chave SSH para automação:

```bash
ssh-keygen -b 2048 -t rsa -f ansible-key
```

Arquivos gerados:

```
ansible-key
ansible-key.pub
```

---

# 3. Copiar a chave pública para os servidores Linux

```bash
ssh-copy-id -i ansible-key.pub rafael@192.168.1.180
```

---

# 4. Validar no servidor remoto

Verifique se a chave foi adicionada corretamente:

```bash
cat ~/.ssh/authorized_keys
```

A chave pública deve estar presente neste arquivo.

---

# 5. Forçar uso da chave SSH no host Ansible

Edite o arquivo:

```bash
vim ~/.ssh/config
```

Adicione:

```
IdentityFile ~/.ssh/ansible-key
IdentitiesOnly yes
```

Isso força o SSH a usar apenas a chave privada configurada.

---

# 6. Instalar dependências para gerenciar Windows

Para automação em Windows, o Ansible utiliza **WinRM**.

Instale as bibliotecas necessárias:

```bash
pip install pywinrm
```

ou

```bash
pip install "pywinrm[credssp]"
```

---

# 7. Configurar Windows para receber automação

O projeto **Ansible fornece um script oficial** para configurar o WinRM automaticamente.

Execute no **PowerShell como Administrator**:

```powershell
iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/ansible/ansible-documentation/devel/examples/scripts/ConfigureRemotingForAnsible.ps1'))
```

Esse script:

* configura WinRM
* cria listeners
* ajusta firewall
* ativa autenticação necessária

---

# 8. Portas utilizadas

| Protocolo | Porta |
| --------- | ----- |
| HTTP      | 5985  |
| HTTPS     | 5986  |

---

# 9. Exemplo de Inventory para Windows

Arquivo `inventory`:

```ini
[windows]
win01 ansible_host=192.168.1.50

[windows:vars]
ansible_user=rafael
ansible_password="abc,123"
ansible_connection=winrm
ansible_winrm_transport=ntlm
ansible_port=5985
ansible_winrm_server_cert_validation=ignore
```

---

# 10. Testar conexão com Windows

Use o módulo **win_ping**:

```bash
ansible windows -i inventory -m win_ping
```

Resultado esperado:

```
win01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

# 11. Modo seguro com Ansible Vault (sudo)

Criar diretório de variáveis do grupo:

```bash
mkdir -p group_vars
```

Criar arquivo com o **mesmo nome do grupo no inventory**:

```bash
vim group_vars/linux.yml
```

Adicionar no arquivo:

```yaml
ansible_become: true
ansible_become_method: sudo
ansible_become_password: "abc,123"
```

---

# 12. Criptografar o arquivo com Ansible Vault

```bash
ansible-vault encrypt group_vars/linux.yml
```

---

# 13. Testar se a variável está sendo carregada

```bash
ansible linux -i inventory -m debug -a "var=ansible_become_password" --ask-vault-pass
```

Se funcionar corretamente, o Ansible irá descriptografar o vault e mostrar a variável.

---

# 14. Estrutura recomendada do projeto

```
ansible/
│
├─ inventory
│
├─ group_vars/
│   ├─ linux.yml
│   └─ windows.yml
│
└─ playbooks/
    └─ test.yml
```

---

# 15. Exemplo de Playbook para Windows

```yaml
- name: Test Windows
  hosts: windows
  tasks:

    - name: Test connection
      ansible.windows.win_ping:
```

Executar:

```bash
ansible-playbook -i inventory playbooks/test.yml
```

---

# 16. Boas práticas

✔ Usar **Ansible Vault** para proteger senhas
✔ Preferir **NTLM ou Kerberos** ao invés de Basic
✔ Usar **HTTPS (5986)** em ambientes de produção
✔ Separar variáveis em **group_vars**

---

# Referência

Documentação oficial:

https://docs.ansible.com/
