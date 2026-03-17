# Configuração - Instituto Marly Machado (Independente)

## Variáveis de Ambiente Obrigatórias

### Banco de Dados
```
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/marly_machado
```

### Autenticação JWT (Local - Sem OAuth)
```
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRATION=24h
JWT_REFRESH_SECRET=your-super-secret-refresh-key-change-in-production
JWT_REFRESH_EXPIRATION=7d
BCRYPT_ROUNDS=10
```

### Aplicação
```
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000
FRONTEND_URL=http://localhost:3000
```

### Armazenamento (MinIO)
```
STORAGE_PROVIDER=minio
MINIO_ENDPOINT=localhost
MINIO_PORT=9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=marly-files
MINIO_REGION=us-east-1
MINIO_USE_SSL=false
```

### SMTP (Email)
```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=seu-email@gmail.com
SMTP_PASSWORD=sua-senha-app
SMTP_FROM=noreply@marly-machado.com
```

### Integrações Opcionais
```
OPENAI_API_KEY=sk-...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

## Gerar Chaves Seguras

### JWT_SECRET e JWT_REFRESH_SECRET
```bash
openssl rand -base64 32
```

## Autenticação Local

Este projeto usa **JWT local** sem dependências da plataforma Manus.

### Endpoints de Autenticação
- `POST /api/auth/register` - Registrar novo usuário
- `POST /api/auth/login` - Fazer login
- `POST /api/auth/refresh` - Renovar token
- `POST /api/auth/logout` - Fazer logout
- `GET /api/auth/me` - Obter usuário atual

### Fluxo de Autenticação
1. Usuário registra com email e senha
2. Senha é hasheada com bcrypt
3. JWT access token é gerado (24h)
4. JWT refresh token é gerado (7 dias)
5. Tokens são salvos em cookies HTTP-only
6. Requisições incluem token no header `Authorization: Bearer <token>`

## Variáveis Removidas (Manus)

As seguintes variáveis foram **completamente removidas**:
- ❌ VITE_APP_ID
- ❌ OAUTH_SERVER_URL
- ❌ OWNER_OPEN_ID
- ❌ BUILT_IN_FORGE_API_URL
- ❌ BUILT_IN_FORGE_API_KEY
- ❌ VITE_FRONTEND_FORGE_API_KEY
- ❌ VITE_OAUTH_PORTAL_URL

O código não contém mais nenhuma referência a serviços da plataforma Manus.
