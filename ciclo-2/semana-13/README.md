# Semana 13 — Integração Zabbix API com PostgreSQL

## Objetivo

Desenvolver uma integração utilizando Python para consultar informações dos hosts monitorados pelo Zabbix por meio de sua API e armazenar os dados automaticamente no PostgreSQL.

## Ambiente utilizado

- Windows como máquina principal.
- VMware Workstation.
- Ubuntu Server com Zabbix 7.0.31.
- PostgreSQL 16 em container Docker.
- DBeaver para gerenciamento do banco de dados.
- Visual Studio Code para desenvolvimento.
- Python com ambiente virtual (`venv`).

## Desenvolvimento

### 1. Configuração do ambiente Python

Foi criado o projeto `integracao-zabbix`, com um ambiente virtual para instalação e gerenciamento das dependências.

Bibliotecas utilizadas:

- `requests`: comunicação com a API do Zabbix.
- `psycopg2-binary`: conexão com o PostgreSQL.

### 2. Configuração da API do Zabbix

Foi criado um token de autenticação no Zabbix, associado ao usuário Admin.

A comunicação foi testada utilizando requisições HTTP POST e JSON-RPC, confirmando o acesso à API na versão 7.0.31.

### 3. Preparação do banco de dados

A tabela `ativos` recebeu duas novas colunas para armazenar as informações obtidas pela integração:

- `zabbix_hostid`: identificador único do host no Zabbix, com restrição UNIQUE.
- `disponibilidade`: armazenamento da situação de disponibilidade do host.

Também foram associados os registros existentes aos respectivos identificadores do Zabbix.

### 4. Desenvolvimento da integração

Foi criado o arquivo `integracao.py`, responsável por realizar a comunicação entre os sistemas.

O script executa as seguintes operações:

- Autenticação na API do Zabbix utilizando token.
- Consulta dos hosts cadastrados por meio do método `host.get`.
- Coleta dos identificadores e nomes dos hosts.
- Consulta das interfaces de rede e seus endereços IP.
- Verificação da disponibilidade das interfaces dos agentes.
- Conexão com o PostgreSQL.
- Inserção e atualização dos registros na tabela `ativos`.

Foi utilizado `ON CONFLICT` com o identificador `zabbix_hostid` para evitar registros duplicados durante as sincronizações.

### 5. Testes realizados

A integração foi executada com sucesso, retornando os hosts cadastrados no Zabbix e sincronizando suas informações com o PostgreSQL.

Resultados obtidos:

- Zabbix Server: disponibilidade `disponivel`.
- Ubuntu Desktop: disponibilidade `indisponivel`.
- Docker Host: mantido no banco de dados sem associação à API do Zabbix.

Os endereços IP e os identificadores também foram conferidos diretamente no DBeaver.

## Problemas encontrados e soluções

**1. Falha na inicialização do MySQL após atualização automática**

Problema: uma atualização automática do Ubuntu interrompeu o funcionamento do MySQL, impedindo também a inicialização adequada do Zabbix Server.

Solução: foram analisados os serviços e logs, identificados problemas durante a reinicialização e realizados os procedimentos necessários para recuperar os serviços.

**2. Erro de autenticação na API (Not authorized)**

Problema: o Apache não estava encaminhando corretamente o cabeçalho Authorization ao PHP.

Solução: foi adicionada a diretiva `SetEnvIfNoCase` no arquivo `apache2.conf`, permitindo o encaminhamento do token. Após reiniciar o Apache, a autenticação funcionou.

**3. Erro de interpretação do JSON**

Problema: a requisição inicial enviada pelo PowerShell apresentava erro de formatação JSON.

Solução: a requisição foi reconstruída utilizando `ConvertTo-Json` e `Invoke-RestMethod`.

**4. Erro de indentação no código Python**

Problema: parte do processamento estava fora do laço responsável por percorrer os hosts, fazendo com que apenas um deles fosse exibido.

Solução: a indentação foi corrigida, permitindo processar todos os hosts individualmente.

## Resultado final

A integração entre Zabbix, Python e PostgreSQL foi implementada e validada.

O processo permite consultar automaticamente os hosts monitorados, obter informações de suas interfaces e sincronizar os dados com o banco de dados, mantendo os registros atualizados sem duplicações.

## Estrutura do projeto

```text
integracao-zabbix/
│
├── venv/
│
└── integracao.py
```

## Principais tecnologias e conceitos aplicados

- API REST e JSON-RPC.
- Autenticação por API Token.
- Python e integração entre sistemas.
- Requisições HTTP.
- PostgreSQL e comandos SQL.
- INSERT e UPDATE.
- ON CONFLICT para evitar duplicações.
- Coleta de informações de monitoramento.
- Comunicação entre máquinas virtuais e containers.
