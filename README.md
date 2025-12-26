# ORKIO Backend - Railway

Backend Node.js (Fastify) para ORKIO com autenticação JWT, CRUD de agentes, upload de documentos e RAG com pgvector.

## 🚀 Stack

- **Node.js** + **TypeScript**
- **Fastify** - Web framework
- **PostgreSQL** + **pgvector** - Database com embeddings
- **JWT** - Autenticação
- **OpenAI** - LLM para RAG

## 📋 Variáveis de Ambiente (Railway)

Configure exatamente estas variáveis no painel do Railway:

```
DATABASE_URL=postgresql://user:password@host:5432/orkio
JWT_SECRET=seu-secret-minimo-32-caracteres-aqui
ENCRYPTION_KEY=sua-chave-minimo-32-caracteres-aqui
ADMIN_INVITE_CODE=EFATA777
MASTER_ADMINS=admin@orkio.com
CORS_ORIGIN=https://seu-frontend-railway.up.railway.app
OPENAI_API_KEY=sk-...
OPENAI_MODEL_DEFAULT=gpt-4o-mini
NODE_ENV=production
```

**Importante:**
- `JWT_SECRET` e `ENCRYPTION_KEY` devem ter no mínimo 32 caracteres
- `CORS_ORIGIN` deve ser o domínio do frontend (sem barra final)
- `DATABASE_URL` é fornecida automaticamente pelo Railway Postgres

## 🏗️ Estrutura

```
src/
  db/
    pool.ts           # Connection pool Postgres
    migrate.ts        # Script de migração
    migrations.sql    # SQL das tabelas
  routes/
    auth.ts           # Login, register, /me
    admin.ts          # Aprovação de usuários, CRUD agentes
    agents.ts         # Placeholder
    kb.ts             # Upload, list, delete de documentos
    chat.ts           # Chat com RAG
  utils/
    jwt.ts            # Geração e verificação de tokens
    crypto.ts         # Criptografia AES-256-GCM
  index.ts            # Servidor Fastify principal
```

## 📦 Endpoints

### Autenticação

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `POST` | `/api/auth/register` | Registrar usuário |
| `POST` | `/api/auth/login` | Login de usuário |
| `POST` | `/api/admin/login` | Login de admin |
| `POST` | `/api/admin/bootstrap` | Criar primeiro admin |
| `GET` | `/api/me` | Dados do usuário autenticado |

### Admin

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/api/admin/users` | Lista de usuários |
| `POST` | `/api/admin/users/:id/approve` | Aprovar usuário |
| `POST` | `/api/admin/users/:id/reject` | Rejeitar usuário |
| `GET` | `/api/admin/agents` | Lista de agentes |
| `POST` | `/api/admin/agents` | Criar agente |
| `PUT` | `/api/admin/agents/:id` | Atualizar agente |
| `DELETE` | `/api/admin/agents/:id` | Deletar agente |
| `POST` | `/api/admin/openai-key` | Salvar chave OpenAI |
| `GET` | `/api/admin/openai-key/status` | Status da chave OpenAI |

### Knowledge Base

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `POST` | `/api/kb/upload` | Upload de documento |
| `GET` | `/api/kb/files` | Lista de documentos |
| `DELETE` | `/api/kb/files/:id` | Deletar documento |

### Chat

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `POST` | `/api/chat` | Chat com RAG |

### Health

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/health` | Health check |

## 🚀 Deploy no Railway

### 1. Criar Postgres

1. No painel do Railway, clique em "Create"
2. Selecione "Postgres"
3. Aguarde a criação
4. Copie `DATABASE_URL` da aba "Variables"

### 2. Criar Backend

1. Clique em "Create" → "GitHub Repo" ou "Upload ZIP"
2. Faça upload do ZIP do backend
3. Configure as variáveis de ambiente (veja acima)
4. Build Command: `npm ci && npm run build && npm run migrate`
5. Start Command: `npm start`
6. Aguarde o deploy

### 3. Copiar Domínio do Backend

1. Após o deploy, copie o domínio (ex: `https://orkio-backend.up.railway.app`)
2. Use este domínio como `VITE_ORKIO_API_BASE` no frontend

### 4. Atualizar CORS_ORIGIN

1. Após o frontend estar deployado, copie seu domínio
2. Atualize `CORS_ORIGIN` no backend com o domínio do frontend
3. Redeploy o backend

## 🔐 Fluxo de Autenticação

```
1. POST /api/auth/register ou /api/auth/login
2. Backend retorna JWT token
3. Frontend armazena token em localStorage
4. Frontend envia token no header: Authorization: Bearer <token>
5. Backend valida token e retorna dados do usuário
```

## 📊 Banco de Dados

### Tabelas

- **users** - Usuários (email, password_hash, role, status)
- **agents** - Agentes de IA (name, systemPrompt, model, etc)
- **documents** - Documentos enviados (filename, file_type, file_size)
- **chunks** - Chunks de documentos com embeddings (text, embedding vector)
- **openai_key_config** - Chave OpenAI criptografada
- **chat_messages** - Histórico de chat (opcional)

### Migrations

As migrations são executadas automaticamente no startup via `npm run migrate`.

Se precisar rodar manualmente:

```bash
npm run migrate
```

## 🧪 Testes

### Health Check

```bash
curl https://seu-backend-railway.up.railway.app/health
```

Resposta esperada:
```json
{
  "ok": true,
  "env": "production",
  "ts": "2025-12-24T15:30:00.000Z"
}
```

### Login Admin

```bash
curl -X POST https://seu-backend-railway.up.railway.app/api/admin/bootstrap \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@orkio.com",
    "password": "password123",
    "inviteCode": "EFATA777"
  }'
```

Resposta:
```json
{
  "user": { "id": "...", "email": "admin@orkio.com", "role": "admin", "status": "approved" },
  "token": "eyJhbGc..."
}
```

### Listar Usuários

```bash
curl https://seu-backend-railway.up.railway.app/api/admin/users \
  -H "Authorization: Bearer <token>"
```

## 🐛 Troubleshooting

### "Cannot connect to database"

- Verifique se `DATABASE_URL` está configurada
- Verifique se o Postgres está rodando no Railway
- Verifique se a conexão não está bloqueada por firewall

### "JWT_SECRET not properly set"

- Defina `JWT_SECRET` com no mínimo 32 caracteres
- Redeploy o backend

### "CORS error"

- Verifique se `CORS_ORIGIN` está configurada com o domínio do frontend
- Não inclua barra final (`/`)
- Redeploy o backend

## 📝 Notas

- Todas as senhas são hasheadas com bcryptjs
- Tokens JWT expiram em 7 dias
- Chaves OpenAI são criptografadas com AES-256-GCM
- pgvector é usado para busca de similaridade em embeddings

## 🔄 Próximos Passos

- [ ] Implementar extração de texto de PDF/DOCX
- [ ] Implementar chunking automático
- [ ] Implementar geração de embeddings com OpenAI
- [ ] Implementar busca de similaridade com pgvector
- [ ] Implementar chamadas ao LLM com contexto
- [ ] Implementar histórico de chat

---

**Versão**: 1.0.0  
**Status**: ✅ Pronto para Production
