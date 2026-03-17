# Instituto Marly Machado - Plataforma Educacional Completa

Plataforma educacional independente e self-hosted para o Instituto Marly Machado, incluindo gerador de e-books, sistema de cursos, certificações e método M.A.R.L.Y.

## 📋 Características

- **Gerador de E-books com IA** - Crie e-books profissionais automaticamente
- **Sistema de Cursos** - Gerenciar cursos, inscrições e progresso de alunos
- **Certificações Digitais** - Gerar certificados com código de verificação
- **Método M.A.R.L.Y.** - Framework completo de gestão de riscos ocupacionais
- **Painel Administrativo** - Gerenciar conteúdo, alunos e certificados
- **Autenticação JWT Local** - Sem dependências externas de OAuth
- **Armazenamento Self-Hosted** - MinIO ou filesystem local
- **Suporte Multilíngue** - Português, Inglês, Espanhol e mais

## 🛠️ Tecnologias

- **Frontend**: React 19 + Tailwind CSS 4 + TypeScript
- **Backend**: Node.js + Express + tRPC
- **Banco de Dados**: PostgreSQL
- **Armazenamento**: MinIO (S3-compatible) ou Filesystem
- **Containerização**: Docker + Docker Compose
- **Autenticação**: JWT (JSON Web Tokens)

## 📦 Requisitos

### Desenvolvimento Local
- Node.js 22+
- pnpm (gerenciador de pacotes)
- PostgreSQL 16+
- MinIO (opcional, pode usar filesystem)

### Produção (Docker)
- Docker 20.10+
- Docker Compose 2.0+
- 2GB RAM mínimo
- 10GB espaço em disco

## 🚀 Instalação Rápida (Docker)

### 1. Clonar o repositório
```bash
git clone <seu-repositorio>
cd marly-machado-ebook-creator
```

### 2. Configurar variáveis de ambiente
```bash
cp .env.example .env
# Editar .env com suas configurações
nano .env
```

### 3. Iniciar com Docker Compose
```bash
docker-compose up -d
```

A aplicação estará disponível em `http://localhost:3000`

### 4. Criar usuário admin (primeira vez)
```bash
docker-compose exec app pnpm run seed:admin
```

## 🏗️ Instalação Local (Desenvolvimento)

### 1. Pré-requisitos
```bash
# Instalar Node.js 22+
node --version

# Instalar pnpm
npm install -g pnpm

# Instalar PostgreSQL
# macOS: brew install postgresql
# Ubuntu: sudo apt-get install postgresql
# Windows: https://www.postgresql.org/download/windows/
```

### 2. Clonar e configurar
```bash
git clone <seu-repositorio>
cd marly-machado-ebook-creator

# Copiar arquivo de ambiente
cp .env.example .env

# Editar .env com suas configurações locais
nano .env
```

### 3. Instalar dependências
```bash
pnpm install
```

### 4. Configurar banco de dados
```bash
# Criar banco de dados PostgreSQL
createdb marly_machado

# Executar migrações
pnpm run db:push
```

### 5. Iniciar servidor de desenvolvimento
```bash
pnpm run dev
```

Acesse `http://localhost:3000`

## 🔐 Autenticação JWT Local

Este projeto usa autenticação JWT local (sem OAuth externo).

### Criar usuário
```bash
# Via CLI
pnpm run create:user --email usuario@example.com --password senha123

# Ou via interface web (painel de admin)
```

### Variáveis de Ambiente Necessárias
```env
JWT_SECRET=sua-chave-secreta-muito-segura
```

**Gerar chave secreta segura:**
```bash
openssl rand -base64 32
```

## 💾 Banco de Dados

### Estrutura PostgreSQL

O banco de dados inclui as seguintes tabelas:

- **users** - Usuários e autenticação
- **ebooks** - Projetos de e-books
- **chapters** - Capítulos dos e-books
- **instituto_courses** - Cursos do Instituto
- **instituto_enrollments** - Inscrições em cursos
- **instituto_certificates** - Certificados digitais
- **instituto_certificate_requests** - Solicitações de certificados
- **instituto_trainings** - Treinamentos presenciais
- **instituto_training_participants** - Participantes de treinamentos
- **instituto_library_materials** - Materiais da biblioteca

### Executar Migrações
```bash
# Gerar migrações
pnpm run db:generate

# Executar migrações
pnpm run db:push

# Resetar banco (desenvolvimento)
pnpm run db:reset
```

## 📁 Armazenamento de Arquivos

### Opção 1: MinIO (Recomendado para Produção)

MinIO é um servidor S3-compatible self-hosted.

**Configuração:**
```env
STORAGE_PROVIDER=minio
MINIO_ENDPOINT=seu-servidor-minio.com
MINIO_PORT=9000
MINIO_ACCESS_KEY=sua-chave-acesso
MINIO_SECRET_KEY=sua-chave-secreta
MINIO_BUCKET=marly-files
MINIO_USE_SSL=true
```

**Iniciar MinIO com Docker:**
```bash
docker run -d \
  -p 9000:9000 \
  -p 9001:9001 \
  -e MINIO_ROOT_USER=minioadmin \
  -e MINIO_ROOT_PASSWORD=minioadmin \
  -v minio_data:/data \
  minio/minio server /data --console-address ":9001"
```

Acesse console em `http://localhost:9001`

### Opção 2: Filesystem Local

Para desenvolvimento ou pequenas instalações:

```env
STORAGE_PROVIDER=filesystem
STORAGE_LOCAL_PATH=./uploads
```

## 🔌 Integrações Externas

### OpenAI API (Geração de Conteúdo)

```env
OPENAI_API_KEY=sk-...
```

**Obter chave:**
1. Ir para https://platform.openai.com/api-keys
2. Criar nova chave API
3. Adicionar ao .env

### Stripe (Pagamentos)

```env
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

**Configurar webhooks:**
```
https://seu-dominio.com/api/stripe/webhook
```

### SMTP (Envio de Emails)

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=seu-email@gmail.com
SMTP_PASSWORD=sua-senha-app
SMTP_FROM=noreply@marly-machado.com
```

**Gmail:**
1. Habilitar "Senhas de app" em Segurança da Conta
2. Usar senha de app no SMTP_PASSWORD

## 🌐 Deploy em VPS

### Opção 1: Docker (Recomendado)

```bash
# SSH no servidor
ssh usuario@seu-vps.com

# Clonar repositório
git clone <seu-repositorio>
cd marly-machado-ebook-creator

# Copiar e configurar .env
cp .env.example .env
nano .env

# Iniciar com Docker Compose
docker-compose up -d

# Ver logs
docker-compose logs -f app
```

### Opção 2: Nginx Reverse Proxy

```nginx
server {
    listen 80;
    server_name seu-dominio.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Opção 3: SSL com Let's Encrypt

```bash
# Instalar Certbot
sudo apt-get install certbot python3-certbot-nginx

# Gerar certificado
sudo certbot certonly --nginx -d seu-dominio.com

# Configurar renovação automática
sudo systemctl enable certbot.timer
```

## 📊 Painel Administrativo

Acesse em `http://localhost:3000/admin/instituto`

**Funcionalidades:**
- Gerenciar cursos
- Aprovar/emitir certificados
- Visualizar relatórios
- Gerenciar alunos
- Biblioteca de materiais

**Credenciais padrão:**
- Email: admin@example.com
- Senha: admin123

⚠️ **Alterar senha padrão em produção!**

## 🧪 Testes

```bash
# Executar testes unitários
pnpm run test

# Executar testes com cobertura
pnpm run test:coverage

# Testes em modo watch
pnpm run test:watch
```

## 🔧 Troubleshooting

### Erro: "DATABASE_URL is required"
```bash
# Verificar se .env existe
ls -la .env

# Verificar se DATABASE_URL está configurado
grep DATABASE_URL .env
```

### Erro: "Connection refused" ao PostgreSQL
```bash
# Verificar se PostgreSQL está rodando
docker-compose ps

# Reiniciar PostgreSQL
docker-compose restart postgres

# Ver logs
docker-compose logs postgres
```

### Erro: "MinIO bucket not found"
```bash
# Criar bucket via CLI
docker-compose exec minio mc mb minio/marly-files
```

### Porta 3000 já em uso
```bash
# Usar porta diferente
PORT=3001 pnpm run dev

# Ou matar processo na porta 3000
lsof -ti:3000 | xargs kill -9
```

## 📚 Documentação Adicional

- **Método M.A.R.L.Y.**: `/docs/metodo-marly.md`
- **API tRPC**: `/docs/api.md`
- **Estrutura do Projeto**: `/docs/estrutura.md`
- **Guia de Contribuição**: `/CONTRIBUTING.md`

## 🤝 Suporte

Para problemas ou dúvidas:

1. Verificar logs: `docker-compose logs app`
2. Consultar documentação em `/docs`
3. Abrir issue no repositório

## 📄 Licença

Este projeto é propriedade do Instituto Marly Machado.

## 🔐 Segurança

### Checklist de Produção

- [ ] Alterar JWT_SECRET
- [ ] Alterar credenciais padrão de admin
- [ ] Habilitar HTTPS/SSL
- [ ] Configurar CORS adequadamente
- [ ] Ativar rate limiting
- [ ] Fazer backup regular do banco
- [ ] Monitorar logs de segurança
- [ ] Usar senhas fortes em todas as integrações
- [ ] Manter dependências atualizadas

### Atualizações de Segurança

```bash
# Verificar vulnerabilidades
pnpm audit

# Atualizar dependências
pnpm update
```

## 📞 Contato

Instituto Marly Machado
- Email: contato@marly-machado.com
- Website: https://marly-machado.com

---

**Versão:** 1.0.0  
**Última atualização:** 2026-03-15
