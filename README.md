# Docker Centralized Logging Stack

Projecto de Home Lab para centralização e monitorização de logs de contentores Docker, utilizando Grafana Alloy, Loki e Grafana.

## Arquitectura

O ambiente é composto por três máquinas:

**1. Servidor Odoo 1 (VMware Workstation)**
- Odoo e PostgreSQL executados em Docker.
- Grafana Alloy para recolha e encaminhamento dos logs.

**2. Servidor Odoo 2 (VMware Workstation)**
- Odoo e PostgreSQL executados em Docker.
- Grafana Alloy para recolha e encaminhamento dos logs.

**3. Máquina principal (Host)**
- Grafana Loki para armazenamento e centralização dos logs.
- Grafana Alloy para recolha de logs.
- Grafana para consulta e visualização através de dashboards.

Os logs dos dois servidores Odoo são encaminhados para o Loki, permitindo a sua consulta e análise centralizada através do Grafana.

## Tecnologias utilizadas

- VMware Workstation
- Ubuntu Server
- Docker e Docker Compose
- Grafana Alloy
- Grafana Loki
- Grafana
- Odoo 15
- PostgreSQL 13

## Estrutura do projecto

- `server-with-docker-odoo/`: configurações do Odoo, PostgreSQL e recolha de logs.
- `server-with-grafana/`: configurações do Loki, Alloy e Grafana.
- `README.md`: documentação do projecto.

## Implementação

### 1. Servidores Odoo

Nos dois servidores virtuais, aceder à pasta:

```bash
cd server-with-docker-odoo
```

Iniciar Odoo e PostgreSQL:

```bash
docker compose up -d
```

### 2. Configurar o Alloy

Criar o ficheiro `.env` na pasta do projecto:

```bash
nano .env
```

Adicionar as seguintes variáveis:

```env
LOKI_URL=http://IP_DO_SERVIDOR_LOKI:3100/loki/api/v1/push
SERVER_NAME=srv-a
```

No segundo servidor, alterar o identificador:

```env
LOKI_URL=http://IP_DO_SERVIDOR_LOKI:3100/loki/api/v1/push
SERVER_NAME=srv-b
```

O `LOKI_URL` indica o endereço para onde os logs serão enviados, enquanto `SERVER_NAME` identifica a origem dos logs.

Iniciar o serviço de recolha:

```bash
docker compose -f compose.logs.yml up -d
```

### 3. Máquina principal – Monitorização

Aceder à pasta:

```bash
cd server-with-grafana
```

Iniciar os serviços:

```bash
docker compose up -d
```

### 4. Aceder ao Grafana

Abrir no navegador:

```text
http://IP_DA_MAQUINA_PRINCIPAL:3000
```

O Loki é utilizado como fonte de dados para consultar os logs no Grafana.

## Funcionalidades

- Recolha de logs dos contentores Docker.
- Centralização de logs no Loki.
- Pesquisa e filtragem de logs.
- Dashboards para visão geral e análise de erros.

## Objectivo

Aplicar na prática conceitos de Logging e observabilidade, centralizando os logs de múltiplos servidores numa única solução de monitorização.
