
# Semana 10 — Docker e Containerização do Zabbix

## 1. Objetivo

Iniciar o segundo ciclo de desenvolvimento com o estudo e a utilização do Docker Desktop, explorando a criação, execução e administração de containers.

A atividade também tem como objetivo iniciar a migração do ambiente Zabbix, anteriormente instalado em uma máquina virtual Ubuntu Server, para uma estrutura baseada em containers Docker, preservando o banco de dados e as configurações existentes.

## 2. Ambiente utilizado

- Sistema operacional principal: Windows.
- Virtualização: VMware Workstation.
- Sistema original do monitoramento: Ubuntu Server.
- Containerização: Docker Desktop.
- Orquestração: Docker Compose.
- Banco de dados: MySQL 8.4.
- Monitoramento: Zabbix 7.0.31.

### Ambiente original do Zabbix

Antes da migração, foi realizado um levantamento da instalação existente no Ubuntu Server.

| Componente | Versão / Configuração |
|---|---|
| Zabbix Server | 7.0.31 |
| Zabbix Agent | 7.0.31 |
| MySQL | 8.4.13 |
| Apache | 2.4.66 |
| PHP | 8.5 |
| Zabbix Frontend | 7.0.31 |
| Banco de dados | zabbix |
| Usuário do banco | zabbix |
| Hostname do Agent | Zabbix server |

## 3. Instalação e preparação do Docker Desktop

Durante a instalação do Docker Desktop, foi identificado um problema relacionado à ausência de recursos necessários do Windows.

O instalador informou que o recurso Virtual Machine Platform não estava habilitado e que também era necessário habilitar o Windows Subsystem for Linux (WSL).

A solução foi habilitar os componentes pelo PowerShell executado como administrador.

**Habilitação do WSL:**

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

**Habilitação do Virtual Machine Platform:**

```powershell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

Após a execução dos comandos, foi realizado o reinício do Windows para aplicar as alterações.

## 4. Primeiros testes com containers

Após a preparação do Docker Desktop, foram realizados testes para compreender a execução de containers e a utilização de portas.

### 4.1. Hello World

Foi utilizado o comando:

```powershell
docker run --name meu-hello-world hello-world
```

O container executou a mensagem de confirmação do Docker e encerrou automaticamente.

O comportamento foi considerado normal, pois a imagem Hello World realiza uma execução pontual, sem manter um serviço ativo.

Para executar novamente:

```powershell
docker start -a meu-hello-world
```

### 4.2. Nginx

Foi criado um container utilizando a imagem Nginx:

```powershell
docker run -d --name meu-nginx -p 8080:80 nginx
```

Foi realizado o mapeamento da porta 8080 do Windows para a porta 80 do container.

Durante o primeiro teste, ocorreu um erro relacionado à posição incorreta do parâmetro `-p` no comando Docker. O container foi removido e recriado com a sintaxe correta.

A interface foi validada pelo navegador:

`http://localhost:8080`

## 5. Preparação da migração do Zabbix

Com os testes iniciais concluídos, foi iniciada a preparação da migração do ambiente de monitoramento.

A estratégia adotada foi utilizar Docker Compose para organizar os serviços em containers independentes.

### 5.1. Estrutura planejada

| Container | Responsabilidade |
|---|---|
| zabbix-mysql | Banco de dados do Zabbix |
| zabbix-server | Processamento do monitoramento |
| zabbix-web | Interface gráfica do Zabbix |
| Zabbix Agent | Coleta de métricas do ambiente monitorado |

### 5.2. Preparação do diretório

Foi criado o diretório do projeto no Windows:

```powershell
mkdir C:\docker-zabbix
cd C:\docker-zabbix
```

Nesse diretório foram preparados os arquivos:

- `docker-compose.yml`: definição dos serviços e containers.
- `.env`: armazenamento das variáveis de ambiente e credenciais.
- `zabbix_backup.sql`: backup do banco original.

### 5.3. Configuração do Docker Compose

Foi elaborado um arquivo `docker-compose.yml` utilizando:

- MySQL 8.4.
- Zabbix Server 7.0.31.
- Zabbix Frontend 7.0.31 com Nginx.

Também foram definidos:

- Volume persistente para os dados do MySQL.
- Rede interna para comunicação entre os serviços.
- Verificação de saúde do banco de dados.
- Reinicialização automática dos containers.
- Mapeamento da porta 10051 para o Zabbix Server.
- Mapeamento da porta 8081 para o Frontend.

### 5.4. Download das imagens

Foi executado:

```powershell
docker compose config
docker compose pull
```

As imagens do MySQL, Zabbix Server e Zabbix Frontend foram baixadas com sucesso.

## 6. Backup e transferência do banco de dados

Para preservar os dados da instalação original, foi realizado um backup do banco `zabbix` diretamente no Ubuntu Server.

**Comando utilizado:**

```bash
sudo mysqldump --single-transaction --routines --triggers --events zabbix > ~/zabbix_backup.sql
```

O arquivo gerado foi transferido para o Windows utilizando SCP:

```powershell
scp pedro@192.168.146.100:~/zabbix_backup.sql C:\docker-zabbix\
```

O backup foi transferido com sucesso, apresentando aproximadamente 59 MB.

### 6.1. Cópia do backup para o container MySQL

Após a criação e inicialização do container `zabbix-mysql`, o arquivo foi copiado para seu sistema de arquivos:

```powershell
docker cp .\zabbix_backup.sql zabbix-mysql:/tmp/zabbix_backup.sql
```

### 6.2. Restauração do banco

A importação foi realizada utilizando:

```powershell
docker exec -it zabbix-mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" zabbix < /tmp/zabbix_backup.sql'
```

A estrutura do banco foi posteriormente verificada por meio da listagem das tabelas existentes.

```powershell
docker exec -it zabbix-mysql mysql -uroot -p -D zabbix -e "SHOW TABLES;"
```

## 7. Situação atual e próximas atividades

Ao final desta etapa, foram realizados:

- Preparação do Docker Desktop e WSL 2.
- Teste de execução do container Hello World.
- Criação e validação do container Nginx.
- Download das imagens do Zabbix e MySQL.
- Criação do container MySQL 8.4.
- Criação de volume persistente.
- Backup e transferência do banco original.
- Importação do banco Zabbix para o MySQL em Docker.
- Verificação da estrutura de tabelas do banco restaurado.

A migração ainda está em andamento. A inicialização e validação do Zabbix Server, Frontend e Agent, incluindo a conferência das portas publicadas e a integridade dos dados, permanecem como próximas atividades.

### Próximos passos

1. Inicializar o Zabbix Server e o Frontend.
2. Verificar a comunicação entre os serviços.
3. Acessar a interface pelo navegador.
4. Validar os hosts, usuários, templates e itens recuperados.
5. Configurar o Zabbix Agent para monitoramento do ambiente.
6. Validar a persistência dos dados e a estabilidade dos containers.

## 8. Principais comandos Docker utilizados

Durante a atividade, foram utilizados os seguintes comandos para criação, execução e gerenciamento de containers.

**Criar e executar um container:**

```powershell
docker run --name meu-hello-world hello-world
```

**Criar container Nginx com mapeamento de portas:**

```powershell
docker run -d --name meu-nginx -p 8080:80 nginx
```

**Listar containers em execução:**

```powershell
docker ps
```

**Listar todos os containers:**

```powershell
docker ps -a
```

**Visualizar imagens baixadas:**

```powershell
docker images
```

**Consultar logs de um container:**

```powershell
docker logs meu-nginx
```

**Renomear um container:**

```powershell
docker rename meu-nginx nginx-web
```

**Iniciar ou parar um container:**

```powershell
docker start nginx-web
docker stop nginx-web
```

**Copiar arquivos para dentro de um container:**

```powershell
docker cp .\zabbix_backup.sql zabbix-mysql:/tmp/zabbix_backup.sql
```

**Gerenciar serviços com Docker Compose:**

```powershell
docker compose config
docker compose pull
docker compose up -d mysql
docker compose up -d zabbix-server zabbix-web
```

Esses comandos foram utilizados para testar o funcionamento do Docker, administrar containers e preparar a estrutura de migração do ambiente Zabbix.

---

**LAB ESTÁGIO**  
*Registro técnico — Ciclo 2, Semana 10.*
