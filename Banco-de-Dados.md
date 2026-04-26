## 🔌 Conectar no banco

Você pode usar ferramentas como:

- DBeaver
- pgAdmin

### Configuração da conexão:

Caso queira acessar o banco via ferramenta externa (como DBeaver):

* Host: `localhost`
* Porta: `5432`
* Database: valor de `POSTGRES_DB`
* User: valor de `POSTGRES_USER`
* Password: valor de `POSTGRES_PASSWORD`

---

## 🔍 Verificar tabelas

As tabelas são criadas automaticamente no momento da configuração:

* milho
* rotina

Script localizado em:

```
db/init.sql
```

Após conectar:

1. Acesse o schema `public`
2. Verifique se existem as tabelas:
   - milho
   - rotina

---

## 🧪 Inserir dados de teste

Execute o seguinte SQL:

```sql
INSERT INTO milho (nome, tipo, data_plantio, status)
VALUES ('Milho Teste', 'Híbrido', '2026-03-21', 'PLANTADO');

SELECT * FROM milho;