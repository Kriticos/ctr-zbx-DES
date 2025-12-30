# ctr-zbx-DES

Ambiente Docker Compose para Zabbix Server, Frontend e Agent com suporte ODBC (SQL Server) no Zabbix Server.

## Visao geral

- Zabbix Server: build local via `Dockerfile` com drivers ODBC do SQL Server.
- Zabbix Frontend: interface web baseada em Apache.
- Zabbix Agent 2: agente para monitoramento.
- Rede externa: `network-share` com IPs estaticos.
- Banco de dados: MySQL/MariaDB externo (ex.: container `ctr-mysql-DES`).

## Pre-requisitos

- [Docker e Docker Compose](https://docs.docker.com/engine/install/)
- Rede Docker externa `network-share` criada.
- Banco MySQL/MariaDB disponivel e acessivel na rede.
- (Opcional) SQL Server acessivel para integracoes ODBC.

## Configuracao rapida

1) Crie a rede externa (ajuste a subnet se necessario):

```bash
docker network create --driver bridge network-share --subnet=172.18.0.0/16
```

2) Ajuste as variaveis em `.env`:

- Hostnames, portas e IPs dos containers.
- Parametros do banco MySQL/MariaDB.
- Caminhos de volumes (ex.: `VOL_ODBCINI_PATH`).

3) Configure o ODBC (se for usar SQL Server):

```bash
cp odbc/odbc.ini.example odbc/odbc.ini
```

Edite `odbc/odbc.ini` com host, base e credenciais.

4) Crie a base de dados do Zabbix no MySQL/MariaDB:

```bash
docker exec -it ctr-mysql-DES mysql -u root -p
```

```sql
CREATE DATABASE IF NOT EXISTS zabbix
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

CREATE USER IF NOT EXISTS 'zabbix'@'%' IDENTIFIED BY 'PASSWORD';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'%';
FLUSH PRIVILEGES;
```

5) Suba os containers:

```bash
docker compose up -d --build
```

## Acesso ao Frontend

Acesse no navegador:

```
http://IP_DO_SERVIDOR:4080
```

## Operacoes comuns

- Ver status:

```bash
docker ps | grep zbx
```

- Logs do server:

```bash
docker logs -f srv-zbx
```

## Estrutura do projeto

```
.
├── docker-compose.yml
├── Dockerfile
├── .env
├── odbc/
│   ├── odbc.ini
│   └── odbc.ini.example
└── old/
    └── README.md
```

## Notas

- O `Dockerfile` instala `msodbcsql18` e `mssql-tools18` para habilitar consultas ODBC.
- Garanta que o volume `VOL_ODBCINI_PATH` aponte para o `odbc.ini` correto.
- Evite commitar credenciais reais no `.env`.
