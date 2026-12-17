[← Voltar ao README principal](../../README.md)

# 03 - Pentest (Enumeração e Força Bruta)

## Objetivo
Praticar as etapas iniciais de um teste de intrusão — descoberta, varredura,
enumeração de serviços e teste de credenciais — em ambiente isolado, com foco
em entender como um atacante age para depois saber detectar esse
comportamento num SOC.

## Ambiente de laboratório
- Atacante: Kali Linux
- Alvo: Metasploitable2
- Rede: VirtualBox Host-Only (rede isolada, sem acesso à internet nem à rede
  do hospedeiro) — ver configuração de rede das duas VMs abaixo.
- Todo o teste foi feito em máquinas próprias, sem autorização de terceiros
  necessária, pois o ambiente é de laboratório.

## Metodologia

### 1. Descoberta de hosts
`nmap -v 192.168.56.0/24 --open`
Varredura na rede inteira para identificar quais hosts estão ativos e quais
portas estão abertas, antes de focar em um alvo específico.

### 2. Varredura agressiva do alvo
`nmap -A 192.168.56.101`
Varredura completa (versões de serviço, sistema operacional, scripts padrão).
Identificou FTP anônimo liberado (vsftpd 2.3.4) e suporte a SSLv2, um
protocolo obsoleto e inseguro.

### 3. Enumeração de serviços específicos
`ping -c 3 192.168.56.103` + `nmap -sV -p 21,22,80,445,139 192.168.56.103`
Confirmação de que o alvo está ativo e levantamento de versão dos serviços
relevantes antes do ataque (FTP, SSH, HTTP, Samba).

### 4. Enumeração via SMB
`smbclient -L //192.168.56.103 -U msfadmin`
Listagem dos compartilhamentos de rede expostos pelo Samba, revelando
diretórios como `tmp`, `opt` e a home do usuário `msfadmin`.

### 5. Ataque de força bruta com Medusa
Esta é a etapa central do módulo.

**O que é o Medusa:** uma ferramenta de força bruta paralela para testar
credenciais contra serviços de autenticação remota (FTP, SSH, HTTP, SMB,
entre outros).

**Comando utilizado:**
```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
medusa -h 192.168.56.103 -U users.txt -P pass.txt -M ftp -t 6
```

**Parâmetros:**
- `-h` → host alvo
- `-U` / `-P` → listas de usuários e senhas a testar
- `-M ftp` → módulo do protocolo (FTP, nesse caso)
- `-t 6` → número de threads paralelas

**Resultado:** credencial válida encontrada — `msfadmin:msfadmin`
(`ACCOUNT FOUND ... SUCCESS`). Validado manualmente logando via `ftp`, com
retorno `230 Login successful`.

**Por que isso importa para um SOC:**
- Senha igual ao usuário é um erro clássico de configuração padrão, ainda
  comum em sistemas legados.
- Um ataque de força bruta gera um volume alto de tentativas de autenticação
  falhas em curto espaço de tempo — é um padrão detectável em logs de
  autenticação (ex: `/var/log/auth.log`, logs de FTP) e em ferramentas de
  SIEM.
- Medidas de mitigação: bloqueio de conta após N tentativas (fail2ban),
  política de senha forte, desativar contas/serviços padrão não usados,
  alertas para múltiplos logins falhos do mesmo IP.

## Evidências

### Evidência 1: Configuração de rede do Kali (VirtualBox, adaptador host-only)

![Configuração de rede do Kali (VirtualBox, adaptador host-only)](./assets/01-rede-kali-virtualbox.png)

### Evidência 2: Configuração de rede do Metasploitable (VirtualBox, adaptador host-only)

![Configuração de rede do Metasploitable (VirtualBox, adaptador host-only)](./assets/02-rede-metasploitable-virtualbox.png)

### Evidência 3: Descoberta de hosts na rede — `nmap -v 192.168.56.0/24 --open`

![Descoberta de hosts na rede com nmap](./assets/03-descoberta-hosts-nmap.jpg)

### Evidência 4: Varredura agressiva do alvo — `nmap -A 192.168.56.101`

![Varredura agressiva do alvo com nmap -A](./assets/04-varredura-agressiva-nmap.jpg)

### Evidência 5: Enumeração de serviços — `ping` + `nmap -sV` em 192.168.56.103

![Enumeração de serviços com ping e nmap -sV](./assets/05-enumeracao-servicos-nmap.jpg)

### Evidência 6: Enumeração SMB — `smbclient -L`

![Enumeração SMB com smbclient -L](./assets/06-enumeracao-smb-smbclient.jpg)

### Evidência 7: Força bruta com Medusa — credencial encontrada e validada via FTP

![Força bruta com Medusa e validação via FTP](./assets/07-forca-bruta-medusa-ftp.jpg)

## Observação
Os IPs `192.168.56.101` e `192.168.56.103` correspondem a execuções
diferentes do laboratório (endereços atribuídos via DHCP na rede host-only
podem variar entre sessões). O alvo é a mesma máquina Metasploitable2.
