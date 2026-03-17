# Criador de E-books Marly Machado - TODO

## Funcionalidades Principais

- [x] Sistema de autenticação de usuários com Manus OAuth
- [x] Interface de criação de e-books com campo de prompt/comando
- [x] Integração com LLM para geração automática de conteúdo
- [x] Geração automática de estrutura profissional (capa, sumário, capítulos)
- [x] Sistema de exportação em PDF
- [x] Sistema de exportação em EPUB
- [x] Biblioteca pessoal para visualizar e gerenciar e-books
- [x] Pré-visualização do e-book antes da exportação
- [x] Sistema de salvamento automático de rascunhos
- [x] Geração automática de capas visuais com IA
- [x] Armazenamento em nuvem S3 para e-books e capas
- [x] Capacidade de modificar/editar e-books gerados

## Banco de Dados

- [x] Schema para tabela de e-books
- [x] Schema para tabela de capítulos
- [x] Migração do banco de dados
- [x] Campo de tema na tabela de e-books
- [x] Campos de imagem na tabela de capítulos

## Backend

- [x] Router tRPC para CRUD de e-books
- [x] Endpoint para geração de conteúdo com LLM
- [x] Endpoint para geração de capas com IA
- [x] Integração com S3 para upload de arquivos
- [x] Endpoint para exportação PDF
- [x] Endpoint para exportação EPUB
- [x] Endpoint para gerar imagem por capítulo
- [x] Endpoint para gerar todas as imagens
- [x] Endpoint para atualizar tema
- [x] Endpoint para listar temas disponíveis

## Frontend

- [x] Layout principal elegante e moderno
- [x] Página inicial/landing page
- [x] Dashboard do usuário
- [x] Página de criação de e-book
- [x] Página de biblioteca pessoal
- [x] Página de visualização/edição de e-book
- [x] Componente de preview do e-book
- [x] Sistema de notificações e feedback
- [x] Seletor de temas no frontend
- [x] Exibição de imagens dos capítulos
- [x] Botão para gerar imagem individual
- [x] Botão para gerar todas as imagens

## Testes

- [x] Testes unitários para routers
- [x] Testes de integração

## Bugs Reportados

- [x] Bug: Clicar em "Criar" redireciona para página inicial ao invés de criar o e-book (CORRIGIDO)

## Sistema de Temas Profissionais

- [x] Criar arquivo de configuração de temas (themes.ts)
- [x] Tema "Infantil" - Fontes arredondadas, cores vibrantes
- [x] Tema "Negócios" - Cores sóbrias, fontes serifadas elegantes
- [x] Tema "Receitas" - Foco em fotos grandes, colunas para ingredientes
- [x] Tema "Editorial Premium" - Marinho, Dourado, Playfair Display
- [x] Tema "Minimalista Moderno" - Cinza, Verde Menta, Montserrat
- [x] Seletor de temas no frontend
- [x] Salvar tema escolhido no banco de dados

## Geração de Imagens por Capítulo

- [x] Endpoint para gerar imagem ilustrativa por capítulo
- [x] IA contextual baseada no conteúdo do capítulo
- [x] Botão para gerar imagem individual
- [x] Botão para gerar todas as imagens
- [x] Exibir imagens na visualização do capítulo
- [x] Integrar imagens na exportação PDF
- [x] Integrar imagens na exportação EPUB

## Exportação Print-Ready

- [x] Sangria (Bleed) de 3mm automática
- [x] Marcas de corte nos cantos
- [x] Numeração automática de páginas
- [x] Conversão de cores para CMYK
- [x] Resolução 300 DPI para imagens
- [x] Formato PDF/X-1a para gráfica
- [x] Quebra de página inteligente (evitar linhas órfãs)

## Personalização da Marca

- [x] Adicionar foto da Marly Machado na página inicial
- [x] Criar seção "Sobre a Autora" elegante
- [x] Upload da foto para o projeto

## Sistema de Monetização (Assinaturas)

- [x] Integrar Stripe para pagamentos
- [x] Criar planos de assinatura (Básico, Profissional, Ilimitado)
- [x] Página de preços com os planos
- [x] Checkout integrado com Stripe
- [x] Controle de acesso baseado no plano
- [x] Limitar quantidade de e-books por plano
- [x] Área de gerenciamento de assinatura do usuário
- [x] Webhooks do Stripe para atualização automática

## Acesso do Owner

- [x] Configurar acesso ilimitado automático para o owner do app
- [x] Owner não precisa pagar assinatura

## Tradução de E-books

- [x] Endpoint para traduzir e-book completo
- [x] Tradução de todos os capítulos para o novo idioma
- [x] Criar cópia do e-book no idioma traduzido
- [x] Botão "Traduzir E-book" na página de visualização
- [x] Modal para selecionar idioma de destino
- [x] Indicador de progresso durante tradução

## Novos Idiomas de Tradução

- [x] Adicionar Francês (fr)
- [x] Adicionar Alemão (de)
- [x] Adicionar Italiano (it)
- [x] Atualizar backend com novos idiomas
- [x] Atualizar modal de tradução no frontend

## Importação de PDF

- [x] Botão "Importar PDF" no menu lateral
- [x] Upload de arquivo PDF
- [x] Extração de texto do PDF
- [x] Divisão automática em capítulos com IA
- [x] Aplicar temas profissionais no PDF importado
- [x] Gerar nova capa com IA (disponível após importação)
- [x] Adicionar imagens ilustrativas (disponível após importação)
- [x] Exportar e-book reformatado

## Amazon KDP Integration

- [x] Geração de capa no tamanho Amazon KDP (1600x2560 pixels)
- [x] Exportação EPUB otimizada para Kindle
- [x] Checklist de requisitos Amazon KDP
- [x] Botão "Exportar para Amazon KDP"
- [x] Validação de metadados (título, autor, descrição)
- [x] Guia de publicação na Amazon
- [x] Página dedicada para preparação Amazon KDP
- [x] Validação de conteúdo mínimo (2.500 palavras)
- [x] Formulário de metadados (autor, descrição, palavras-chave)
- [x] Dicas para publicação na Amazon
- [x] Link direto para Amazon KDP

## Bugs Críticos

- [x] Corrigir erro no botão de exportação EPUB
- [x] Corrigir erro no botão de exportação Amazon KDP

## URGENTE - Correção Final

- [x] Substituir epub-gen-memory por biblioteca funcional
- [x] Testar exportação EPUB completamente
- [x] Testar exportação Amazon KDP completamente
- [ ] Validar metadados da capa
- [ ] Remover todos os erros do console
- [x] Gerar ZIP funcional e testado para uso local

## Bug Crítico - Geração de Estrutura

- [x] Corrigir erro "Erro ao gerar estrutura" na criação de e-books
- [x] Validar entrada de dados antes de chamar IA
- [x] Melhorar mensagens de erro para usuário

## Bug Crítico - Tradução para Francês

- [ ] Corrigir erro de tradução para francês que impede geração de e-books
- [ ] Validar resposta da IA para tradução
- [ ] Melhorar tratamento de erro na função de tradução


## Instituto Marly Machado - Nova Camada Educacional

### REGRA ABSOLUTA: Preservar 100% o gerador de e-books

- [ ] Manter geração de e-books intacta
- [ ] Manter estrutura atual da plataforma
- [ ] Manter painel atual
- [ ] Manter biblioteca atual
- [ ] Manter exportação PDF
- [ ] Manter exportação Amazon KDP
- [ ] Manter suporte multilíngue (pt, en, fr, es, he, ar, el, ja, zh, etc)

### Módulo Instituto Marly Machado

- [x] Criar página institucional do Instituto
- [x] Criar apresentação institucional
- [x] Criar página "Sobre"
- [ ] Atualizar biografia da fundadora com conteúdo oficial (NR-1, NR-31, capelania)
- [x] Criar página do Método M.A.R.L.Y.
- [x] Criar página de Cursos
- [x] Criar página de Treinamentos
- [x] Criar página de Certificações
- [ ] Criar página de Contato

### Identidade Visual M.A.R.L.Y.

- [x] Criar símbolo visual com engrenagens verdes e douradas
- [x] Integrar símbolo em todas as páginas do Instituto
- [x] Criar paleta de cores (verde escuro + dourado)
- [x] Implementar ciclo visual M.A.R.L.Y. (Mapping, Analysis, Record, Legislation, Yield)
- [x] Implementar infográfico M.A.R.L.Y. como hero visual

### Módulo Cursos Online

- [x] Criar sistema de criação de cursos (Admin Panel)
- [ ] Implementar módulos dentro de cursos
- [ ] Implementar aulas
- [ ] Criar trilhas de formação
- [ ] Implementar rastreamento de progresso do aluno
- [x] Criar área do aluno (página criada)
- [ ] Implementar materiais complementares
- [ ] Implementar apostilas
- [ ] Implementar certificados por curso
- [ ] Criar histórico de conclusão

### Módulo Treinamentos Nacionais e Internacionais

- [ ] Criar página de Treinamentos
- [ ] Implementar cursos em português
- [ ] Implementar cursos internacionais
- [ ] Criar estrutura para conteúdos multilíngues
- [ ] Organizar por idioma
- [ ] Organizar por país/público
- [ ] Implementar treinamentos técnicos
- [ ] Implementar treinamentos autorais
- [ ] Implementar treinamentos corporativos
- [ ] Implementar treinamentos do Método M.A.R.L.Y.

### Módulo de Certificação

- [ ] Criar sistema de emissão de certificados
- [ ] Implementar certificados por curso
- [ ] Implementar certificados por trilha
- [ ] Integrar identidade do Instituto nos certificados
- [ ] Criar símbolo M.A.R.L.Y. nos certificados
- [ ] Implementar histórico de certificados
- [ ] Implementar validação de certificado

### Módulo Área do Aluno

- [ ] Criar login do aluno
- [ ] Criar painel do aluno
- [ ] Mostrar cursos em andamento
- [ ] Mostrar cursos concluídos
- [ ] Criar biblioteca de materiais do aluno
- [ ] Mostrar certificados do aluno
- [ ] Mostrar progresso do aluno

### Módulo Biblioteca do Instituto

- [ ] Integrar e-books gerados como biblioteca institucional
- [ ] Organizar e-books por categoria
- [ ] Criar seção de apostilas
- [ ] Criar seção de manuais
- [ ] Criar seção de materiais de apoio
- [ ] Criar seção de conteúdos do Método M.A.R.L.Y.

### Módulo Método M.A.R.L.Y.

- [ ] Criar página oficial do Método
- [ ] Apresentar as 5 etapas (M, A, R, L, Y)
- [ ] Mostrar uso do método em cursos
- [ ] Integrar método às formações do instituto
- [ ] Criar visual com ciclo M.A.R.L.Y.

### Módulo Administrativo do Instituto

- [x] Criar painel administrativo (/admin/instituto)
- [x] Implementar gestão de cursos (criar, editar, deletar)
- [ ] Implementar gestão de alunos
- [ ] Implementar gestão de materiais
- [x] Implementar gestão de certificados (visualizar, revogar)
- [ ] Implementar gestão de idiomas

### Integração com Menu Principal

- [ ] Adicionar "Instituto Marly Machado" ao menu principal
- [ ] Criar navegação entre Fábrica de E-books e Instituto
- [ ] Garantir que e-books continuam funcionando 100%
- [ ] Testar integração completa
