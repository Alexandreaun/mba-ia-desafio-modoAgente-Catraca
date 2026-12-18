# Implementation Plan: F01. Autenticação e Contas

**Prerequisites:**
- Node.js LTS e um gerenciador de pacotes (npm/pnpm)
- Docker e Docker Compose
- Variáveis de ambiente: `DATABASE_URL`, `AUTH_SECRET`, `PARTNER_API_KEY`

### Stage 1: Project and Database Bootstrap

**1. Scaffold do projeto Next.js** - Inicializar o projeto Next.js (TypeScript, App Router) e criar a estrutura de pastas por perfil (`(public)`, `(participant)`, `(organizer)`, `api/`) descrita na spec.

**2. Docker e PostgreSQL** - Configurar o `docker-compose.yml` com o serviço Postgres local e o `.env.example` com as variáveis de conexão.

**3. Configuração do Prisma** - Inicializar o Prisma apontando para o Postgres do Docker Compose e definir o modelo `User` conforme o modelo de dados da spec.

**4. Migration inicial** - Gerar e aplicar a primeira migration, criando a tabela `User` com suas constraints e índice de e-mail único.

### Stage 2: Authentication Core

**5. Utilitário de hash de senha** - Adicionar o helper de hash e verificação de senha com bcryptjs, conforme a spec.

**6. Schemas de validação** - Adicionar os schemas Zod de cadastro e login com as regras de campo definidas na spec.

**7. Configuração do Auth.js** - Configurar o Credentials Provider, a estratégia de sessão JWT e os callbacks que propagam a role do usuário, conforme a spec.

**8. Endpoint de cadastro** - Implementar o endpoint de autocadastro de participante, incluindo as validações de e-mail único e regras de senha da spec.

**9. Middleware de proteção de rotas** - Adicionar o middleware que restringe as áreas do participante e do organizador por role, conforme a spec.

### Stage 3: User-Facing Flows

**10. Páginas e formulários de cadastro/login** - Construir a página e o formulário de cadastro do participante, e a página/formulário de login compartilhado entre participante e organizador.

**11. Layouts autenticados e logout** - Adicionar os layouts das áreas do participante e do organizador, incluindo a ação de logout.

**12. Mensagens de erro** - Conectar as mensagens de erro específicas do PRD (e-mail duplicado, credenciais inválidas, senha curta) aos formulários e ao endpoint de cadastro.

### Stage 4: Seed and Verification

**13. Script de seed** - Implementar a seed idempotente que cria os dois organizadores e o participante com as credenciais documentadas.

**14. Documentação no README** - Documentar no README as credenciais criadas pela seed e a chave de parceiro, conforme a spec.

**15. Suíte de testes** - Implementar os testes unitários e de integração listados na estratégia de testes da spec, cobrindo os critérios de aceitação da feature.
