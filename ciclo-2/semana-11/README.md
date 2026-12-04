
# Semana 11 — PostgreSQL com Docker Compose

## 1. Objetivo

Configurar um ambiente PostgreSQL utilizando Docker Compose, permitindo o acesso ao banco de dados por meio do DBeaver e garantindo a persistência das informações mesmo após a remoção e recriação do container.

A atividade teve como foco praticar a utilização de containers, variáveis de ambiente, volumes persistentes e conexão com bancos de dados relacionais.

## 2. Tecnologias e ferramentas utilizadas

- Docker Desktop
- Docker Compose
- PostgreSQL 16
- DBeaver
- Visual Studio Code
- PowerShell
- Git

## 3. Estrutura do projeto

Foi criada uma pasta específica para organizar os arquivos necessários à execução do ambiente PostgreSQL.

```text
semana-11-postgresql/
├── .env
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

**Descrição dos arquivos:**

- `docker-compose.yml`: define os parâmetros de criação e execução do container PostgreSQL.
- `.env`: armazena as variáveis de ambiente utilizadas pelo Docker Compose, incluindo as credenciais de acesso.
- `.env.example`: disponibiliza um modelo das variáveis necessárias para configurar o ambiente.
- `.gitignore`: impede que arquivos com informações sensíveis sejam enviados ao Git.
- `README.md`: documenta os procedimentos realizados durante a atividade.

## 4. Configuração do Docker Compose

Foi criado o arquivo `docker-compose.yml` para definir o serviço PostgreSQL.

```yaml
services:
  postgres:
    image: postgres:16
    container_name: postgres-lab
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

**Principais configurações:**

- `image`: utiliza a imagem oficial do PostgreSQL na versão 16.
- `container_name`: define o nome do container como `postgres-lab`.
- `restart`: configura a reinicialização automática, exceto quando o container for parado manualmente.
- `environment`: recebe as configurações do banco por meio do arquivo `.env`.
- `ports`: disponibiliza a porta 5432 do PostgreSQL para conexões externas.
- `volumes`: associa um volume persistente ao diretório de armazenamento dos dados do PostgreSQL.

## 5. Variáveis de ambiente

Também foi criado o arquivo `.env.example`, contendo um modelo das variáveis necessárias, sem utilizar a senha real.

```env
POSTGRES_DB=lab_estagio
POSTGRES_USER=user
POSTGRES_PASSWORD=SuaSenhaAqui
```

O arquivo `.env` foi incluído no `.gitignore` para impedir que as credenciais sejam publicadas no repositório.

Conteúdo do `.gitignore`:

```gitignore
# Arquivos com credenciais
.env

# Arquivos temporários
*.log

# Backup de banco de dados
*.sql
```

## 6. Inicialização do PostgreSQL

Com os arquivos configurados, foi aberto o terminal do Visual Studio Code na pasta do projeto.

Para iniciar o ambiente, foi executado:

```powershell
docker compose up -d
```

O comando realizou as seguintes operações:

- Download da imagem PostgreSQL 16.
- Criação da rede Docker.
- Criação do volume `postgres_data`.
- Criação e inicialização do container `postgres-lab`.

Após a inicialização, foi utilizado:

```powershell
docker ps
```

Esse comando permitiu verificar os containers em execução e confirmar a publicação da porta 5432.

## 7. Configuração da conexão pelo DBeaver

Após iniciar o PostgreSQL, foi configurada uma nova conexão no DBeaver.

Parâmetros utilizados:

| Campo | Configuração |
|---|---|
| Sistema de banco | PostgreSQL |
| Host | localhost |
| Porta | 5432 |
| Banco de dados | lab_estagio |
| Usuário | user |
| Senha | SuaSenhaAqui |

Durante a primeira conexão, foi necessário realizar o download do driver JDBC do PostgreSQL disponibilizado pelo DBeaver.

Após a instalação do driver, o teste de conexão foi realizado com sucesso.

O DBeaver identificou o servidor PostgreSQL 16.16 e estabeleceu a conexão com o banco de dados.

## 8. Teste de criação e inserção de dados

Para validar o funcionamento do banco, foi criado um editor SQL no DBeaver.

Inicialmente, foi criada uma tabela chamada `teste_persistencia`.

```sql
CREATE TABLE teste_persistencia (
    id SERIAL PRIMARY KEY,
    mensagem VARCHAR(100)
);
```

Em seguida, foi inserido um registro de teste:

```sql
INSERT INTO teste_persistencia (mensagem)
VALUES ('Dados preservados pelo Docker Volume');
```

Para consultar os dados armazenados, foi executado:

```sql
SELECT * FROM teste_persistencia;
```

Resultado obtido:

| id | mensagem |
|---|---|
| 1 | Dados preservados pelo Docker Volume |

A consulta confirmou que a tabela foi criada e que o registro foi armazenado corretamente.

## 9. Teste de persistência dos dados

Um dos principais objetivos da atividade foi verificar se os dados permaneceriam armazenados mesmo após a remoção e recriação do container.

Para realizar esse teste, foram executados dois comandos:

```powershell
docker compose down
```

Esse comando removeu o container e a rede do projeto, preservando o volume de dados.

Em seguida, o ambiente foi iniciado novamente:

```powershell
docker compose up -d
```

Após a recriação do container, o DBeaver foi utilizado novamente para consultar a tabela:

```sql
SELECT * FROM teste_persistencia;
```

O registro anteriormente inserido continuou disponível no banco de dados.

Esse resultado comprovou o funcionamento do volume persistente `postgres_data`.

**Importante:** o comando `docker compose down -v` não deve ser utilizado durante esse teste, pois a opção `-v` remove os volumes associados ao projeto e, consequentemente, os dados armazenados neles.

## 10. Problemas identificados e soluções aplicadas

### 10.1. Falha na autenticação do usuário PostgreSQL

Durante a primeira tentativa de conexão pelo DBeaver, foi apresentado o erro:

```text
FATAL: password authentication failed for user "pedro"
```

Na investigação, foi identificado que o container estava utilizando uma configuração antiga:

```text
POSTGRES_USER=postgres_user
```

Isso ocorreu porque os valores definidos no `docker-compose.yml` não estavam sendo obtidos corretamente do arquivo `.env`, e o volume já havia sido inicializado com as credenciais anteriores.

**Solução aplicada:**

O bloco `environment` do `docker-compose.yml` foi ajustado para utilizar as variáveis do `.env`:

```yaml
environment:
  POSTGRES_DB: ${POSTGRES_DB}
  POSTGRES_USER: ${POSTGRES_USER}
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
```

Também foi necessário remover o volume antigo e inicializar novamente o banco, pois as variáveis `POSTGRES_USER` e `POSTGRES_PASSWORD` são utilizadas na inicialização do banco e não alteram automaticamente as credenciais de um volume já existente.

Comandos utilizados:

```powershell
docker compose down -v
docker compose up -d
```

Depois da correção, foi executado um teste diretamente no container:

```powershell
docker exec -it postgres-lab psql -U pedro -d lab_estagio -c "SELECT current_user, current_database();"
```

O resultado confirmou:

```text
current_user | current_database
-------------+-----------------
pedro        | lab_estagio
```

Após essa validação, a conexão pelo DBeaver foi estabelecida com sucesso.

### 10.2. Erro ao executar consultas SQL

Durante os testes iniciais, foi apresentada a mensagem:

```text
ERROR: relation "teste_persistencia" does not exist
```

Posteriormente, ao executar novamente o comando de criação, foi identificado que a tabela já existia.

A execução dos comandos foi então realizada separadamente, permitindo confirmar a criação da tabela, a inserção do registro e a consulta dos dados.

### 10.3. Git não reconhecido no terminal

Durante a verificação do `.gitignore`, foi identificado que o comando `git` não era reconhecido pelo PowerShell.

**Solução aplicada:**

Foi realizada a instalação do Git for Windows. Durante a instalação, foi selecionada a opção:

`Git from the command line and also from 3rd-party software`.

Após uma instalação inicial que apresentou erro relacionado ao arquivo `msys-2.0.dll`, o Git foi desinstalado e instalado novamente.

A instalação foi validada com:

```powershell
git --version
```

Resultado:

```text
git version 2.56.1.windows.2
```

## 11. Principais comandos utilizados

### Docker e Docker Compose

| Comando | Finalidade |
|---|---|
| `docker compose up -d` | Inicia os serviços em segundo plano. |
| `docker ps` | Lista os containers em execução. |
| `docker compose down` | Remove os containers e a rede do projeto, preservando os volumes. |
| `docker compose down -v` | Remove containers, rede e volumes associados ao projeto. |
| `docker compose up -d --force-recreate` | Recria os containers mesmo quando já existem. |
| `docker inspect postgres-lab` | Consulta informações detalhadas do container. |
| `docker exec -it postgres-lab psql -U pedro -d lab_estagio` | Acessa o PostgreSQL diretamente pelo terminal do container. |

### SQL e PostgreSQL

| Comando | Finalidade |
|---|---|
| `CREATE TABLE` | Cria uma tabela no banco de dados. |
| `INSERT INTO` | Insere registros na tabela. |
| `SELECT * FROM` | Consulta os registros armazenados. |
| `SERIAL PRIMARY KEY` | Define um identificador numérico com incremento automático e chave primária. |

### Git

| Comando | Finalidade |
|---|---|
| `git --version` | Verifica a versão instalada do Git. |
| `git init` | Inicializa um repositório Git local. |
| `git check-ignore -v .env` | Verifica se o arquivo `.env` está sendo ignorado. |
| `git status` | Exibe o estado dos arquivos do repositório. |
| `git add .` | Adiciona os arquivos permitidos à área de preparação. |
| `git commit -m "mensagem"` | Registra as alterações no histórico do Git. |

## 12. Versionamento e organização

Foi inicializado um repositório Git local na pasta do projeto.

Antes do primeiro commit, foi realizada a verificação do `.gitignore`, confirmando que o arquivo `.env` estava sendo ignorado.

Os seguintes arquivos foram adicionados ao controle de versão:

- `.env.example`
- `.gitignore`
- `docker-compose.yml`

O primeiro commit foi realizado com a mensagem:

```text
feat: adiciona PostgreSQL com Docker Compose
```

O arquivo `.env` permaneceu fora do versionamento para proteger as credenciais utilizadas no ambiente local.

## 13. Resultado final

Ao final da atividade, foi possível configurar e executar um ambiente PostgreSQL 16 utilizando Docker Compose, realizar a conexão externa pelo DBeaver e validar operações básicas de criação, inserção e consulta de dados.

Também foi implementado um volume persistente para armazenamento das informações do banco de dados.

O teste de remoção e recriação do container demonstrou que os dados permaneceram disponíveis, confirmando que o armazenamento estava corretamente associado ao volume Docker.

A atividade permitiu aplicar conceitos de containerização, gerenciamento de variáveis de ambiente, persistência de dados, administração de banco de dados e versionamento com Git.

---

**LAB ESTÁGIO**  
*Registro técnico e evolução dos projetos desenvolvidos durante o estágio.*
