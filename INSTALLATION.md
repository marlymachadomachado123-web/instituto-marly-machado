# Instituto Marly Machado - Guia de Instalação e Execução

## Visão Geral

Este é um pacote de exportação **completamente independente** da plataforma Manus.

**Funcionalidades:**
- ✅ Gerador de E-books com IA
- ✅ Instituto Marly Machado
- ✅ Método M.A.R.L.Y.
- ✅ Cursos Online
- ✅ Certificados Digitais
- ✅ Admin Panel
- ✅ Autenticação JWT Local
- ✅ Armazenamento MinIO ou Filesystem

**Dependências Removidas:**
- ❌ Nenhuma dependência Manus
- ❌ Nenhuma referência OAuth Manus
- ❌ Nenhuma API Forge Manus

---

## Requisitos

- Docker e Docker Compose (recomendado)
- Ou: Node.js 22+, PostgreSQL 16+, MinIO

---

## Instalação Rápida com Docker

### 1. Clonar/Descompactar o Projeto

```bash
unzip marly-machado-export-independent-final.zip
cd project-export-final
```

### 2. Configurar Variáveis de Ambiente

```bash
cp .env.example .env
```

Editar `.env` com seus valores:

```env
# Banco de dados
DATABASE_URL=postgresql://postgres:postgres@postgres:5432/marly_machado

# JWT
JWT_SECRET=seu-secret-super-seguro-aqui
JWT_REFRESH_SECRET=seu-refresh-secret-aqui

# MinIO
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=minioadmin

# Admin inicial
ADMIN_EMAIL=admin@marly-machado.com
ADMIN_PASSWORD=Admin@123456
```

### 3. Iniciar com Docker Compose

```bash
docker-compose up --build
```

Aguarde até ver:
```
✅ app | Server running on http://localhost:3000
```

### 4. Criar Primeiro Admin

Em outro terminal:

```bash
docker-compose exec app node scripts/seed-admin.mjs
```

Ou com variáveis de ambiente:

```bash
docker-compose exec app \
  -e ADMIN_EMAIL=seu-email@example.com \
  -e ADMIN_PASSWORD=SuaSenha123 \
  node scripts/seed-admin.mjs
```

### 5. Acessar a Aplicação

- **Aplicação:** http://localhost:3000
- **MinIO Console:** http://localhost:9001
  - User: `minioadmin`
  - Password: `minioadmin`

---

## Instalação Local (Sem Docker)

### 1. Pré-requisitos

```bash
# Node.js 22+
node --version

# PostgreSQL 16+
psql --version

# MinIO (opcional - ou use filesystem)
```

### 2. Instalar Dependências

```bash
npm install
# ou
pnpm install
```

### 3. Configurar Banco de Dados

```bash
# Criar banco PostgreSQL
createdb marly_machado

# Executar migrações
npm run db:push
```

### 4. Configurar Variáveis de Ambiente

```bash
cp .env.example .env
nano .env
```

### 5. Criar Admin Inicial

```bash
ADMIN_EMAIL=admin@example.com \
ADMIN_PASSWORD=Admin@123456 \
node scripts/seed-admin.mjs
```

### 6. Iniciar Aplicação

```bash
# Desenvolvimento
npm run dev

# Produção
npm run build
npm run start
```

---

## Credenciais Iniciais

Após criar o admin com o script:

- **Email:** `admin@marly-machado.com` (ou seu email)
- **Senha:** `Admin@123456` (ou sua senha)
- **Acesso:** http://localhost:3000/login

---

## Variáveis de Ambiente Completas

Ver arquivo `.env.example` para lista completa.

**Obrigatórias:**
- `DATABASE_URL` - Conexão PostgreSQL
- `JWT_SECRET` - Chave JWT (gere com: `openssl rand -base64 32`)
- `JWT_REFRESH_SECRET` - Chave de refresh

**Opcionais:**
- `OPENAI_API_KEY` - Para geração de conteúdo
- `STRIPE_SECRET_KEY` - Para pagamentos
- `SMTP_*` - Para envio de emails

---

## Estrutura de Pastas

```
project-export-final/
├── client/              # Frontend React
├── server/              # Backend Node.js/Express
├── drizzle/             # Schema PostgreSQL
├── scripts/             # Scripts de seed/bootstrap
├── Dockerfile           # Container da aplicação
├── docker-compose.yml   # Orquestração de containers
├── .env.example         # Variáveis de ambiente
└── README.md            # Este arquivo
```

---

## Funcionalidades Implementadas

### ✅ Autenticação JWT Local
- Registro de usuários
- Login com email/senha
- Refresh tokens
- Cookies HTTP-only
- Proteção de rotas

### ✅ Instituto Marly Machado
- Página institucional
- Método M.A.R.L.Y. com 5 pilares
- Biografia da fundadora
- Missão, Visão, Valores

### ✅ Gerador de E-books
- Criação com IA (OpenAI)
- Múltiplos idiomas
- Exportação PDF
- Exportação EPUB
- Exportação Amazon KDP

### ✅ Cursos Online
- Criação de cursos
- Inscrição de alunos
- Rastreamento de progresso
- Certificados digitais

### ✅ Admin Panel
- Gerenciar cursos
- Emitir certificados
- Visualizar relatórios
- Gerenciar usuários

---

## Troubleshooting

### Erro: "Database connection failed"
```bash
# Verificar se PostgreSQL está rodando
docker-compose logs postgres

# Verificar DATABASE_URL em .env
```

### Erro: "JWT_SECRET not configured"
```bash
# Gerar novo secret
openssl rand -base64 32

# Adicionar a .env
JWT_SECRET=seu-novo-secret
```

### Erro: "MinIO connection failed"
```bash
# Verificar se MinIO está rodando
docker-compose logs minio

# Ou usar filesystem em vez de MinIO
STORAGE_PROVIDER=filesystem
```

### Admin não consegue fazer login
```bash
# Recriar admin
docker-compose exec app node scripts/seed-admin.mjs
```

---

## Deploy em Produção (VPS)

### 1. Clonar em VPS

```bash
git clone seu-repo seu-projeto
cd seu-projeto
```

### 2. Configurar .env para Produção

```bash
cp .env.example .env
nano .env

# Alterar:
NODE_ENV=production
JWT_SECRET=seu-secret-super-seguro
JWT_REFRESH_SECRET=seu-refresh-secret
SECURE_COOKIES=true
```

### 3. Iniciar com Docker Compose

```bash
docker-compose up -d
```

### 4. Configurar Reverse Proxy (Nginx)

```nginx
server {
    listen 80;
    server_name seu-dominio.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 5. SSL com Let's Encrypt

```bash
certbot certonly --standalone -d seu-dominio.com
```

---

## Suporte

Para problemas ou dúvidas:
1. Verificar logs: `docker-compose logs app`
2. Verificar .env: `cat .env`
3. Verificar banco: `docker-compose exec postgres psql -U postgres -d marly_machado`

---

## Licença

MIT
