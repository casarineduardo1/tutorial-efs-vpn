# Tutorial Completo: Acesso Remoto e Local ao Amazon EFS via VPN Cliente

**Versão:** 1.0  
**Data:** Março 2026  
**Autor:** Eduardo Casarin (baseado em aulas de Ricardo)

---

# 📑 ÍNDICE

- [VISÃO GERAL E ARQUITETURA](#visão-geral-e-arquitetura)
- [PRÉ-REQUISITOS](#pré-requisitos)
- [PARTE 1: CONFIGURAÇÃO AWS](#parte-1-configuração-aws)
- [PARTE 2: GERAR CERTIFICADOS](#parte-2-gerar-certificados)
- [PARTE 3: CONFIGURAR VPN AWS](#parte-3-configurar-vpn-aws)
- [PARTE 4: CLIENTE LINUX](#parte-4-cliente-linux)
- [PARTE 5: CLIENTE MACOS](#parte-5-cliente-macos)
- [PARTE 6: CLIENTE WINDOWS](#parte-6-cliente-windows)
- [PARTE 7: TROUBLESHOOTING](#parte-7-troubleshooting)
- [PARTE 8: LIMPEZA DE RECURSOS](#parte-8-limpeza-de-recursos)

---

# VISÃO GERAL E ARQUITETURA

## 🎯 Objetivo

Configurar um ambiente híbrido onde:
- ✅ Aplicações na AWS acessam o Amazon EFS
- ✅ Máquinas locais acessam o mesmo EFS via VPN
- ✅ Acesso seguro através de certificados SSL/TLS
- ✅ Split-tunneling (apenas tráfego AWS usa VPN)

## 🏗️ Arquitetura Final

```
┌──────────────────────────────────────────────────────────────┐
│                        AWS VPC                               │
│                                                              │
│ ┌──────────────┐    NFS    ┌──────────────┐                │
│ │  EC2 (VM1)   │◄────────► │ Amazon EFS   │                │
│ │              │           │  efs-share   │                │
│ │ 172.31.x.x   │           │ 172.31.y.y   │                │
│ └──────────────┘           └──────┬───────┘                │
│                                   │                        │
│           ┌───────────────────────┴────────────────────┐   │
│           │            Client VPN                     │   │
│           │             Endpoint                      │   │
│           │           10.200.0.0/22                   │   │
│           └───────────────────┬────────────────────────┘   │
│                               │                            │
│     ┌─────────────────────────┴──────────────────────┐     │
│     │            Security Group                      │     │
│     │               "default"                        │     │
│     │        (all traffic interno)                   │     │
│     └────────────────────────────────────────────────┘     │
└──────────────────────────────────┼────────────────────────────┘
                                   |
                                   │ VPN sobre Internet (TLS)
                                   |
┌─────────────────────────┼─────────────────────────┐
│                         │                         │
┌─────▼──────┐    ┌────────▼────────┐    ┌────────▼────────┐
│ 🐧 Linux   │    │    🍎 macOS     │    │  🪟 Windows    │
│            │    │                 │    │                │
│  OpenVPN   │    │    OpenVPN      │    │   OpenVPN      │
│ NFS mount  │    │   NFS mount     │    │   WSL/NFS      │
└────────────┘    └─────────────────┘    └─────────────────┘
```

## 🔑 Como Funciona

1. **Client VPN** cria túnel criptografado entre sua máquina e AWS VPC
2. Sua máquina recebe IP virtual (10.200.0.x)
3. **Split-tunnel** roteia apenas IPs da VPC (172.31.0.0/16) pela VPN
4. Você "enxerga" o IP privado do EFS como se estivesse na rede local
5. Monta o EFS via NFS4 diretamente no IP privado (ex: 172.31.13.101)

## 💰 Custos Estimados (us-east-1)

| Recurso | Custo |
|---------|-------|
| EC2 t2.micro | $0.0116/hora (~$8.50/mês) |
| EFS One Zone | $0.16/GB/mês |
| Client VPN Endpoint | $0.05/hora (~$36/mês) |
| Client VPN Connection | $0.05/hora por conexão |
| **Total** | **~$45-50/mês** |

⚠️ **IMPORTANTE:** Delete todos os recursos ao terminar o tutorial para evitar cobranças!

## ⏱️ Tempo Total

- **AWS Setup:** 20-30 min
- **Certificados:** 10-15 min
- **VPN Config:** 15-20 min
- **Cliente Local:** 10-15 min
- **TOTAL:** 1h a 1h30min

---

# PRÉ-REQUISITOS

## 💻 AWS
- ✅ Conta AWS ativa
- ✅ Cartão de crédito válido
- ✅ Acesso ao AWS Console

## 🐧 Linux

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install nfs-common git

# RHEL/CentOS/Amazon Linux
sudo yum install nfs-utils git
```

## 🍎 macOS

```bash
# Instalar Xcode Command Line Tools
xcode-select --install
```

> **Nota:** NFS client já vem incluído no macOS.

## 🪟 Windows

### Windows Home/Single Language

**Opção 1: WSL 2**

```powershell
# PowerShell como Administrador
wsl --install
# Reiniciar computador após a instalação
wsl --install -d Ubuntu
# Verificar instalação
wsl --version
```

**Opção 2: Git Bash**

Download: https://git-scm.com/download/win

### Windows Pro/Enterprise

- **Git Bash** (mesmo link acima)
- **Client for NFS** (habilitaremos durante o tutorial)

---

# PARTE 1: CONFIGURAÇÃO AWS

## 1.1 Criar Instância EC2

### Passo 1: Acessar Console
### Passo 1: Acessar Console

1. Login no **AWS Management Console**
2. **Região:** us-east-1 (Virginia) ← Importante para menores custos
3. Buscar: **EC2**

### Passo 2: Lançar Instância

1. Clicar em **Launch instances**
2. Configurar:
   - **Nome:** VM1
   - **AMI:** Amazon Linux 2023 (ou Amazon Linux 2)
   - **Instance type:** t2.micro (Free tier eligible)
   - **Key pair:**
     - Se já tem: selecione
     - Se não: **Create new key pair**
       - Nome: `vm1-eduardo`
       - Tipo: RSA
       - Formato: .pem
       - **SALVAR:** `C:\chaves-pem\vm1-eduardo.pem`
   - **Network settings:**
     - VPC: default
     - Auto-assign public IP: Enable
   - **Security groups:**
     - Selecionar existing: ☑️ default
     - Adicionar grupo com SSH (porta 22) ou criar novo:
       - Nome: ssh-access
       - Regra: SSH, Port 22, Source: My IP
   - **Storage:** Padrão (8 GB)
3. **Launch instance**

### Passo 3: Anotar Informações

Após criada (status: Running):

✅ **IP Público:** ex: 3.90.123.45  
✅ **IP Privado:** ex: 172.31.25.100

## 1.2 Criar Amazon EFS

### Passo 1: Acessar Console

1. Buscar: **EFS**
2. Clicar: **Create file system**

### Passo 2: Configurar

- **Name:** efs-share
- **VPC:** default
- **Availability and durability:**
  - Produção: Regional (multi-AZ, $0.30/GB/mês)
  - Teste/Dev: ☑️ **One Zone** ($0.16/GB/mês) ← Recomendado
  - **Availability Zone:** us-east-1a
- **Create**

### Passo 3: Aguardar

Status: Creating → Available (~1-2 minutos)

### Passo 4: Anotar IP

1. Clicar em **efs-share**
2. Aba **Network**
3. Copiar **IP address** (ex: 172.31.13.101)
## 1.3 Configurar Security Groups

### Entender o Security Group "default"

O grupo **default** tem regra especial:

**Inbound Rules:**
- Type: All traffic
- Protocol: All  
- Source: sg-xxxxx (o próprio security group default)

**Significado:** Qualquer recurso no grupo default pode se comunicar com outros membros do mesmo grupo em qualquer porta/protocolo.

Por isso:
- ✅ EC2 precisa estar no default
- ✅ EFS já vem no default
- ✅ Assim EC2 acessa EFS via NFS (porta 2049)

### Verificar EC2

1. **EC2** → **Instances** → **VM1**
2. Aba **Security**
3. Verificar se **default** está listado em Security groups
4. Se **NÃO** estiver:
   - **Actions** → **Security** → **Change security groups**
   - Caixa de busca: selecionar ☑️ **default**
   - **Save**

### Verificar EFS

1. **EFS** → **efs-share**
2. Aba **Network**
3. Security groups deve mostrar: **default**
4. Se **NÃO** for:
   - Clicar em **Manage**
   - Selecionar **default** em cada mount target
   - **Save**
## 1.4 Testar EFS na EC2

### Passo 1: Conectar via SSH

**Linux/Mac:**
```bash
cd ~/chaves-pem/  # ou onde salvou a chave
chmod 400 vm1-eduardo.pem
ssh -i "vm1-eduardo.pem" ec2-user@<IP-PUBLICO-EC2>
```

**Windows (PowerShell):**
```powershell
cd C:\chaves-pem\
ssh -i "vm1-eduardo.pem" ec2-user@<IP-PUBLICO-EC2>
```

**Exemplo:**
```bash
ssh -i "vm1-eduardo.pem" ec2-user@3.90.123.45
```

### Passo 2: Criar Ponto de Montagem

```bash
mkdir ~/share-efs
ls -la ~/ | grep share-efs
```

### Passo 3: Obter Comando de Montagem

1. **Console AWS:** EFS → efs-share
2. Botão **Attach** (canto superior direito)
3. Selecionar: **Mount via IP**
4. Copiar comando (exemplo):

```bash
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport 172.31.13.101:/ efs
```

### Passo 4: Ajustar e Montar

Trocar `efs` pelo nosso diretório `~/share-efs`:

```bash
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport 172.31.13.101:/ ~/share-efs
```

> ⚠️ **Substituir `172.31.13.101` pelo IP do SEU EFS!**

### Passo 5: Verificar Montagem

```bash
mount | grep share-efs
```

**Saída esperada:**
```
172.31.13.101:/ on /home/ec2-user/share-efs type nfs4 (rw,relatime,vers=4.1,...)
```

### Passo 6: Ajustar Permissões

```bash
cd ~
sudo chown ec2-user:ec2-user share-efs/
ls -l | grep share-efs
```

**Saída esperada:**
```
drwxr-xr-x 2 ec2-user ec2-user 6144 Mar 6 10:30 share-efs
```

### Passo 7: Testar Gravação

```bash
cd share-efs/
echo "Teste do EFS - criado pela EC2" > teste.txt
cat teste.txt
ls -l
```

**Criar mais arquivos de teste:**
```bash
echo "Arquivo 1" > arquivo1.txt
echo "Arquivo 2" > arquivo2.txt
mkdir subpasta
echo "Dentro da subpasta" > subpasta/arquivo3.txt
ls -lR
```

✅ **EFS funcionando na EC2!**

---

# PARTE 2: GERAR CERTIFICADOS

A VPN usa autenticação por certificados SSL/TLS (mutual authentication).

**Precisamos gerar:**
- ✅ **CA (Certificate Authority)** - valida os certificados
- ✅ **Certificado do Servidor** - para o VPN endpoint AWS
- ✅ **Certificado do Cliente** - para sua máquina

## 2.1 Linux

### Passo 1: Clonar OpenVPN Easy-RSA

```bash
cd ~/
mkdir certificados-vpn
cd certificados-vpn

git clone https://github.com/OpenVPN/easy-rsa.git
cd easy-rsa/easyrsa3
```

### Passo 2: Inicializar PKI

```bash
./easyrsa init-pki
```

**Saída esperada:**
```
init-pki complete; you may now create a CA or requests.
```

### Passo 3: Criar CA

```bash
./easyrsa build-ca nopass
```

> Pressione **Enter** para aceitar nome padrão (Easy-RSA CA)

**Saída esperada:**  
```
CA creation complete and you may now import and sign cert requests.
```

### Passo 4: Gerar Certificado do Servidor

```bash
./easyrsa build-server-full server nopass
```

**Saída esperada:**
```
Certificate created at: pki/issued/server.crt
```

### Passo 5: Gerar Certificado do Cliente

```bash
./easyrsa build-client-full client1.domain.tld nopass
```

**Saída esperada:**
```
Certificate created at: pki/issued/client1.domain.tld.crt
```

### Passo 6: Organizar Certificados

```bash
mkdir ~/certificados-vpn/client1
cp pki/ca.crt ~/certificados-vpn/client1/
cp pki/issued/server.crt ~/certificados-vpn/client1/
cp pki/private/server.key ~/certificados-vpn/client1/
cp pki/issued/client1.domain.tld.crt ~/certificados-vpn/client1/
cp pki/private/client1.domain.tld.key ~/certificados-vpn/client1/

cd ~/certificados-vpn/client1
ls -l
```

**Arquivos criados:**
```
ca.crt                      # Certificado da CA
server.crt                  # Certificado do servidor
server.key                  # Chave privada do servidor
client1.domain.tld.crt      # Certificado do cliente
client1.domain.tld.key      # Chave privada do cliente
```

✅ **Certificados gerados no Linux!**

## 2.2 macOS

### Passos Idênticos ao Linux

macOS usa os mesmos comandos Unix:

```bash
cd ~/
mkdir certificados-vpn
cd certificados-vpn

git clone https://github.com/OpenVPN/easy-rsa.git
cd easy-rsa/easyrsa3

./easyrsa init-pki
./easyrsa build-ca nopass
./easyrsa build-server-full server nopass
./easyrsa build-client-full client1.domain.tld nopass

mkdir ~/certificados-vpn/client1
cp pki/ca.crt ~/certificados-vpn/client1/
cp pki/issued/server.crt ~/certificados-vpn/client1/
cp pki/private/server.key ~/certificados-vpn/client1/
cp pki/issued/client1.domain.tld.crt ~/certificados-vpn/client1/
cp pki/private/client1.domain.tld.key ~/certificados-vpn/client1/

cd ~/certificados-vpn/client1
ls -l
```

✅ **Certificados gerados no macOS!**

## 2.3 Windows

### Opção A: Git Bash (Recomendado)

#### Passo 1: Instalar Git Bash

**Download:** https://git-scm.com/download/win

#### Passo 2: Abrir Git Bash

**Menu Iniciar** → **Git Bash**

#### Passo 3: Gerar Certificados

```bash
cd /c/
mkdir certificados-vpn
cd certificados-vpn

git clone https://github.com/OpenVPN/easy-rsa.git
cd easy-rsa/easyrsa3

./easyrsa init-pki
./easyrsa build-ca nopass
# Pressione Enter no Common Name

./easyrsa build-server-full server nopass
./easyrsa build-client-full client1.domain.tld nopass

mkdir /c/certificados-vpn/client1
cp pki/ca.crt /c/certificados-vpn/client1/
cp pki/issued/server.crt /c/certificados-vpn/client1/
cp pki/private/server.key /c/certificados-vpn/client1/
cp pki/issued/client1.domain.tld.crt /c/certificados-vpn/client1/
cp pki/private/client1.domain.tld.key /c/certificados-vpn/client1/

cd /c/certificados-vpn/client1
ls -l
```

**Arquivos em:** `C:\certificados-vpn\client1\`

✅ **Certificados gerados no Windows via Git Bash!**

### Opção B: WSL (Alternativo)

```bash
# Abrir WSL
wsl

cd ~
mkdir certificados-vpn
cd certificados-vpn

git clone https://github.com/OpenVPN/easy-rsa.git
cd easy-rsa/easyrsa3

./easyrsa init-pki
./easyrsa build-ca nopass
./easyrsa build-server-full server nopass
./easyrsa build-client-full client1.domain.tld nopass

mkdir ~/client1
cp pki/ca.crt ~/client1/
cp pki/issued/server.crt ~/client1/
cp pki/private/server.key ~/client1/
cp pki/issued/client1.domain.tld.crt ~/client1/
cp pki/private/client1.domain.tld.key ~/client1/

# Copiar para Windows
mkdir -p /mnt/c/certificados-vpn
cp -r ~/client1 /mnt/c/certificados-vpn/

# Verificar no Windows Explorer
explorer.exe /mnt/c/certificados-vpn/
```

**Arquivos em:** `C:\certificados-vpn\client1\`

✅ **Certificados gerados via WSL!**

---

# PARTE 3: CONFIGURAR VPN AWS

## 3.1 Importar Certificados no Certificate Manager

### Importar Certificado do SERVIDOR

#### Passo 1: Acessar Certificate Manager

1. **Console AWS** → Buscar: **Certificate Manager**
2. Clicar: **Import a certificate**

#### Passo 2: Obter Conteúdo dos Certificados

**Linux/Mac:**
```bash
cd ~/certificados-vpn/client1

cat server.crt
cat server.key
cat ca.crt
```

**Windows (Git Bash):**
```bash
cd /c/certificados-vpn/client1

cat server.crt
cat server.key
cat ca.crt
```

**Windows (PowerShell):**
```powershell
cd C:\certificados-vpn\client1

type server.crt
type server.key
type ca.crt
```

#### Passo 3: Preencher Formulário

**Certificate body:**
```
-----BEGIN CERTIFICATE-----
[Copiar TODO o conteúdo de server.crt]
-----END CERTIFICATE-----
```

**Certificate private key:**
```
-----BEGIN PRIVATE KEY-----
[Copiar TODO o conteúdo de server.key]
-----END PRIVATE KEY-----
```

**Certificate chain:**
```
-----BEGIN CERTIFICATE-----
[Copiar TODO o conteúdo de ca.crt]
-----END CERTIFICATE-----
```

> ⚠️ **Copiar desde BEGIN até END, incluindo as linhas de cabeçalho!**

#### Passo 4: Importar

1. **Next**
2. **Tags** (opcional) → **Next**
3. **Review and import**
4. **Import**

✅ **Certificado do servidor importado!**

### Importar Certificado do CLIENTE

#### Passo 1: Importar Novo

**Certificate Manager** → **Import a certificate**

#### Passo 2: Obter Conteúdo

**Linux/Mac:**
```bash
cd ~/certificados-vpn/client1

cat client1.domain.tld.crt
cat client1.domain.tld.key
cat ca.crt
```

**Windows (Git Bash):**
```bash
cd /c/certificados-vpn/client1

cat client1.domain.tld.crt
cat client1.domain.tld.key
cat ca.crt
```

**Windows (PowerShell):**
```powershell
cd C:\certificados-vpn\client1

type client1.domain.tld.crt
type client1.domain.tld.key
type ca.crt
```

#### Passo 3: Preencher

**Certificate body:**
```
-----BEGIN CERTIFICATE-----
[Conteúdo de client1.domain.tld.crt]
-----END CERTIFICATE-----
```

**Certificate private key:**
```
-----BEGIN PRIVATE KEY-----
[Conteúdo de client1.domain.tld.key]
-----END PRIVATE KEY-----
```

**Certificate chain:**
```
-----BEGIN CERTIFICATE-----
[Conteúdo de ca.crt - MESMO do servidor]
-----END CERTIFICATE-----
```

#### Passo 4: Importar

**Next** → **Review and import** → **Import**

✅ **Ambos certificados importados!**

**Você deve ver na lista:**
- ✅ server
- ✅ client1.domain.tld

## 3.2 Criar Client VPN Endpoint

### Passo 1: Acessar VPC

1. Buscar: **VPC**
2. Menu lateral: **Client VPN endpoints**
3. Clicar: **Create Client VPN endpoint**

### Passo 2: Configurar

**Name tag:**
```
vpn-client1
```

**Description:**
```
VPN para acesso ao EFS
```

**Client IPv4 CIDR:**
```
10.200.0.0/22
```

> **Explicação:**
> - Range de IPs distribuídos aos clientes
> - /22 = ~1000 IPs (10.200.0.1 até 10.200.3.254)
> - Não conflita com VPC (172.31.0.0/16)

**Authentication information:**
- Marcar: ☑️ **Use mutual authentication**
- **Server certificate ARN:**
  - Clicar no ícone de refresh ⟳
  - Selecionar: **server**
- **Client certificate ARN:**
  - Clicar no ícone de refresh ⟳
  - Selecionar: **client1.domain.tld**

**Connection Logging:**
- Desmarcar (opcional - para simplicidade)

**DNS Information:**
- Manter padrão

**Transport Protocol:**
- UDP (padrão)

**Port:**
- 443 (padrão)

**Split-tunnel:** ← **MUITO IMPORTANTE!**
- Marcar: ☑️ **Enable split-tunnel**

> **Por quê?**
> - ✅ **Com split-tunnel:** Apenas IPs da VPC (172.31.0.0/16) usam VPN
> - ❌ **Sem split-tunnel:** TODO tráfego (incluindo web) passa pela VPN
> - **Resultado:** Navegação rápida, menor latência

**VPC ID:**
- Selecionar: **default VPC**

**Security Group IDs:**
- Selecionar: **default**

**VPN port:**
- 443 (padrão)

### Passo 3: Criar

1. **Create Client VPN endpoint**
2. Aguardar status: **Pending-associate** (~2-3 min)

## 3.3 Associar Subnets

### Passo 1: Associar Rede

1. Selecionar endpoint **vpn-client1**
2. Aba: **Target network associations**
3. Clicar: **Associate target network**

### Passo 2: Configurar

- **VPC:** default
- **Choose a subnet:**
  - Selecionar: **us-east-1a** (mesma zona do EFS)
- **Associate target network**

### Passo 3: Aguardar

- Status: Associating → **Associated** (~3-5 min)
- Status do endpoint: Pending-associate → **Available**

> ⏳ **Este é o passo mais demorado. Aguarde pacientemente!**

## 3.4 Autorizar Acesso

### Passo 1: Criar Regra de Autorização

1. Ainda no endpoint **vpn-client1**
2. Aba: **Authorization rules**
3. Clicar: **Authorize Ingress**

### Passo 2: Configurar

**Destination network to enable:**
```
0.0.0.0/0
```

> **Significado:**
> - Permite conexão de qualquer IP de origem
> - **Segurança:** Autenticação por CERTIFICADO
> - Apenas quem tem certificado client1 conecta
> - Útil para trabalho remoto (IP dinâmico)

**Grant access to:**
- **Allow access to all users**

### Passo 3: Criar

1. **Add authorization rule**

✅ **VPN Endpoint configurado e pronto!**


**Status final esperado:**
- Endpoint: **Available** ✅
- Association: **Associated** ✅  
- Authorization: **Regra criada** ✅

## 3.5 Baixar Configuração do Cliente

### Passo 1: Download

1. **VPC** → **Client VPN endpoints**
2. Selecionar: **vpn-client1**
3. Clicar: **Download client configuration**
4. Arquivo baixado: `downloaded-client-config.ovpn`

### Passo 2: Mover para Pasta de Certificados

**Linux/Mac:**
```bash
mv ~/Downloads/downloaded-client-config.ovpn ~/certificados-vpn/client1/
cd ~/certificados-vpn/client1/
mv downloaded-client-config.ovpn client1.ovpn
```

**Windows (PowerShell):**
```powershell
Move-Item "$env:USERPROFILE\Downloads\downloaded-client-config.ovpn" "C:\certificados-vpn\client1\"
cd C:\certificados-vpn\client1\
Rename-Item "downloaded-client-config.ovpn" "client1.ovpn"
```

**Windows (Git Bash):**
```bash
mv /c/Users/$USER/Downloads/downloaded-client-config.ovpn /c/certificados-vpn/client1/
cd /c/certificados-vpn/client1/
mv downloaded-client-config.ovpn client1.ovpn
```

## 3.6 Editar Arquivo de Configuração

### Passo 1: Abrir Arquivo

**Linux/Mac:**
```bash
cd ~/certificados-vpn/client1/
nano client1.ovpn
# ou
vi client1.ovpn
```

**Windows:** Notepad++, VS Code, ou Bloco de Notas

### Passo 2: Editar Linha "remote"

**Encontrar:**
```
remote cvpn-endpoint-xxxxxxxxxx.prod.clientvpn.us-east-1.amazonaws.com 443
```

**Adicionar hostname ANTES do domínio:**
```
remote maquina1.cvpn-endpoint-xxxxxxxxxx.prod.clientvpn.us-east-1.amazonaws.com 443
```

> Use qualquer nome: `hal`, `laptop`, `home`, etc.

### Passo 3: Adicionar Certificados

**Encontrar no arquivo:**
```
</ca>

reneg-sec 0
```

**APÓS `</ca>`, adicionar:**
```
</ca>

<cert>
-----BEGIN CERTIFICATE-----
[COLAR CONTEÚDO DE client1.domain.tld.crt]
-----END CERTIFICATE-----
</cert>

<key>
-----BEGIN PRIVATE KEY-----
[COLAR CONTEÚDO DE client1.domain.tld.key]
-----END PRIVATE KEY-----
</key>

reneg-sec 0
```

### Passo 4: Obter Conteúdo

**Linux/Mac:**
```bash
cat client1.domain.tld.crt
cat client1.domain.tld.key
```

**Windows (Git Bash):**
```bash
cat client1.domain.tld.crt
cat client1.domain.tld.key
```

**Windows (PowerShell):**
```powershell
type client1.domain.tld.crt
type client1.domain.tld.key
```

Copiar **TODO** o conteúdo (incluindo BEGIN e END) e colar.

### Passo 5: Salvar

- **nano:** Ctrl+O, Enter, Ctrl+X
- **vi:** Esc, :wq, Enter  
- **Windows:** Salvar arquivo

✅ **Arquivo `client1.ovpn` pronto para uso!**

---

# PARTE 4: CLIENTE LINUX

## 4.1 Instalar OpenVPN Connect

### Ubuntu/Debian:

```bash
sudo apt update
sudo apt install apt-transport-https wget

# Adicionar repositório
wget https://swupdate.openvpn.net/repos/openvpn-repo-pkg-key.pub
sudo apt-key add openvpn-repo-pkg-key.pub

# Ubuntu 22.04 (Jammy)
sudo wget -O /etc/apt/sources.list.d/openvpn3.list \
  https://swupdate.openvpn.net/community/openvpn3/repos/openvpn3-jammy.list

# Ubuntu 20.04 (Focal)
# sudo wget -O /etc/apt/sources.list.d/openvpn3.list \
#   https://swupdate.openvpn.net/community/openvpn3/repos/openvpn3-focal.list

# Instalar
sudo apt update
sudo apt install openvpn3
```

### Fedora/RHEL:

```bash
sudo dnf install openvpn
```

### Download GUI (Opcional):

https://openvpn.net/client/client-connect-vpn-for-linux/

## 4.2 Importar Perfil VPN

### Via Linha de Comando:

```bash
cd ~/certificados-vpn/client1/

# Importar perfil
openvpn3 config-import --config client1.ovpn --name "AWS-VPC"

# Listar perfis
openvpn3 configs-list
```

### Via GUI:

1. Abrir **OpenVPN Connect**
2. Clicar em **+** (adicionar perfil)
3. **File** → `client1.ovpn`
4. Nome: **AWS-VPC**
5. **Add**

## 4.3 Conectar à VPN

### Via Linha de Comando:

```bash
# Conectar
openvpn3 session-start --config AWS-VPC

# Verificar
openvpn3 sessions-list
```

### Via GUI:

1. Clicar no botão de conexão ao lado de **AWS-VPC**
2. Aguardar: **Connected** ✅

## 4.4 Verificar Conexão

```bash
# Ver interfaces de rede
ip addr show

# Procurar interface tun (ex: tun0)
# IP deve ser 10.200.0.x

# Exemplo de saída:
# tun0: <POINTOPOINT,MULTICAST,NOARP,UP,LOWER_UP>
#     inet 10.200.0.130/22 scope global tun0

# Testar ping para EC2
ping 172.31.x.x
# Substituir pelo IP privado da sua EC2
```

**Se o ping funcionar:** ✅ **VPN conectada com sucesso!**

## 4.5 Instalar Cliente NFS (se não tiver)

```bash
# Ubuntu/Debian
sudo apt install nfs-common

# RHEL/Fedora/CentOS
sudo dnf install nfs-utils
```

## 4.6 Montar EFS Localmente

### Passo 1: Criar Ponto de Montagem

```bash
mkdir ~/efs-local
```

### Passo 2: Montar EFS

```bash
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport 172.31.13.101:/ ~/efs-local
```

> ⚠️ **Substituir `172.31.13.101` pelo IP do SEU EFS!**

### Passo 3: Ajustar Permissões

```bash
sudo chown $USER:$USER ~/efs-local
```

### Passo 4: Verificar

```bash
cd ~/efs-local
ls -l
cat teste.txt
```

**Deve aparecer o arquivo criado pela EC2!** ✅

### Passo 5: Testar Gravação

```bash
echo "Criado localmente no Linux" > local-linux.txt
ls -l
```

✅ **EFS montado e funcionando no Linux!**

## 4.7 Desconectar VPN

### Via Linha de Comando:
```bash
openvpn3 session-manage --disconnect --config AWS-VPC
```

### Via GUI:
Clicar em **Disconnect**

## 4.8 Desmontar EFS

```bash
sudo umount ~/efs-local
```

✅ **Cliente Linux configurado com sucesso!**

---

# PARTE 5: CLIENTE MACOS

## 5.1 Instalar OpenVPN Connect

### Download:
https://openvpn.net/client/client-connect-vpn-for-mac-os/

1. Baixar arquivo `.dmg`
2. Abrir e arrastar para **Applications**
3. Abrir **OpenVPN Connect** das Applications

## 5.2 Importar Perfil VPN

1. Abrir **OpenVPN Connect**
2. Clicar em **+** (File)
3. Navegar até: `~/certificados-vpn/client1/client1.ovpn`
4. Nome: **AWS-VPC**
5. **Add**

## 5.3 Conectar à VPN

1. Clicar no botão de conexão
2. Aguardar: **Connected** ✅

## 5.4 Verificar Conexão

```bash
# Ver interfaces
ifconfig

# Procurar utun (ex: utun2, utun3)
# IP deve ser 10.200.0.x

# Exemplo de saída:
# utun2: flags=8051<UP,POINTOPOINT,RUNNING,MULTICAST> mtu 1500
#         inet 10.200.0.142 --> 10.200.0.142 netmask 0xfffffc00

# Testar ping
ping 172.31.x.x
# Substituir pelo IP privado da sua EC2
```

✅ **VPN conectada!**

## 5.5 Montar EFS Localmente

### Passo 1: Criar Ponto de Montagem

```bash
mkdir ~/efs-local
```

### Passo 2: Montar

```bash
sudo mount -t nfs -o nfsvers=4,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport 172.31.13.101:/ ~/efs-local
```

> ⚠️ **Substituir IP pelo do seu EFS!**
>
> ⚠️ **Nota:** No macOS usa `-t nfs` (não nfs4)

### Passo 3: Ajustar Permissões

```bash
sudo chown $USER:staff ~/efs-local
```

### Passo 4: Verificar

```bash
cd ~/efs-local
ls -l
cat teste.txt
```

**Deve ver arquivos da EC2!** ✅

### Passo 5: Testar Gravação

```bash
echo "Criado localmente no macOS" > local-mac.txt
ls -l
```

✅ **EFS montado e funcionando no macOS!**

## 5.6 Desconectar VPN

**OpenVPN Connect** → **Disconnect**

## 5.7 Desmontar EFS

```bash
sudo umount ~/efs-local
```

✅ **Cliente macOS configurado com sucesso!**

---

# PARTE 6: CLIENTE WINDOWS

## 6.1 Windows Home/Single Language (WSL)

### Por que WSL?

- ❌ **Client for NFS** não existe no Windows Home/Single Language
- ✅ **WSL** permite usar NFS nativo do Linux
- ✅ **Acesso direto** ao EFS (não passa pela EC2)
- ✅ **Acessível** via Windows Explorer

### 6.1.1 Verificar/Instalar WSL

```powershell
# Verificar versão
wsl --version
```

**Se não estiver instalado:**
```powershell
# PowerShell como Administrador
wsl --install

# Reiniciar computador

# Após reiniciar
wsl --install -d Ubuntu

# Configurar usuário e senha no Ubuntu
```

### 6.1.2 Instalar OpenVPN Connect (Windows)

1. **Download:** https://openvpn.net/client/client-connect-vpn-for-windows/
2. **Instalar** o executável
3. **Abrir** OpenVPN Connect

### 6.1.3 Importar Perfil VPN (Windows)

1. **OpenVPN Connect** → **+** (File)
2. **Navegar:** `C:\certificados-vpn\client1\client1.ovpn`
3. **Nome:** AWS-VPC
4. **Import**

### 6.1.4 Conectar VPN (Windows)

1. Clicar em **Connect**
2. Aguardar: **Connected** ✅

### 6.1.5 Verificar Conexão
PowerShell:

PowerShell
ipconfig

# Procurar "OpenVPN TAP-Windows" ou "OpenVPN Wintun"
# IP deve ser 10.200.0.x

# Testar ping
ping 172.31.x.x
# Substituir pelo IP privado da sua EC2
✅ VPN conectada!

6.1.6 Montar EFS via WSL
Abrir WSL:

PowerShell
wsl
Dentro do WSL (Ubuntu):

bash
# Instalar NFS client
sudo apt update
sudo apt install nfs-common

# Criar ponto de montagem
mkdir -p ~/efs-local

# Montar EFS (SUBSTITUIR PELO SEU IP!)
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport 172.31.13.101:/ ~/efs-local
⚠️ Substituir 172.31.13.101 pelo IP do SEU EFS!

bash
# Ajustar permissões
sudo chown $USER:$USER ~/efs-local

# Verificar
cd ~/efs-local
ls -l
cat teste.txt
✅ EFS montado no WSL!

6.1.7 Acessar EFS do Windows Explorer
Dentro do WSL, verificar caminho:

bash
pwd
# Exemplo: /home/eduardo/efs-local
No Windows Explorer, navegar para:

Code
\\wsl$\Ubuntu\home\eduardo\efs-local
Ou criar atalho na Área de Trabalho:

Botão direito na Área de Trabalho → Novo → Atalho
Local: \\wsl$\Ubuntu\home\seu-usuario\efs-local
Nome: EFS AWS
✅ Acesso via Explorer funcionando!

6.1.8 Testar Gravação
Dentro do WSL:

bash
cd ~/efs-local
echo "Criado no Windows via WSL" > local-windows.txt
ls -l
No Windows Explorer:

Abrir \\wsl$\Ubuntu\home\seu-usuario\efs-local
Ver arquivo local-windows.txt ✅
Ou criar arquivo pelo Explorer:

Botão direito → Novo → Documento de texto
Nome: criado-pelo-explorer.txt
Verificar no WSL:

bash
ls -l ~/efs-local
Arquivo aparece! ✅

6.1.9 Desconectar
VPN:

OpenVPN Connect (Windows) → Disconnect
Desmontar EFS:

bash
# Dentro do WSL
sudo umount ~/efs-local
✅ Método WSL completo!

6.2 Windows Pro/Enterprise (Client for NFS)
Por que este método?
✅ Mapeia EFS como unidade Z: (nativo do Windows)
✅ Acesso direto (não precisa WSL)
✅ Performance nativa
❌ Só funciona no Windows Pro/Enterprise/Server

6.2.1 Habilitar Client for NFS
PowerShell como Administrador:

PowerShell
# Verificar disponibilidade
Get-WindowsOptionalFeature -Online | Where-Object {$_.FeatureName -like "*NFS*"}
Se aparecer ClientForNFS-Infrastructure:

PowerShell
# Habilitar recursos
Enable-WindowsOptionalFeature -Online -FeatureName ClientForNFS-Infrastructure -All
Enable-WindowsOptionalFeature -Online -FeatureName NFS-Administration -All

# Aguardar instalação (~2-3 minutos)
# Pode pedir para reiniciar - aceite
Após reiniciar:

PowerShell
# Verificar serviço
Get-Service NfsClnt

# Se não estiver rodando, iniciar
Start-Service NfsClnt
Set-Service NfsClnt -StartupType Automatic
✅ Client for NFS habilitado!

6.2.2 Instalar OpenVPN Connect
Mesmo processo da seção 6.1.2-6.1.4:

Download e instalar OpenVPN Connect
Importar client1.ovpn
Conectar à VPN
6.2.3 Conectar VPN
OpenVPN Connect → Connect em AWS-VPC
Verificar: ping 172.31.x.x (IP privado da EC2)
6.2.4 Montar EFS como Unidade Z:
Opção 1: Command Prompt (CMD) como Administrador

cmd
mount -o anon \\172.31.13.101\c$ Z:
⚠️ Substituir 172.31.13.101 pelo IP do SEU EFS!

⚠️ O \c$ é necessário para o mount.exe do Windows

Opção 2: PowerShell

PowerShell
New-PSDrive -Name Z -PSProvider FileSystem -Root "\\172.31.13.101\c$" -Persist
6.2.5 Verificar
PowerShell:

PowerShell
# Listar unidades
Get-PSDrive

# Navegar
cd Z:\
dir

# Ver arquivo da EC2
type teste.txt
Windows Explorer:

Abrir Este Computador
Ver unidade Z:
Abrir e explorar arquivos
✅ EFS mapeado como Z:!

6.2.6 Testar Gravação
CMD:

cmd
cd Z:\
echo Criado no Windows Pro > local-windows-pro.txt
dir
Ou pelo Explorer:

Botão direito em Z:\ → Novo → Documento de texto
Escrever conteúdo e salvar
✅ Gravação funcionando!

6.2.7 Desconectar
Desmontar Z::

cmd
net use Z: /delete
Desconectar VPN:

OpenVPN Connect → Disconnect
✅ Método Windows Pro completo!

6.3 Método Alternativo (rclone via EC2)
Quando usar?
✅ Nenhum dos métodos acima funcionou
✅ Quer mapear como unidade Z: no Windows Home
⚠️ Acessa EFS através da EC2 (não direto)
⚠️ Depende da EC2 estar rodando
6.3.1 Instalar WinFSP
Download: https://winfsp.dev/rel/
Baixar: winfsp-x.x.xxxxx.msi
Instalar com configurações padrão
Reiniciar computador
6.3.2 Instalar rclone (se não tiver)
Download: https://rclone.org/downloads/
Baixar: rclone-vX.XX.X-windows-amd64.zip
Extrair para: C:\rclone\
Adicionar ao PATH:
PowerShell
# PowerShell como Administrador
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\rclone", "Machine")
Fechar e reabrir PowerShell
Testar: rclone version
6.3.3 Conectar VPN
OpenVPN Connect → Connect
Verificar: ping <IP-PRIVADO-EC2>
6.3.4 Montar via rclone + SSHFS
PowerShell:

PowerShell
rclone mount :sftp: Z: `
  --sftp-host "172.31.25.100" `
  --sftp-user ec2-user `
  --sftp-key-file "C:\chaves-pem\vm1-eduardo.pem" `
  --sftp-path "/home/ec2-user/share-efs" `
  --vfs-cache-mode full
⚠️ Ajustar:

172.31.25.100 → IP PRIVADO da sua EC2 (não público!)
C:\chaves-pem\vm1-eduardo.pem → Caminho da sua chave
Deixar PowerShell aberto (rclone roda em foreground)

6.3.5 Verificar
Novo PowerShell:

PowerShell
cd Z:\
dir
type teste.txt
Windows Explorer:

Abrir unidade Z:
Ver arquivos do EFS ✅
6.3.6 Desconectar
PowerShell do rclone: Pressionar Ctrl+C
VPN: OpenVPN Connect → Disconnect
6.3.7 Criar Serviço (Opcional - para rodar em background)
Criar arquivo batch:

C:\rclone\mount-efs.bat

bat
@echo off
rclone mount :sftp: Z: ^
  --sftp-host "172.31.25.100" ^
  --sftp-user ec2-user ^
  --sftp-key-file "C:\chaves-pem\vm1-eduardo.pem" ^
  --sftp-path "/home/ec2-user/share-efs" ^
  --vfs-cache-mode full
Executar ao iniciar Windows:

Pressionar Win+R
Digitar: shell:startup
Copiar atalho do mount-efs.bat para esta pasta
✅ Método rclone completo!

PARTE 7: TROUBLESHOOTING
7.1 Problemas de VPN
❌ VPN não conecta
Sintomas:

OpenVPN Connect fica em "Connecting..."
Erro: "Connection timeout"
Soluções:

Verificar status do endpoint na AWS:

Console: VPC → Client VPN endpoints
Status deve ser: Available
Association: Associated
Verificar certificados no arquivo .ovpn:

bash
# Abrir client1.ovpn
# Verificar se existem as tags:
# <cert>...</cert>
# <key>...</key>
Ver logs do OpenVPN:

OpenVPN Connect → Ícone de configurações (⚙️)
Enable log
Tentar conectar novamente
Ver erros específicos nos logs
Firewall local:

Verificar se porta 443 UDP está liberada
Temporariamente desabilitar firewall/antivírus para testar
Erro comum: hostname no remote

Verificar se adicionou hostname na linha remote do .ovpn
Code
remote maquina1.cvpn-endpoint-xxxxx.amazonaws.com 443
❌ VPN conecta mas não pinga EC2
Sintomas:

OpenVPN mostra "Connected" ✅
ping 172.31.x.x falha ❌
Soluções:

Verificar IP recebido:

bash
# Linux/Mac
ifconfig | grep 10.200

# Windows
ipconfig | findstr 10.200
Deve mostrar IP 10.200.0.x
Verificar Security Group da EC2:

EC2 deve estar no security group default
Security group default deve permitir tráfego interno (All traffic de sg-default)
Verificar Authorization Rule:

VPC → Client VPN endpoints → vpn-client1
Aba Authorization rules
Deve ter: 0.0.0.0/0 permitido
Verificar Route Table:

Aba Route Table do endpoint
Deve ter rota para 172.31.0.0/16 (VPC CIDR)
Status: active
Verificar split-tunnel:

Se não habilitou split-tunnel, pode estar roteando errado
Recriar endpoint com split-tunnel habilitado
❌ Erro: "TLS handshake failed"
Causa: Certificado incorreto ou corrompido

Solução:

Regerar certificados (PARTE 2)
Reimportar no Certificate Manager
Recriar arquivo client1.ovpn
Verificar se copiou BEGIN/END corretamente
7.2 Problemas de Montagem NFS
❌ Erro: "Connection timed out"
Sintomas:

bash
mount.nfs4: Connection timed out
Soluções:

VPN conectada?

bash
ping <IP-DO-EFS>
Se não pingar: problema de VPN ou Security Group
Security Groups corretos:

EC2 está no default? ✓
EFS está no default? ✓
Regra do default permite all traffic interno? ✓
IP correto do EFS:

AWS Console → EFS → efs-share → Network
Copiar IP exato do mount target
Mount target na zona correta:

Se EFS é One Zone (us-east-1a)
VPN deve estar associado à subnet da us-east-1a
❌ Erro: "access denied"
Sintomas:

bash
mount.nfs4: access denied by server
Soluções:

Verificar EFS File System Policy:

EFS → efs-share → File system policy
Se houver policy, verificar se não está bloqueando
Verificar mesma VPC:

EFS e Client VPN endpoint na mesma VPC?
Tentar sem opções adicionais:

bash
sudo mount -t nfs4 <IP-EFS>:/ ~/efs-local
❌ Erro: "Permission denied" ao criar arquivo
Sintomas:

bash
echo "teste" > arquivo.txt
-bash: arquivo.txt: Permission denied
Solução:

bash
# Linux/Mac
sudo chown $USER:$USER ~/efs-local

# Verificar
ls -ld ~/efs-local
# Deve mostrar seu usuário como dono
7.3 Problemas Windows Específicos
❌ WSL: "command not found: mount"
Causa: Pacote nfs-common não instalado

Solução:

bash
# No WSL
sudo apt update
sudo apt install nfs-common
❌ Windows Pro: "mount" não é reconhecido
Causa: Client for NFS não instalado

Solução:

PowerShell
# Verificar se sua versão do Windows suporta
Get-WindowsOptionalFeature -Online | Where-Object {$_.FeatureName -like "*NFS*"}

# Se não retornar nada: Windows Home/Single Language
# Usar método WSL (seção 6.1) ou rclone (seção 6.3)
❌ rclone: "Failed to create file system"
Causa: WinFSP não instalado

Solução:

Instalar WinFSP: https://winfsp.dev/rel/
Reiniciar computador
Tentar novamente
❌ OpenVPN Windows: "TAP adapter not found"
Solução:

Desinstalar OpenVPN Connect completamente
Reiniciar Windows
Reinstalar como Administrador
Durante instalação, aceitar instalação de drivers TAP
❌ WSL: Não encontra caminho \\wsl$\
Solução:

PowerShell
# PowerShell
# Verificar se WSL está rodando
wsl --list --running

# Se não estiver, iniciar
wsl

# Deixar terminal WSL aberto
# Tentar acessar novamente \\wsl$\Ubuntu\...
7.4 Problemas de Performance
⚠️ Lentidão no EFS
Causas comuns:

Muitos arquivos pequenos
Latência da VPN
Throughput mode inadequado
EFS One Zone vs Regional
Soluções:

Verificar modo de throughput:

EFS → efs-share → General
Throughput mode: Bursting (gratuito) vs Provisioned (pago)
Para cargas pesadas, considerar Provisioned
Usar cache na montagem:

bash
# Linux/Mac: adicionar opções de cache
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,ac,actimeo=600 <IP-EFS>:/ ~/efs-local
Considerar EFS Infrequent Access:

Para arquivos acessados raramente
Lifecycle policy: mover automaticamente após X dias
Custo: $0.025/GB vs $0.16/GB
Monitorar métricas:

EFS → efs-share → Monitoring
Ver gráficos de throughput e IOPS
⚠️ VPN lenta/instável
Soluções:

Verificar internet local:

Teste velocidade: speedtest.net
Latência para AWS: ping us-east-1.amazonaws.com
Trocar protocolo:

Editar endpoint: UDP (padrão) vs TCP
TCP é mais estável mas mais lento
Verificar split-tunnel:

Se desabilitado, TODO tráfego passa pela VPN
Habilitar para melhor performance
7.5 Problemas de Certificados
❌ Certificate Manager: "Invalid certificate"
Causa: Conteúdo copiado incorretamente

Solução:

Usar cat (Linux/Mac) ou type (Windows) para exibir
Copiar TODO o conteúdo incluindo:
Code
-----BEGIN CERTIFICATE-----
[conteúdo]
-----END CERTIFICATE-----
Não usar editor visual (Word, etc) - usar terminal
Verificar se não tem espaços extras no início/fim
❌ OpenVPN: "Certificate verify failed"
Causa: Certificado cliente não corresponde ao CA

Solução:

Verificar se usou mesmo ca.crt para server e client
Regerar todos os certificados (PARTE 2)
Reimportar no Certificate Manager
Recriar arquivo client1.ovpn com novos certificados
7.6 Problemas de Custo
💰 Conta AWS com cobranças inesperadas
Verificar:

Code
AWS Console → Billing Dashboard → Bills
Recursos que cobram por hora (mesmo sem usar):

✅ Client VPN Endpoint: $0.05/hora (~$36/mês)
✅ EC2 running: $0.0116/hora (~$8.50/mês)
Recursos que cobram por uso:

✅ EFS: $0.16/GB/mês (One Zone)
✅ Client VPN connections: $0.05/hora por conexão ativa
Solução:

Seguir PARTE 8: LIMPEZA DE RECURSOS
Deletar tudo que não está usando
Configurar Billing Alerts para avisos
PARTE 8: LIMPEZA DE RECURSOS
⚠️ MUITO IMPORTANTE: Delete todos os recursos ao terminar o tutorial para evitar cobranças mensais!

8.1 Desconectar e Desmontar
Desconectar VPN
Todos os SOs:

OpenVPN Connect → Disconnect
Desmontar EFS
Linux/Mac:

bash
sudo umount ~/efs-local
Windows WSL:

bash
# Dentro do WSL
sudo umount ~/efs-local
Windows Pro (unidade Z:):

cmd
# CMD
net use Z: /delete
8.2 Deletar Client VPN Endpoint
Passo 1: Dissociar Subnets
AWS Console → VPC → Client VPN endpoints
Selecionar vpn-client1
Aba Target network associations
Selecionar a associação → Disassociate
Confirmar
Aguardar status: Disassociated (~2-3 min)
Passo 2: Deletar Endpoint
Voltar para lista de endpoints
Selecionar vpn-client1
Actions → Delete Client VPN endpoint
Confirmar
Aguardar exclusão (~1-2 min)
✅ VPN Endpoint deletado (economiza ~$36/mês)

8.3 Deletar EFS
Passo 1: Garantir que está desmontado
Verificar que EFS não está montado em:

❌ EC2
❌ Máquina local
Passo 2: Deletar File System
AWS Console → EFS → File systems
Selecionar efs-share
Delete
Digitar o nome para confirmar: efs-share
Confirm
✅ EFS deletado (economiza $0.16/GB/mês)

8.4 Terminar Instância EC2
AWS Console → EC2 → Instances
Selecionar VM1
Instance state → Terminate instance
Terminate
⚠️ Atenção: Terminar = deletar permanentemente (não é "stop")

✅ EC2 terminada (economiza ~$8.50/mês)

8.5 Deletar Certificados (Opcional)
AWS Console → Certificate Manager
Selecionar certificado server
Actions → Delete
Confirmar
Repetir para client1.domain.tld
✅ Certificados deletados (não cobram, mas boa prática limpar)

8.6 Deletar Security Groups (Opcional)
⚠️ NÃO delete o security group "default"!

Se criou security groups adicionais (ex: ssh-access):

EC2 → Security Groups
Selecionar grupo criado
Actions → Delete security groups
8.7 Deletar Arquivos Locais (Opcional)
Linux/Mac:

bash
rm -rf ~/certificados-vpn/
rm -rf ~/efs-local/
rm -rf ~/chaves-pem/
Windows (PowerShell):

PowerShell
Remove-Item -Recurse -Force C:\certificados-vpn\
Remove-Item -Recurse -Force C:\chaves-pem\
8.8 Verificar Custos
Passo 1: Billing Dashboard
AWS Console → Billing Dashboard
Bills → Selecionar mês atual
Verificar serviços com cobrança
Passo 2: Verificar Free Tier
Free Tier (menu lateral)
Ver uso de recursos Free Tier
Passo 3: Confirmar recursos deletados
Verificar em cada serviço:

✅ EC2: 0 instances running
✅ EFS: 0 file systems
✅ VPC: 0 client VPN endpoints
✅ Certificate Manager: 0 certificates (ou apenas os que você usa)
8.9 Configurar Billing Alerts (Recomendado)
Para evitar surpresas:

Billing Dashboard → Billing preferences
Habilitar:
☑️ Receive PDF Invoice By Email
☑️ Receive Free Tier Usage Alerts
☑️ Receive Billing Alerts
Email: seu email
Save preferences
Criar alarme de custo:

CloudWatch → Alarms → Billing
Create alarm
Configurar:
Threshold: $10 (ou valor desejado)
Email: seu email
Create alarm
8.10 Checklist Final
Confirme que tudo foi deletado:

✅ Client VPN Endpoint deletado
✅ EFS deletado
✅ EC2 terminada
✅ Certificados deletados (opcional)
✅ VPN desconectada localmente
✅ EFS desmontado localmente
✅ Arquivos locais removidos (opcional)
�� Billing Dashboard verificado
✅ Billing alerts configurados
✅ Limpeza completa! Nenhuma cobrança futura.

RESUMO FINAL
🎉 Parabéns! Você completou o tutorial!
O que você aprendeu
✅ Criar e configurar Amazon EFS (NFS gerenciado na AWS)
✅ Configurar Client VPN com autenticação por certificados SSL/TLS
✅ Gerar certificados usando OpenVPN Easy-RSA
✅ Configurar Security Groups para comunicação NFS
✅ Montar NFS4 em Linux, macOS e Windows (3 métodos)
✅ Implementar split-tunneling para otimizar tráfego
✅ Solucionar problemas comuns de VPN e NFS
✅ Gerenciar custos AWS e limpar recursos

🏗️ Arquitetura Final Implementada
Code
[Máquina Local] → [VPN TLS] → [AWS VPC] → [EFS NFS4]
       ↓                           ↓
  OpenVPN Client           Security Groups
  IP: 10.200.0.x          (default = all traffic)
       ↓                           ↓
  Split-tunnel               EC2 também acessa
(só AWS usa VPN)              mesmo EFS
💡 Casos de Uso Reais
Desenvolvimento híbrido:

Código rodando localmente
Assets (imagens, vídeos) no EFS AWS
Colaboração em tempo real
Backup automático:

Scripts locais salvam no EFS
Redundância automática da AWS
Lifecycle policies para arquivamento
Trabalho remoto:

Acesso seguro ao file server corporativo
De qualquer lugar do mundo
Sem VPN tradicional site-to-site
CI/CD híbrido:

Pipeline local lê/escreve no EFS de produção
Testes com dados reais
Deploy automatizado
🚀 Próximos Passos
Para Produção
EFS Regional (multi-AZ):

Maior disponibilidade
Redundância automática
Custo: $0.30/GB/mês vs $0.16/GB/mês
MFA no Client VPN:

Adicionar autenticação de múltiplos fatores
Integração com AWS Directory Service
Maior segurança
Provisioned Throughput:

Para cargas de trabalho pesadas
Throughput garantido
Monitorar e ajustar conforme necessário
EFS Lifecycle:

Mover arquivos antigos para Infrequent Access
Custo: $0.025/GB/mês
Economia de até 85%
Monitoramento:

CloudWatch metrics
Alarmes de throughput e IOPS
Logs de acesso (CloudTrail)
Para Aprendizado
Explorar outros serviços AWS:

FSx (Windows File Server gerenciado)
Storage Gateway (híbrido on-premises)
S3 (object storage)
Aprofundar em VPN:

Site-to-Site VPN
AWS Direct Connect
Transit Gateway
Segurança avançada:

IAM policies para EFS
KMS encryption
VPC Flow Logs
📚 Referências
Documentação Oficial AWS
Amazon EFS User Guide
AWS Client VPN Administrator Guide
AWS Certificate Manager
VPC Security Groups
Downloads
OpenVPN Connect (todos os SOs)
Git for Windows
WinFSP (Windows)
rclone (todos os SOs)
Ferramentas Úteis
AWS Pricing Calculator
IP Subnet Calculator
OpenVPN Easy-RSA (GitHub)
Comunidade
AWS Forums - EFS
Stack Overflow - AWS EFS Tag
Reddit r/aws
📞 Suporte
Problemas?
Consulte PARTE 7: TROUBLESHOOTING
Verifique logs:
OpenVPN Connect → Enable log
AWS CloudWatch Logs
Confirme configurações:
Security Groups
VPN endpoint status
Certificados no .ovpn
AWS Support
AWS Support Center
Basic Plan: Incluído (suporte fórum)
Developer Plan: $29/mês (suporte técnico)
📝 Notas Finais
⚠️ Segurança
Chaves privadas:

NUNCA commite .key files em repositórios públicos
Permissões: chmod 400 (Linux/Mac)
Armazene em local seguro e criptografado
Security Groups:

Em produção, restrinja IPs de origem
Não use 0.0.0.0/0 em ambientes críticos
Revise regras periodicamente
Certificados:

Renove certificados antes do vencimento
Use certificados diferentes por ambiente (dev/prod)
Revogue certificados comprometidos
💰 Custos
Recursos que cobram sempre:

Client VPN Endpoint: ~$36/mês (sempre ativo)
EC2 running: ~$8.50/mês
Recursos que cobram por uso:

EFS: $0.16/GB/mês (só o que usar)
VPN connections: $0.05/hora (só quando conectado)
Dica: Delete quando não estiver usando!

🎯 Performance
EFS:

Throughput: 50 MB/s por TB (Bursting mode)
Para mais, use Provisioned Throughput
Ideal para: compartilhamento de arquivos, CMS, home directories
VPN:

Latência adicional: ~10-50ms (depende da internet)
Split-tunnel reduz impacto
UDP é mais rápido que TCP

📜 Licença
Este tutorial é fornecido "como está", sem garantias de qualquer tipo.

Pode ser usado livremente para fins educacionais e não comerciais.

Para uso comercial, consulte as licenças dos softwares utilizados:

AWS: AWS Customer Agreement
OpenVPN: GPLv2
rclone: MIT License
🔄 Histórico de Versões
v1.0 (Março 2026):

✅ Versão inicial completa
✅ Suporte Linux, macOS, Windows
✅ 3 métodos Windows (WSL, Client for NFS, rclone)
✅ Troubleshooting detalhado
✅ Guia de limpeza de recursos
FIM DO TUTORIAL

Obrigado por usar este tutorial! Se foi útil, considere dar uma ⭐ no repositório!

Dúvidas? Abra uma Issue no GitHub:
https://github.com/casarineduardo1/tutorial-efs-vpn
