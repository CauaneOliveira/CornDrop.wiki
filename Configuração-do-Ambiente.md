# ⚙️ Configuração do Ambiente

## Pré-requisitos

- Docker
- Java 17
- Maven

---

## 1. Clonar o repositório

```bash
git clone <REPOSITORIO>
cd CornDrop
```

---

## 2. Criar arquivo de variáveis de ambiente

Na raiz do projeto, crie um arquivo `.env` baseado no `.env.example`:

```env
POSTGRES_DB=corndrop
POSTGRES_USER=user
POSTGRES_PASSWORD=pass

DB_URL=jdbc:postgresql://postgres:5432/corndrop
DB_USER=user
DB_PASSWORD=pass
```
---

## 🧠 Como funciona

* O Docker utiliza essas variáveis para subir o banco de dados
* O backend utiliza essas mesmas variáveis para se conectar ao banco

---

## ⚠️ Importante

* O arquivo `.env` não deve ser versionado no Git
* Utilize o `.env.example` como base

---

## 3. Buildar o backend

Entre na pasta do backend:

```bash
cd backend
mvn clean package
```

Isso irá gerar o arquivo `.jar` dentro da pasta `target/`.

---

## 4. Subir os containers

Volte para a raiz do projeto e execute:

```bash
docker-compose up --build
```

Esse comando irá:

* Subir o PostgreSQL
* Criar o banco automaticamente
* Executar o script `init.sql`
* Buildar e subir o backend

---