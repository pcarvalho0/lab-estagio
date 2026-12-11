# Semana 12 — Modelagem SQL e Integração com Zabbix

## Objetivo

Desenvolver um banco de dados relacional utilizando PostgreSQL para armazenar informações da infraestrutura de TI monitorada pelo Zabbix.

A atividade teve como objetivo praticar a criação de tabelas, definição de relacionamentos, utilização de restrições de integridade, manipulação de registros e consultas SQL.

Também foi iniciada a preparação para integrar o banco de dados PostgreSQL com a API do Zabbix, permitindo futuramente coletar informações reais da infraestrutura.

---

## 1. Modelagem do Banco de Dados

Foi desenvolvido um modelo relacional composto por três tabelas principais:

### Tabela `ativos`

Armazena informações dos equipamentos e servidores da infraestrutura.

Principais campos:
- `id_ativo`: identificador único do ativo.
- `nome`: nome do equipamento.
- `tipo`: categoria do equipamento.
- `endereco_ip`: endereço IP.
- `sistema_operacional`: sistema operacional utilizado.
- `status`: situação do ativo.

### Tabela `servicos`

Armazena os serviços associados a cada ativo.

Principais campos:
- `id_servico`: identificador único do serviço.
- `id_ativo`: referência ao ativo relacionado.
- `nome`: nome do serviço.
- `descricao`: descrição do serviço.
- `porta`: porta utilizada.
- `status`: situação do serviço.

### Tabela `incidentes`

Armazena os incidentes associados aos serviços monitorados.

Principais campos:
- `id_incidente`: identificador único do incidente.
- `id_servico`: referência ao serviço relacionado.
- `titulo`: título do incidente.
- `descricao`: descrição do problema.
- `prioridade`: prioridade do incidente.
- `status`: situação do incidente.
- `data_abertura`: data de abertura.
- `data_fechamento`: data de resolução.

---

## 2. Relacionamentos

O banco de dados utiliza os seguintes relacionamentos:

- Um ativo pode possuir vários serviços.
- Um serviço pode possuir vários incidentes.

Os relacionamentos foram implementados utilizando chaves estrangeiras (`FOREIGN KEY`).

Também foram utilizadas chaves primárias (`PRIMARY KEY`) para identificar exclusivamente os registros de cada tabela.

---

## 3. Restrições de Integridade

Foram implementadas restrições para garantir a consistência dos dados:

- `NOT NULL`: impede valores nulos em campos obrigatórios.
- `UNIQUE`: impede endereços IP duplicados.
- `DEFAULT`: define valores iniciais automaticamente.
- `FOREIGN KEY`: garante a integridade dos relacionamentos.

Na tabela `incidentes`, também foi criada uma validação para garantir que a data de fechamento não seja anterior à data de abertura.

Outra restrição garante que:
- Um incidente resolvido obrigatoriamente tenha uma data de fechamento.
- Um incidente não resolvido não possua data de fechamento.

---

## 4. Inserção de Dados

Foram inseridos registros de exemplo para representar a infraestrutura do laboratório.

### Ativos cadastrados

- Zabbix Server
- Ubuntu Desktop
- Docker Host

### Serviços cadastrados

- Zabbix Server
- Apache
- MySQL
- Docker
- PostgreSQL
- Zabbix Agent
- Grafana

### Incidentes cadastrados

- Falha no monitoramento.
- Frontend indisponível.
- Banco de dados parado.

Os registros foram utilizados para testar os relacionamentos entre as tabelas e executar consultas SQL.

---

## 5. Consultas SQL e Testes

Foram realizadas consultas utilizando `SELECT` e `INNER JOIN` para relacionar informações das três tabelas.

Também foram realizados testes de atualização de registros com o comando `UPDATE`.

### Teste de relacionamento

Foi executada uma consulta relacionando incidentes, serviços e ativos.

O resultado demonstrou que os registros estavam associados corretamente por meio das chaves estrangeiras.

### Teste de restrições

Foi realizada uma tentativa de marcar um incidente como resolvido sem informar a data de fechamento.

O PostgreSQL bloqueou a operação, demonstrando que a restrição `chk_incidentes_fechamento` estava funcionando.

Em seguida, foi realizada uma atualização informando a data de fechamento. Dessa vez, a operação foi executada com sucesso.

Esses testes confirmaram o funcionamento das regras de integridade definidas no banco de dados.

---

## 6. Preparação para Integração com a API do Zabbix

Após concluir a modelagem e os testes do banco de dados, foi iniciada a preparação para integração com a API do Zabbix 7.0.

O objetivo dessa integração é permitir que informações reais da infraestrutura sejam coletadas automaticamente e armazenadas no PostgreSQL.

### Atividades realizadas

- Verificação do endpoint da API do Zabbix.
- Testes de comunicação utilizando `curl`.
- Identificação de problemas de comunicação e processamento.
- Verificação do funcionamento do Apache e do PHP-FPM.
- Identificação de uma indisponibilidade do MySQL.
- Inicialização do serviço MySQL, restabelecendo o acesso ao frontend do Zabbix.
- Criação de um token de API para autenticação.

### Status da integração

A integração foi iniciada, mas a comunicação autenticada com a API não foi concluída durante esta etapa.

A coleta automática de dados reais e sua inserção no PostgreSQL permanecem como atividades futuras.

---

## 7. Tecnologias e Ferramentas Utilizadas

- PostgreSQL 16
- Docker
- Docker Compose
- DBeaver
- Visual Studio Code
- SQL
- Zabbix 7.0
- API JSON-RPC
- cURL

---

## 8. Resultados Obtidos

Ao final da atividade, foi possível:

- Criar um banco de dados relacional para representar uma infraestrutura de TI.
- Desenvolver três tabelas relacionadas por chaves estrangeiras.
- Aplicar restrições de integridade e validação.
- Inserir e manipular registros utilizando SQL.
- Executar consultas relacionando diferentes tabelas.
- Testar regras de negócio diretamente no PostgreSQL.
- Preparar o ambiente para uma futura integração com a API do Zabbix.

A atividade consolidou conhecimentos de modelagem relacional, SQL, integridade de dados e integração entre sistemas.

---

## 9. Próximas Etapas

Como continuidade do projeto, estão previstas:

- Finalizar a comunicação com a API do Zabbix.
- Desenvolver um script Python para coleta automatizada.
- Consultar hosts e informações de monitoramento.
- Tratar os dados coletados.
- Inserir e atualizar informações automaticamente no PostgreSQL.
- Desenvolver consultas para análise dos dados da infraestrutura.
