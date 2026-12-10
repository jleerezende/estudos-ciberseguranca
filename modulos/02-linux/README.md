[← Voltar ao README principal](../../README.md)

# Módulo 02 — Fundamentos de Linux para Cibersegurança

> **Status:** Em andamento

## Objetivo

- Desenvolver domínio prático do sistema operacional Linux com foco em administração básica, segurança, análise de sistema e preparação para atividades de SOC.

## Tópicos previstos

- Instalação e configuração inicial de ambientes Linux (virtualização local e nuvem)
- Estrutura de diretórios e navegação pelo terminal
- Gerenciamento de arquivos, usuários, grupos e permissões (`chmod`, `chown`)
- Monitoramento de processos, serviços e recursos do sistema
- Inspeção de logs e rastreamento de eventos de segurança
- Comandos básicos de rede e diagnóstico no Linux
- Boas práticas iniciais de hardening

## Evidências e Laboratórios

### Instalação do Linux

#### Evidência 1: Instalação do Ubuntu no VirtualBox

![Instalação do Ubuntu no VirtualBox](./assets/01-instalacao-ubuntu-virtualbox.png)

Nesta etapa iniciei a instalação do Ubuntu Server 26.04 LTS em uma máquina virtual no Oracle VirtualBox. A tela mostra o instalador na fase "Updating system", em que ele configura as partições, o volume LVM, o sistema de arquivos, o swap, o kernel e o carregador de boot (GRUB), além de baixar atualizações de segurança.

**O que aprendi:** o processo de instalação cria e monta as partições, instala o kernel e configura o boot do sistema.

#### Evidência 2: Configuração da máquina virtual

![Configuração da máquina virtual e primeiro login no Ubuntu](./assets/02-vm-virtualbox-login-ubuntu.jpg)

Criei a máquina virtual "Linux Ubuntu" com as seguintes configurações: 4096 MB de memória, 2 processadores e disco virtual de 20 GB. O adaptador de rede foi configurado em modo bridge, o que faz a VM receber um endereço IP da mesma rede local do computador. No terminal da VM fiz o primeiro login com o usuário criado na instalação, e o sistema exibiu as informações iniciais: carga, uso de disco, memória, processos e o endereço IPv4 da interface de rede.

**O que aprendi:** como dimensionar os recursos de uma VM e por que o modo bridge permite acessar a máquina pela rede.

#### Evidência 3: Acesso remoto via SSH com PuTTY

![Acesso remoto via SSH com PuTTY](./assets/03-acesso-ssh-putty-virtualbox.jpg)

Instalei o servidor SSH na VM e usei o comando `ip a` para descobrir o endereço IP da interface de rede. Em seguida, no Windows, abri o PuTTY, informei o IP da VM e fiz login com meu usuário. A conexão funcionou e o terminal remoto exibiu a mensagem de boas-vindas do Ubuntu.

**O que aprendi:** como verificar o endereço IP no Linux e acessar um servidor remotamente por SSH, que é a forma padrão de administrar servidores.

#### Evidência 4: Instância Ubuntu na AWS (EC2)

![Instância Ubuntu na AWS (EC2)](./assets/04-instancia-ubuntu-aws-ec2-ssh.jpg)

Também criei uma instância Ubuntu no serviço Amazon EC2, da AWS, do tipo `t3.micro`, na região `us-east-2`, com estado "Executando". Conectei por terminal e executei o comando `ls -l` na raiz do sistema, que lista os diretórios principais, como `bin`, `etc`, `home`, `var` e `tmp`, junto com suas permissões, donos e datas.

**O que aprendi:** a diferença entre rodar o Linux localmente em uma VM e em um servidor na nuvem, e como ler a saída do `ls -l`, incluindo as permissões de cada diretório.

### Navegação e arquivos

#### Evidência 5: Navegação e criação de pastas e arquivos (`cd`, `pwd`, `ls`, `mkdir`, `touch`)

![Navegação e criação de pastas e arquivos no terminal](./assets/05-navegacao-mkdir-touch-ls.png)

No terminal do usuário `jonny`, naveguei até a pasta pessoal usando `cd home`, `ls` e `cd jonny`, e confirmei o caminho atual com `pwd`, que exibiu `/home/jonny`. Criei a pasta `Documentos` com `mkdir`, entrei nela com `cd`, criei os arquivos `texto1.txt` e `texto2.txt` com `touch` e voltei ao diretório anterior com `cd ..`. Em seguida, criei a pasta `Planilhas`, entrei nela e criei a subpasta `Financeiras`, voltei à raiz com `cd /` e criei a subpasta `Escolares` usando o caminho completo `/home/jonny/Planilhas/Escolares`. Ao final, o comando `ls` dentro de `/home/jonny/Planilhas` exibiu `Escolares` e `Financeiras`.

**O que aprendi:** os comandos básicos de navegação e criação: `pwd` mostra onde estou, `cd` muda de pasta, `ls` lista o conteúdo, `mkdir` cria pastas e `touch` cria arquivos vazios.

**O que entendi:** a diferença entre caminho relativo e caminho absoluto. O relativo parte da pasta em que estou, enquanto o absoluto começa na raiz com `/` e funciona de qualquer lugar. Também entendi que `cd ..` sobe um nível na árvore de diretórios.

#### Evidência 6: Remoção de arquivos e diretórios (`rmdir`, `rm`)

![Remoção de arquivos e diretórios com rmdir e rm](./assets/06-remocao-rmdir-rm.png)

Tentei apagar a pasta `Planilhas` com `rmdir Planilhas`, e o sistema respondeu `Directory not empty`, pois ela continha as subpastas `Escolares` e `Financeiras`. Então entrei em `Documentos`, apaguei os arquivos `texto1.txt` e `texto2.txt` com `rm`, voltei com `cd ..` e consegui remover a pasta `Documentos` com `rmdir`. Por fim, usei `rm arquivo*` para apagar vários arquivos de uma só vez.

**O que aprendi:** `rmdir` remove pastas, `rm` remove arquivos e o asterisco (`*`) funciona como curinga para selecionar vários nomes que seguem o mesmo padrão.

**O que entendi:** o comando `rmdir` só funciona em pastas vazias, o que ajuda a evitar a exclusão acidental de conteúdo. Também entendi que o curinga é muito útil, mas exige atenção porque apaga tudo o que corresponder ao padrão informado.

### Permissões

#### Evidência 7: Elevação de privilégio e leitura de permissões (`sudo`, `ls -l`)

![Elevação de privilégio com sudo e análise de permissões com ls -l](./assets/07-permissoes-sudo-aula.png)

Na raiz do sistema (`/`), criei a pasta `Aula` usando `sudo mkdir Aula`. Executei `ls -l` para listar o conteúdo da raiz com permissões, dono, grupo, tamanho e data, onde aparecem links simbólicos (`bin`, `lib` e `sbin` apontando para `usr`) e a pasta `tmp` com a permissão especial `drwxrwxrwt`. Dentro de `Aula`, criei o arquivo `aula1.txt` com `sudo touch aula1.txt`, e o `ls -l` mostrou o arquivo pertencendo ao dono `root` com permissão `-rw-r--r--`. Ao tentar apagar com `rm aula1.txt` sem `sudo`, recebi o erro `Permission denied`; já com `sudo rm aula1.txt`, a remoção funcionou.

**O que aprendi:** `sudo` executa um comando com privilégio de administrador, e `ls -l` mostra as permissões e o dono de cada item.

**O que entendi:** a primeira letra de `drwxr-xr-x` indica o tipo (`d` para diretório e `-` para arquivo), e as três trincas seguintes representam as permissões de leitura (`r`), escrita (`w`) e execução (`x`) para o dono, o grupo e os demais usuários. Como o arquivo pertencia ao `root` e eu estava com usuário comum, não pude apagá-lo sem `sudo`. Assim, entendi que as permissões controlam quem pode fazer o quê no sistema.

### Usuários e senhas

#### Evidência 8: Criação de usuário temporário e expiração de senha (`useradd`, `usermod`, `passwd`)

![Criação de usuário guest com expiração de conta e senha](./assets/08-usuario-guest-expiracao-senha.png)

Como usuário `root`, criei a conta `guest` com `useradd -c "Convidado" -m -e 2026/12/10 guest`, definindo um comentário descritivo, a criação da pasta pessoal e a data de expiração da conta. Em seguida, defini a senha com `passwd guest`, configurei o shell para Bash com `usermod -s /bin/bash guest` e executei `passwd -e guest` para expirar a senha imediatamente.

**O que aprendi:** como criar um usuário com `useradd` e suas principais opções: `-c` para comentário, `-m` para criar a pasta pessoal e `-e` para definir a data de expiração da conta, além de alterar o shell com `usermod -s`.

**O que entendi:** o comando `passwd -e` obriga o usuário a trocar a senha no primeiro login, o que é uma boa prática quando o administrador define uma senha provisória. Também entendi que a data de expiração da conta limita o período de acesso de contas temporárias, como a de um convidado.

#### Evidência 9: Criação de usuário completo com `useradd` e verificação em `/home`

![Criação do usuário joao e verificação no diretório /home](./assets/09-usuario-joao-useradd.png)

Como `root`, criei o usuário `joao` em um único comando com `useradd joao -m -c "João da Silva" -s /bin/bash`. Ao executar `ls` dentro de `/home`, vi a pasta `joao` criada ao lado da pasta `jonny`, e em seguida defini a senha do novo usuário com `passwd joao`.

**O que aprendi:** a criar um usuário completo em uma única linha, informando a criação da pasta pessoal (`-m`), o nome completo no comentário (`-c`) e o shell padrão (`-s`).

**O que entendi:** cada usuário comum possui sua própria pasta em `/home`, e a opção `-m` é a responsável por criá-la; sem ela, o usuário existiria no sistema sem um diretório pessoal para guardar seus arquivos.

### Automação com script

#### Evidência 10: Script Bash para criação de usuários em lote (`criar_user.sh`)

![Edição do script criar_user.sh no editor nano](./assets/10-script-criar-user-nano.png)

Abri o script `criar_user.sh` no editor `nano`. O arquivo começa com `#!/bin/bash`, exibe uma mensagem inicial com `echo` e cria os usuários `guest10`, `guest11`, `guest12` e `guest13` usando `useradd` com comentário, shell, pasta pessoal (`-m`) e senha criptografada gerada com `$(openssl passwd -6 ...)` a partir de uma senha provisória de laboratório. Logo após criar cada usuário, o script executa `passwd <usuario> -e` para forçar a expiração da senha e finaliza exibindo `Finalizado!!` com `echo`.

**O que aprendi:** a escrever um script em Bash para automatizar tarefas repetitivas de administração, utilizando `echo` para mensagens e `$(...)` para aproveitar a saída de um comando dentro de outro.

**O que entendi:** automatizar tarefas poupa tempo e reduz erros ao criar vários usuários em sequência. A senha provisória aparece escrita em texto dentro do script apenas por se tratar de um exercício didático de laboratório; em um ambiente real isso seria uma falha de segurança, e o uso de `passwd -e` reduz o risco ao exigir a troca da senha no primeiro acesso.

#### Evidência 11: Permissão de execução e teste do script (`chmod +x`, `./criar_user.sh`)

![Execução do script criar_user.sh após aplicar chmod +x](./assets/11-script-criar-user-execucao.png)

Ainda como `root`, criei a pasta `/scripts` com `mkdir /scripts`, entrei nela com `cd /scripts`, editei o arquivo `criar_user.sh` no `nano`, apliquei permissão de execução com `chmod +x criar_user.sh` (fazendo o `ls` exibir o nome do arquivo em verde) e executei o script com `./criar_user.sh`. Na saída, o sistema exibiu as mensagens de alteração de senha e terminou com `Finalizado!!`, mostrando também um aviso de que o diretório `/home/guest11` já existia e que os arquivos do `/etc/skel` não seriam copiados novamente.

**O que aprendi:** um script só pode ser executado diretamente depois de receber permissão de execução com `chmod +x`, sendo chamado com `./` antes do nome do arquivo.

**O que entendi:** o aviso sobre `/home/guest11` mostra que o `useradd` não sobrescreve uma pasta pessoal que já existe — ele apenas alerta e continua sem copiar os arquivos padrão. Já a cor verde no `ls` funciona como um indicador visual de que o arquivo possui permissão de execução.

## Scripts e Comandos Úteis

- [criar_user.sh](./scripts/criar_user.sh) — Script Bash de laboratório para criação em lote de usuários temporários (`guest10` a `guest13`) com geração de hash via `openssl passwd -6` (usando senha provisória apenas didática) e expiração obrigatória no primeiro login (`passwd -e`).

### Principais comandos praticados

- **Navegação e arquivos:** `pwd`, `cd`, `cd ..`, `cd /`, `ls`, `ls -l`, `mkdir`, `touch`, `rm`, `rmdir`
- **Privilégios e permissões:** `sudo`, `chmod +x`
- **Usuários e senhas:** `useradd`, `usermod`, `passwd`, `passwd -e`, `openssl passwd -6`

## O que aprendi

- Navegar pela árvore de diretórios do Linux utilizando caminhos relativos e absolutos, além de criar e remover arquivos e pastas com segurança (`mkdir`, `touch`, `rm`, `rmdir` e uso de curingas).
- Ler a saída completa do `ls -l` (tipos de arquivo, links simbólicos, permissões `rwx` para dono, grupo e outros, além da permissão especial de `/tmp`) e entender quando é necessário elevar privilégios com `sudo`.
- Gerenciar contas e senhas de usuários no Linux (`useradd`, `usermod`, `passwd`), incluindo criação de diretórios em `/home`, definição de shell, expiração de conta e troca obrigatória de senha no primeiro login.
- Criar e executar scripts em Bash para automatizar tarefas administrativas repetitivas, aplicando permissão de execução com `chmod +x` e reconhecendo os cuidados de segurança em relação a senhas em texto fora do ambiente de laboratório.

## Ferramentas utilizadas

- Oracle VirtualBox
- Ubuntu 26.04 LTS
- PuTTY (cliente SSH)
- Amazon Web Services (EC2)
- Terminal / Shell Bash
- GNU nano
- OpenSSL (`openssl passwd`)
