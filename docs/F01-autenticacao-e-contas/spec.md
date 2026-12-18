# F01. Autenticação e Contas — Spec

**Complexity:** médio

## 1. Technical Overview

**O quê:** Implementar o sistema de contas do Catraca: autocadastro e login de participante, login de organizador (contas apenas via seed, sem autocadastro), logout, e o middleware de proteção de rotas por role. Esta feature também faz o bootstrap de todo o projeto (Next.js, Prisma/Postgres, Docker, estrutura de pastas por perfil), já que é a única Foundation feature do PRD.

**Por quê:** Todas as demais features (F02–F09) dependem de uma sessão autenticada com role identificável (`PARTICIPANT` ou `ORGANIZER`) para aplicar seus próprios controles de acesso (ex.: escopo de organizador em F02, vínculo de ingresso a participante em F05/F06). Centralizar a autenticação em uma única camada evita que cada feature reimplemente verificação de sessão.

**Scope:**

**Included:**
- Bootstrap do projeto Next.js (TS, App Router) com estrutura de route groups por perfil
- Bootstrap do Postgres via Docker Compose e do Prisma (schema, client, migration inicial)
- Modelo de usuário único com campo de role (`PARTICIPANT` | `ORGANIZER`)
- Cadastro de participante (nome, e-mail único, senha com hash)
- Login de participante e de organizador via Credentials Provider
- Logout
- Middleware de proteção de rotas: área do participante exige role `PARTICIPANT`; área do organizador exige role `ORGANIZER`
- Seed idempotente (2 organizadores + 1 participante) e documentação das credenciais e da chave de parceiro no README

**Excluded (fora de escopo desta feature, conforme PRD Seção 7):**
- Confirmação de e-mail, recuperação/redefinição de senha
- Autocadastro de organizador
- Autenticação multifator ou login social
- Gestão da chave de API de parceiro em si (apenas documentada no README; o uso da chave pertence a F07)

## 2. Architecture Impact

**Componentes afetados:**

| Caminho | Finalidade |
|---|---|
| `docker-compose.yml` | Serviço Postgres local |
| `prisma/schema.prisma` | Modelo `User` e configuração do datasource |
| `prisma/seed.ts` | Seed idempotente (organizadores + participante) |
| `src/lib/prisma.ts` | Client Prisma singleton |
| `src/lib/password.ts` | Hash e verificação de senha (bcryptjs) |
| `src/lib/validation/auth.ts` | Schemas Zod de cadastro e login |
| `src/auth.ts` | Configuração do Auth.js (Credentials Provider, callbacks `jwt`/`session`) |
| `src/app/api/auth/[...nextauth]/route.ts` | Handlers do Auth.js (sign-in/sign-out/sessão) |
| `src/app/api/auth/register/route.ts` | Endpoint de cadastro de participante |
| `src/middleware.ts` | Proteção de rotas por role |
| `src/app/(public)/cadastro/page.tsx` | Página de cadastro |
| `src/app/(public)/login/page.tsx` | Página de login |
| `src/components/auth/SignupForm.tsx` | Formulário de cadastro |
| `src/components/auth/LoginForm.tsx` | Formulário de login |
| `src/app/(participant)/layout.tsx` | Layout autenticado do participante, com logout |
| `src/app/(organizer)/layout.tsx` | Layout autenticado do organizador, com logout |
| `.env.example` | `DATABASE_URL`, `AUTH_SECRET`, `PARTNER_API_KEY` |
| `README.md` | Documentação das credenciais da seed e da chave de parceiro |

**Diagrama:**

```mermaid
graph TD
  A[Visitante/Participante/Organizador] --> B["SignupForm / LoginForm"]
  B --> C["POST /api/auth/register"]
  B --> D["Auth.js Credentials signIn()"]
  C --> E["src/lib/password.ts (hash)"]
  C --> F[(Postgres: User)]
  D --> G["src/auth.ts (authorize)"]
  G --> F
  G --> H["JWT session (role)"]
  H --> I["src/middleware.ts"]
  I --> J["(participant) routes"]
  I --> K["(organizer) routes"]
  L["prisma/seed.ts"] --> F
```

## 3. Technical Decisions

| Decisão | Abordagem Escolhida | Alternativa Considerada | Trade-off |
|---|---|---|---|
| Framework/arquitetura | Next.js (TS, App Router), monolito full-stack | Express API + SPA separada | Menos separação de camadas, mas um único processo/deploy, mais rápido para avaliação via CLI |
| Banco/ORM | PostgreSQL + Prisma via Docker Compose | SQLite + Prisma | Exige Docker localmente, mas dá suporte real a transações/locks, necessário para a concorrência segura de F04 |
| Autenticação | Auth.js (NextAuth v5), Credentials Provider, sessão JWT | Sessão própria (cookie httpOnly + tabela de sessão) | Sessão JWT é a estratégia suportada pelo Credentials Provider do Auth.js; abre mão de invalidação de sessão no servidor (aceitável, fora de escopo nesta versão) |
| Hash de senha | bcryptjs | argon2 | bcryptjs é pura JS, sem binding nativo; argon2 é mais resistente mas adiciona fricção no build/Docker |
| Validação | Zod | Validação manual | Zod integra nativamente com o `authorize` do Credentials Provider e gera tipos TS a partir do schema |
| Organização de rotas | Route groups `(public)`, `(participant)`, `(organizer)`, `api/partner/*` | Estrutura de pastas plana com checagem de role em cada página | Route groups permitem middleware único por prefixo de rota, evitando checagem de role duplicada em cada página |

## 4. Component Overview

**Backend:**

| Caminho do Arquivo | Novo/Modificado | Finalidade | Principais Responsabilidades |
|---|---|---|---|
| `prisma/schema.prisma` | Novo | Schema do banco | Define o modelo `User` com role; configura datasource Postgres |
| `prisma/seed.ts` | Novo | Seed idempotente | Upsert por e-mail dos 2 organizadores e 1 participante com senha já hasheada |
| `src/lib/prisma.ts` | Novo | Acesso a dados | Instancia e reusa um único `PrismaClient` entre requisições |
| `src/lib/password.ts` | Novo | Segurança | Gera hash bcrypt na criação; compara hash no login |
| `src/lib/validation/auth.ts` | Novo | Validação | Define `signupSchema` (nome, e-mail, senha ≥ 8) e `loginSchema` (e-mail, senha) |
| `src/auth.ts` | Novo | Configuração de auth | Credentials Provider com `authorize`; callbacks `jwt`/`session` propagando `role` e `id` |
| `src/app/api/auth/[...nextauth]/route.ts` | Novo | Rotas do Auth.js | Expõe `GET`/`POST` dos handlers gerados por `src/auth.ts` |
| `src/app/api/auth/register/route.ts` | Novo | Cadastro | Valida payload com `signupSchema`; checa e-mail único; cria `User` com role `PARTICIPANT` |
| `src/middleware.ts` | Novo | Controle de acesso | Lê a sessão; bloqueia `(participant)` sem role `PARTICIPANT` e `(organizer)` sem role `ORGANIZER`, redirecionando para login |

**Frontend:**

| Caminho do Arquivo | Novo/Modificado | Finalidade | Principais Responsabilidades |
|---|---|---|---|
| `src/app/(public)/cadastro/page.tsx` | Novo | Página de cadastro | Renderiza `SignupForm`; redireciona para a vitrine após sucesso |
| `src/app/(public)/login/page.tsx` | Novo | Página de login | Renderiza `LoginForm` compartilhado entre participante e organizador |
| `src/components/auth/SignupForm.tsx` | Novo | UI de cadastro | Campos nome/e-mail/senha; exibe erros de validação e de e-mail duplicado |
| `src/components/auth/LoginForm.tsx` | Novo | UI de login | Campos e-mail/senha; exibe mensagem genérica de erro |
| `src/app/(participant)/layout.tsx` | Novo | Layout autenticado | Verifica sessão (reforço client-side), expõe ação de logout |
| `src/app/(organizer)/layout.tsx` | Novo | Layout autenticado | Verifica sessão (reforço client-side), expõe ação de logout |

**Database:**

| Arquivo de Migration | Tabelas Afetadas | Operação | Notas |
|---|---|---|---|
| `prisma/migrations/0001_init/migration.sql` | `User` | CREATE | Cria a tabela de usuários com constraint de e-mail único e enum de role |

## 5. API Contracts

**Endpoint: Cadastro de Participante**
- **Method:** POST
- **Path:** `/api/auth/register`
- **Authentication:** Nenhuma (rota pública)

**Request:**

| Field | Type | Required | Validation | Description |
|---|---|---|---|---|
| `name` | `string` | Sim | 1–255 caracteres | Nome do participante |
| `email` | `string` | Sim | formato de e-mail válido, único na tabela `User` | E-mail de login |
| `password` | `string` | Sim | 8–72 caracteres | Senha em texto plano (hasheada antes de persistir) |

**Request Example:**
```json
{
  "name": "Ana Souza",
  "email": "ana@example.com",
  "password": "senhaSegura123"
}
```

**Response (Success - 201):**

| Field | Type | Description |
|---|---|---|
| `id` | `string` | Id do usuário criado |
| `name` | `string` | Nome informado |
| `email` | `string` | E-mail informado |
| `role` | `string` | Sempre `"PARTICIPANT"` |

**Response Example:**
```json
{
  "id": "c1b2a3d4-...",
  "name": "Ana Souza",
  "email": "ana@example.com",
  "role": "PARTICIPANT"
}
```

**Error Codes:**

| Code | HTTP Status | Description |
|---|---|---|
| `validation_error` | 400 | Campo ausente ou fora das regras de validação (nome vazio, e-mail inválido, senha < 8 caracteres) |
| `email_already_in_use` | 409 | Já existe um `User` com esse e-mail |

**Fluxo de login/logout (via Auth.js, sem contrato próprio):**
- Login: o cliente chama `signIn("credentials", { email, password })`; o Credentials Provider (`src/auth.ts`) valida contra `loginSchema`, busca o `User` por e-mail, compara o hash com `src/lib/password.ts`, e retorna o usuário (com `role`) ou lança erro genérico. A sessão resultante é um JWT com `id` e `role`.
- Logout: o cliente chama `signOut()`, que invalida o cookie de sessão e redireciona para a vitrine pública.

## 6. Data Model

**Table: `User`**

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | No | `gen_random_uuid()` | Chave primária |
| `name` | `varchar(255)` | No | - | Nome do usuário |
| `email` | `varchar(255)` | No | - | E-mail de login, único |
| `passwordHash` | `varchar(255)` | No | - | Hash bcrypt da senha |
| `role` | `varchar(20)` (enum `PARTICIPANT`, `ORGANIZER`) | No | - | Perfil do usuário |
| `createdAt` | `timestamptz` | No | `now()` | Data de criação |
| `updatedAt` | `timestamptz` | No | `now()` | Atualizado a cada modificação |

**Indexes:**

| Index Name | Columns | Type | Purpose |
|---|---|---|---|
| `uq_user_email` | `email` | btree unique | Garante e-mail único; usado na checagem de duplicidade e no login |

**Constraints:**

| Constraint | Type | Definition | Purpose |
|---|---|---|---|
| `pk_user` | PRIMARY KEY | `id` | Identificador único |
| `uq_user_email` | UNIQUE | `email` | Impede contas duplicadas pelo mesmo e-mail |
| `ck_user_role` | CHECK | `role IN ('PARTICIPANT', 'ORGANIZER')` | Restringe os valores possíveis de role |

**Exemplo de Migration:**
```sql
CREATE TABLE "User" (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL CHECK (role IN ('PARTICIPANT', 'ORGANIZER')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX uq_user_email ON "User"(email);
```

## 7. Testing Strategy

**Estrutura dos Arquivos de Teste:**

| Test File | Test Type | Target | Coverage Goal |
|---|---|---|---|
| `tests/unit/password.test.ts` | Unit | `src/lib/password.ts` | 100% |
| `tests/unit/validation-auth.test.ts` | Unit | `src/lib/validation/auth.ts` | 100% |
| `tests/integration/auth-register.test.ts` | Integration | `POST /api/auth/register` | 90% |
| `tests/integration/auth-login.test.ts` | Integration | Login via Credentials Provider | 90% |
| `tests/integration/route-protection.test.ts` | Integration | `src/middleware.ts` | 90% |
| `tests/integration/seed.test.ts` | Integration | `prisma/seed.ts` | 100% |

**Funções de teste:**

| Test Function | Description | Assertions |
|---|---|---|
| `hashesAndVerifiesPassword` | Hash gerado é verificável pela função de comparação | `compare(senha, hash) === true` |
| `rejectsWrongPassword` | Hash não valida senha incorreta | `compare(senhaErrada, hash) === false` |
| `signupSchemaRejectsShortPassword` | Senha com menos de 8 caracteres falha na validação | Schema lança erro de validação |
| `signupSchemaRejectsInvalidEmail` | E-mail fora do formato falha na validação | Schema lança erro de validação |
| `registerCreatesParticipant` | Cadastro válido cria `User` com role `PARTICIPANT` | 201, registro existe no banco com role correta (cobre critério de aceitação: cadastro com nome/e-mail/senha válidos) |
| `registerRejectsDuplicateEmail` | Cadastro com e-mail já existente é rejeitado | 409 `email_already_in_use` (cobre critério de aceitação: e-mail duplicado rejeitado) |
| `loginSucceedsWithValidCredentials` | Login de participante cadastrado funciona | Sessão criada com `role: PARTICIPANT` (cobre critério de aceitação: login com credenciais corretas) |
| `loginFailsWithGenericError` | Login com credenciais inválidas falha sem revelar se o e-mail existe | Erro genérico, sem distinção entre "e-mail não existe" e "senha errada" (cobre critério de aceitação: login incorreto com mensagem genérica) |
| `organizerLogsInWithSeedCredentials` | Organizador criado apenas pela seed consegue logar | Sessão criada com `role: ORGANIZER`; nenhuma rota de cadastro de organizador existe (cobre critério de aceitação: login de organizador apenas via seed) |
| `logoutInvalidatesSession` | Logout encerra a sessão | Acesso subsequente a rota protegida redireciona para login (cobre critério de aceitação: logout encerra sessão) |
| `middlewareBlocksUnauthenticatedAccess` | Acesso a `(participant)`/`(organizer)` sem sessão redireciona para login | Resposta de redirecionamento, não a página protegida |
| `seedIsIdempotent` | Rodar a seed duas vezes não duplica nem falha | Após duas execuções, ainda existem exatamente 2 organizadores e 1 participante (cobre critério de aceitação: seed idempotente) |
