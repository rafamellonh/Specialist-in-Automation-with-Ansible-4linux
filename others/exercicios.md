ANSIBLE – SEMANA 1 – 50 EXERCÍCIOS (AD-HOC)

NÍVEL 1 – MUITO FÁCIL

1. Testar conectividade com todos os servidores usando o módulo ping.
2. Executar o comando uptime em todos os servidores.
    ansible linux -i inventory -m shell -a "uptime" --ask-vault-pas
    ansible windows -i inventory -m win_shell -a "(gcim win32_operatingsystem).lastbootuptime" --ask-vault-pass
3. Executar o comando hostname em todos os servidores.
    ansible linux -i inventory -m shell -a "hostname" --ask-vault-pas
    ansible windows -i inventory -m win_shell -a "hostname" --ask-vault-pass
4. Verificar uso de disco com df -h.
    ansible linux -i inventory -m shell -a "df -h" --ask-vault-pas
    ansible windows -i inventory -m win_shell -a "get-psdrive -psprovider filesystem" --ask-vault-pas  
5. Verificar memória com free -m.
    ansible linux -i inventory -m shell -a "free -h" --ask-vault-pass
    ansible windows -i inventory -m win_shell -a "[math]::Round((Get-CimInstance Win32_OperatingSystem).FreePhysicalMemory / 1MB,2)" --ask-vault-pass
6. Executar o comando whoami.
    ansible linux -i inventory -m shell -a "whoami" --ask-vault-pas
    ansible windows -i inventory -m win_shell -a "whoami" --ask-vault-pass
7. Executar o comando date.
    ansible linux -i inventory -m shell -a "date" --ask-vault-pas
    ansible windows -i inventory -m win_shell -a "date" --ask-vault-pass
8. Criar o diretório /opt/test.
    ansible linux -i inventory -m file -a "path=/opt/test state=directory" --ask-vault-pass
    ansible windows -i inventory -m win_file -a "path=c:/tmp/test state=directory" --ask-vault-pass
9. Criar o diretório /data.
    ansible linux -i inventory -m file -a "path=/opt/test state=directory" --ask-vault-pass
    ansible windows -i inventory -m win_file -a "path=c:/tmp/test state=directory" --ask-vault-pass
10. Criar o arquivo /opt/test/file.txt.    
     ansible windows -i inventory -m win_file -a "path=c:/tmp/test/text.txt state=touch" --ask-vault-pass
     ansible linux -i inventory -m file -a "path=/opt/test/text.txt state=touch" --ask-vault-pass

NÍVEL 2 – FÁCIL

11. Criar o grupo devops.
    ansible linux -i inventory -m group -a "name=devops state=present" --ask-vault-pass
12. Criar o usuário devops.
    for user in devops deploy  monitor; do ansible linux -i inventory -m user -a "name=$user state=present" --ask-vault-pass; done
13. Criar o usuário deploy.
    for user in devops deploy  monitor; do ansible linux -i inventory -m user -a "name=$user state=present" --ask-vault-pass; done
14. Criar o usuário monitor.
    for user in devops deploy  monitor; do ansible linux -i inventory -m user -a "name=$user state=present" --ask-vault-pass; done
15. Instalar o pacote htop.
    for package in htop git curl; do ansible linux -i inventory -m package -a "name=$package state=present" --ask-vault-pass; done
16. Instalar o pacote git.
    for package in htop git curl; do ansible linux -i inventory -m package -a "name=$package state=present" --ask-vault-pass; done
17. Instalar o pacote curl.
    for package in htop git curl; do ansible linux -i inventory -m package -a "name=$package state=present" --ask-vault-pass; done
18. Instalar múltiplos pacotes (vim, git, curl).
    for package in htop git curl; do ansible linux -i inventory -m package -a "name=$package state=present" --ask-vault-pass; done
19. Criar o diretório /opt/app.
    ansible linux -i inventory -m file -a "name=/opt/app state=directory" --ask-vault-pass
20. Criar o diretório /var/backups.
    ansible linux -i inventory -m file -a "name=/var/backups state=directory" --ask-vault-pass

NÍVEL 3 – INTERMEDIÁRIO

21. Criar o arquivo /etc/motd.
    ansible linux -i inventory -m file -a "name=/etc/motd state=touch" --ask-vault-pass
22. Copiar um arquivo local para /tmp nos servidores.
    ansible linux -i inventory -m copy -a "src=inventory dest=/opt/app" --ask-vault-pass
23. Instalar o nginx.
    ansible linux -i inventory -m package -a "name=nginx state=present" --ask-vault-pass
24. Iniciar o serviço nginx.
    ansible linux -i inventory -m service -a "name=nginx state=started" --ask-vault-pass
25. Habilitar o nginx para iniciar no boot.
    ansible linux -i inventory -m service -a "name=nginx state=started enabled=yes" --ask-vault-pass
26. Verificar o status do serviço nginx.
    ansible linux -i inventory -m shell -a "systemctl is-active nginx " --ask-vault-pass
27. Criar usuário com shell /bin/bash.
    ansible linux -i inventory -m shell -a "name=user01 shell=/bin/bash state=present home=/data/user01" --ask-vault-pass
28. Criar usuário com home customizado.
    ansible linux -i inventory -m user -a "name=user01 shell=/bin/bash state=present home=/data/user01" --ask-vault-pass
29. Adicionar usuário ao grupo sudo.
    ansible linux -i inventory -m user -a "name=user01 shell=/bin/bash state=present home=/data/user01 groups=sudo" --ask-vault-pass
30. Criar diretório /var/www/html.
    ansible linux -i inventory -m file -a "name=/var/www/html state=directory" --ask-vault-pass

NÍVEL 4 – INTERMEDIÁRIO AVANÇADO

31. Criar diretório com permissão 755.
    ansible linux -i inventory -m file -a "name=/tmp/lab01 state=directory mode=775" --ask-vault-pass
32. Criar arquivo com permissão 644.
    ansible linux -i inventory -m file -a "name=/tmp/lab01 state=directory mode=775" --ask-vault-pass
33. Instalar Apache (httpd ou apache2 dependendo do sistema).
    ansible linux -i inventory -m package -a "name=apache2 state=present" --ask-vault-pass
34. Iniciar o serviço Apache.
35. Criar arquivo index.html em /var/www/html.
36. Inserir conteúdo HTML simples no index.html.
37. Reiniciar o serviço Apache.
38. Criar um cron job simples.
39. Clonar um repositório Git para /opt/app.
40. Coletar facts do servidor usando o módulo setup.

NÍVEL 5 – DIFÍCIL (PARA SEMANA 1)

41. Instalar Docker.
42. Iniciar o serviço Docker.
43. Habilitar Docker no boot.
44. Criar usuário dockeradmin e adicionar ao grupo docker.
45. Criar diretório /opt/docker.
46. Copiar um arquivo docker-compose.yml para /opt/docker.
47. Executar um container nginx usando Docker.
48. Reiniciar todos os servidores com Ansible.
49. Criar um playbook simples que instala nginx.
50. Criar um playbook que:
    