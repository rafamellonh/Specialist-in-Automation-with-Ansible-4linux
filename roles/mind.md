# Mapa mental — Estrutura de uma Role no Ansible

## Role Ansible
Uma **role** é uma forma de organizar automações no Ansible, separando arquivos por finalidade para facilitar:
- reutilização
- manutenção
- leitura
- padronização

---

## Estrutura principal de uma role

### defaults/
**Função:** armazenar variáveis padrão da role.

- Contém normalmente o arquivo:
  - `main.yml`
- Guarda valores com **baixa prioridade**
- Pode ser sobrescrito por:
  - `group_vars`
  - `host_vars`
  - variáveis passadas no playbook
  - `extra-vars`

**Exemplo de uso:**
- porta padrão de aplicação
- caminho padrão de instalação
- nome de serviço

**Ideia principal:**  
> "Valores padrão que a role usa se nada for informado."

---

### files/
**Função:** armazenar arquivos estáticos que serão copiados para os hosts.

- Usado com módulos como:
  - `copy`
- Arquivos aqui **não são processados por template**
- Vai exatamente como está

**Exemplo de uso:**
- scripts `.sh`
- binários
- certificados
- arquivos de configuração prontos
- pacotes `.rpm` ou `.deb`

**Ideia principal:**  
> "Arquivos fixos, sem variáveis Jinja2."

---

### handlers/
**Função:** definir handlers da role.

- Contém normalmente:
  - `main.yml`
- Handlers executam apenas quando são **notificados**
- Muito usados para:
  - reiniciar serviço
  - recarregar daemon
  - reiniciar nginx/apache/mysql

**Exemplo de uso:**
- `Restart nginx`
- `Reload systemd`
- `Restart sshd`

**Ideia principal:**  
> "Ações disparadas apenas quando alguma task muda algo."

---

### meta/
**Função:** definir metadados da role.

- Contém normalmente:
  - `main.yml`
- Usado para informar:
  - autor
  - descrição
  - licença
  - plataformas suportadas
  - dependências de outras roles

**Exemplo de uso:**
- declarar que essa role depende de outra role
- informar compatibilidade com Ubuntu, RHEL, Debian

**Ideia principal:**  
> "Informações sobre a role e suas dependências."

---

### tasks/
**Função:** armazenar as tarefas principais da role.

- Contém normalmente:
  - `main.yml`
- É o coração da role
- Aqui ficam as tasks executadas quando a role é chamada
- Pode incluir outros arquivos com:
  - `include_tasks`
  - `import_tasks`

**Exemplo de uso:**
- instalar pacote
- criar diretório
- copiar arquivo
- iniciar serviço

**Ideia principal:**  
> "O que a role realmente faz."

---

### templates/
**Função:** armazenar arquivos de template com Jinja2.

- Usado com módulo:
  - `template`
- Permite variáveis dinâmicas dentro do arquivo

**Exemplo de uso:**
- `nginx.conf.j2`
- `httpd.conf.j2`
- `app.env.j2`

**Diferença para `files/`:**
- `files/` = arquivo estático
- `templates/` = arquivo dinâmico com variáveis

**Ideia principal:**  
> "Arquivos que serão renderizados com valores variáveis."

---

### vars/
**Função:** armazenar variáveis da role com prioridade mais alta que `defaults`.

- Contém normalmente:
  - `main.yml`
- Usado para variáveis mais "fixas"
- Não é ideal para valores que o usuário deve sobrescrever com frequência

**Exemplo de uso:**
- nomes internos usados pela role
- listas de pacotes por sistema operacional
- parâmetros que quase nunca mudam

**Ideia principal:**  
> "Variáveis internas da role, menos flexíveis que defaults."

---

## Pastas opcionais que também podem existir

### tests/
**Função:** armazenar testes da role.

- Pode conter:
  - inventário de teste
  - playbook de teste
- Muito usado quando a role será publicada no Ansible Galaxy

**Exemplo de arquivos:**
- `inventory`
- `test.yml`

**Ideia principal:**  
> "Ambiente simples para validar a role."

---

### library/
**Função:** armazenar módulos customizados do Ansible.

- Usado quando você cria seu próprio módulo em Python ou outra linguagem suportada
- Não é comum em roles simples

**Ideia principal:**  
> "Módulos personalizados da role."

---

### module_utils/
**Função:** armazenar utilitários usados por módulos customizados.

- Normalmente acompanha `library/`
- Também é menos comum em ambientes iniciais

**Ideia principal:**  
> "Funções auxiliares para módulos personalizados."

---

### lookup_plugins/
**Função:** armazenar plugins de lookup personalizados.

- Permite buscar dados de forma customizada
- Uso mais avançado

**Ideia principal:**  
> "Plugins extras para consultar dados."

---

### filter_plugins/
**Função:** armazenar filtros Jinja2 personalizados.

- Permite criar filtros próprios para transformar dados
- Muito útil em automações mais avançadas

**Exemplo:**
- formatar strings
- transformar listas
- validar dados

**Ideia principal:**  
> "Filtros personalizados para templates e variáveis."

---

## Resumo rápido

### tasks
Executa as tarefas principais

### handlers
Reage a mudanças notificadas

### templates
Guarda arquivos dinâmicos com Jinja2

### files
Guarda arquivos estáticos

### vars
Variáveis internas com maior prioridade

### defaults
Variáveis padrão com menor prioridade

### meta
Metadados e dependências da role

### tests
Testes da role

### library / module_utils / plugins
Extensões avançadas

---

## Exemplo visual da estrutura

```text
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    ├── files/
    │   └── script.sh
    ├── handlers/
    │   └── main.yml
    ├── meta/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── templates/
    │   └── nginx.conf.j2
    ├── vars/
    │   └── main.yml
    └── tests/
        ├── inventory
        └── test.yml
