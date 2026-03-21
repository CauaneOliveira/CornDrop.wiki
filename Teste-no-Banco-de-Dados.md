## 🔌 Conectar no banco

Você pode usar ferramentas como:

- DBeaver
- pgAdmin

### Configuração da conexão:

- Host: localhost
- Porta: 5432
- Database: corndrop
- User: user
- Password: pass

---

## 🔍 Verificar tabelas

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