# 🐳 Cluster Docker Swarm com Vagrant

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?style=for-the-badge&logo=vagrant&logoColor=white)](https://www.vagrantup.com/)
[![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)](https://www.virtualbox.org/)

## 📋 Sobre o Projeto

Projeto desenvolvido como parte do **Desafio de Projeto DIO** - Criando um Cluster Swarm Local com Vagrant. Provisionamento automático de um cluster Docker Swarm utilizando máquinas virtuais gerenciadas pelo Vagrant.

## 🏗️ Arquitetura do Cluster

```
┌─────────────────────────────────────────────────────────┐
│                    DOCKER SWARM CLUSTER                   │
├──────────────┬──────────────────────────────────────────┤
│              │                                           │
│   MANAGER    │              WORKERS                      │
│              │                                           │
│  ┌────────┐  │  ┌────────┐  ┌────────┐  ┌────────┐    │
│  │ master │  │  │ node01 │  │ node02 │  │ node03 │    │
│  │        │  │  │        │  │        │  │        │    │
│  │ .10    │  │  │ .11    │  │ .12    │  │ .13    │    │
│  └────────┘  │  └────────┘  └────────┘  └────────┘    │
│              │                                           │
│   Líder do   │     Réplicas de Serviços                 │
│   Cluster    │                                           │
└──────────────┴──────────────────────────────────────────┘
      Rede Privada: 192.168.56.0/24
```

## 🖥️ Especificações das Máquinas Virtuais

| Nome     | IP Fixo         | Função  | Memória | CPU | SO            |
|----------|-----------------|---------|---------|-----|---------------|
| master   | 192.168.56.10   | Manager | 1024 MB | 1   | Ubuntu 20.04  |
| node01   | 192.168.56.11   | Worker  | 1024 MB | 1   | Ubuntu 20.04  |
| node02   | 192.168.56.12   | Worker  | 1024 MB | 1   | Ubuntu 20.04  |
| node03   | 192.168.56.13   | Worker  | 1024 MB | 1   | Ubuntu 20.04  |

## 📁 Estrutura do Projeto

```
docker-swarm-cluster/
├── Vagrantfile           # Configuração das VMs e provisionamento
├── docker.sh             # Script de instalação do Docker
├── .gitignore            # Arquivos ignorados pelo Git
└── README.md             # Documentação do projeto
```

## 🚀 Pré-requisitos

- [VirtualBox](https://www.virtualbox.org/)
- [Vagrant](https://www.vagrantup.com/)
- [Git](https://git-scm.com/) (opcional)

## 💻 Como Executar

### 1. Clone o repositório
```bash
git clone https://github.com/SEU_USERNAME/docker-swarm-cluster.git
cd docker-swarm-cluster
```

### 2. Inicie o cluster
```bash
vagrant up
```

### 3. Acesse o nó manager
```bash
vagrant ssh master
```

### 4. Verifique o status do cluster
```bash
sudo docker node ls
```

### 5. (Opcional) Teste com um serviço
```bash
sudo docker service create --name webserver --replicas 4 -p 8080:80 nginx
sudo docker service ps webserver
curl http://localhost:8080
```

## ✅ Evidência de Funcionamento

```bash
vagrant@master:~$ sudo docker node ls
ID                            HOSTNAME   STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
xnbcwwrqzqahgimwqq2gxl8j8 *   master     Ready     Active         Leader           28.1.1
9rzn1kvbaqq7jrcbwvwn6zs80     node01     Ready     Active                          28.1.1
k9gvqfswc4amfwpxzn7vdyd2d     node02     Ready     Active                          28.1.1
lo088to12uvqy68gmnmx80k4o     node03     Ready     Active                          28.1.1
```

## 🛠️ Comandos Úteis

| Comando | Descrição |
|---------|-----------|
| `vagrant up` | Iniciar todas as VMs |
| `vagrant ssh [nome]` | Acessar uma VM específica |
| `vagrant status` | Verificar status das VMs |
| `vagrant halt` | Parar todas as VMs |
| `vagrant destroy -f` | Remover todas as VMs |
| `sudo docker node ls` | Listar nós do Swarm |
| `sudo docker service ls` | Listar serviços ativos |

## 🎯 Funcionalidades Implementadas

- ✅ Provisionamento automatizado de 4 VMs com Vagrant
- ✅ Configuração de IPs fixos para comunicação interna
- ✅ Instalação automática do Docker em todas as VMs
- ✅ Configuração do nó Master como Manager do Swarm
- ✅ Adição automática dos Workers ao cluster
- ✅ Cluster Swarm funcional e pronto para deploy

## 👤 Autor

**Seu Nome**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SEU_USERNAME)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/SEU_PERFIL)

---

### ⭐ Desafio de Projeto DIO - Docker Fundamentals

**Status:** ✅ Concluído
