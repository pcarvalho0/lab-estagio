
# LAB ESTÁGIO

**Documentação técnica das atividades e projetos desenvolvidos durante o estágio.**

---

## 1. Sobre o projeto

Este repositório tem como finalidade centralizar e documentar as atividades práticas desenvolvidas durante o estágio, registrando procedimentos técnicos, configurações, testes, soluções aplicadas e conhecimentos adquiridos.

A documentação está organizada em ciclos de desenvolvimento, permitindo acompanhar cronologicamente a evolução das atividades e dos projetos.

## 2. Tecnologias e ferramentas

| Categoria | Tecnologias |
|---|---|
| Sistemas operacionais | Ubuntu Desktop, Ubuntu Server e Windows |
| Virtualização | VMware Workstation |
| Containers | Docker Desktop e Docker Compose |
| Monitoramento | Zabbix e Grafana |
| Banco de dados | PostgreSQL, MariaDB / MySQL |
| Redes | TCP/IP, SSH e conectividade de rede |
| Linguagens e consultas | SQL, Bash e Python |

---

## 3. Ciclos de desenvolvimento

### Ciclo 1 — Infraestrutura e Monitoramento

**Escopo:** Semanas 01 a 08

Primeiro ciclo dedicado à preparação do ambiente de laboratório, administração de servidores Linux e implementação de uma estrutura de monitoramento integrada entre Zabbix e Grafana.

| Semana | Atividade | Documentação |
|:---:|---|---|
| 01 | Instalação e configuração do Ubuntu Desktop em máquina virtual | [Acessar](ciclo-1/semana-01-vm-desktop-linux.md) |
| 02 | Estudo e utilização de comandos do terminal Linux | [Acessar](ciclo-1/semana-02-terminal-linux.md) |
| 03 | Instalação do Ubuntu Server, configuração de rede e acesso SSH | [Acessar](ciclo-1/semana-03-ubuntu-server-ssh-rede.md) |
| 04 | Instalação e configuração do Zabbix Server | [Acessar](ciclo-1/semana-04-instalacao-zabbix-server.md) |
| 05 | Instalação do Grafana e integração com o Zabbix | [Acessar](ciclo-1/semana-05-instalacao-grafana.md) |
| 06 | Instalação e configuração do Zabbix Agent na VM Desktop | [Acessar](ciclo-1/semana-06-zabbix-agent-vm-desktop.md) |
| 07 | Criação de triggers, alertas e análise de incidentes | [Acessar](ciclo-1/semana-07-disponibilidade-e-incidentes.md) |
| 08 | Implementação dos indicadores de disponibilidade, MTTR e MTBF no dashboard principal | [Acessar](ciclo-1/semana-08-metricas-de-confiabilidade.md) |

**Resultado do ciclo**

Implementação de um ambiente de monitoramento integrado, permitindo acompanhar indicadores de utilização de CPU, memória RAM, disco e conectividade. Também foram desenvolvidos painéis de alertas e indicadores de disponibilidade e confiabilidade, incluindo MTTR e MTBF.

**Documentação completa:** [Acessar o Ciclo 1](ciclo-1/README.md).

### Ciclo 2 — Git, Docker e SQL

**Escopo:** Semanas 10 e 11.

| Semana | Atividade | Documentação |
|:---:|---|---|
| 10 | Instalação do Docker Desktop, criação de containers e preparação da migração do Zabbix para Docker | [Acessar](ciclo-2/semana-10-docker-zabbix.md) |
| 11 | Configuração do PostgreSQL com Docker Compose, conexão pelo DBeaver e persistência de dados utilizando Docker Volumes | [Acessar](ciclo-2/semana-11-postgresql/README.md) |

**Objetivo do ciclo**

Aplicar conceitos de containerização para estruturar ambientes de serviços, compreender o funcionamento de imagens, containers, volumes, redes e Docker Compose, além de reproduzir serviços em containers e trabalhar com bancos de dados relacionais.

**Resultado da Semana 10**

Instalação e preparação do Docker Desktop com WSL 2, execução de containers de teste, configuração inicial do ambiente Docker Compose e preparação da migração do Zabbix Server, Frontend e banco MySQL a partir da instalação existente no Ubuntu Server.

**Resultado da Semana 11**

Configuração de um ambiente PostgreSQL 16 utilizando Docker Compose, com acesso externo pelo DBeaver. Implementação de volume persistente para armazenamento dos dados e realização de testes que comprovaram a preservação das informações após a remoção e recriação do container.

---

## 4. Padrão de documentação

As documentações seguem uma estrutura padronizada, contemplando:

- Objetivo da atividade.
- Pré-requisitos e ferramentas utilizadas.
- Procedimentos e configurações realizadas.
- Comandos executados.
- Problemas identificados e soluções aplicadas.
- Resultados obtidos e evidências.

## 5. Considerações

Este repositório será atualizado continuamente conforme o avanço das atividades do estágio.

As documentações são destinadas ao registro técnico e à consulta dos procedimentos realizados. Informações confidenciais, credenciais, senhas e tokens não devem ser disponibilizados publicamente.

---

**LAB ESTÁGIO**  
*Registro técnico e evolução dos projetos desenvolvidos durante o estágio.*
