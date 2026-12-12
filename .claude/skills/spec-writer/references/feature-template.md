## Visão Geral do Documento

Cada feature produz DOIS arquivos em uma subpasta:

| Arquivo | Finalidade | Foco do Conteúdo |
|------|---------|---------------|
| `spec.md` | Especificação técnica | Architecture, API Contracts, Data Model, Testing Strategy |
| `plan.md` | Roteiro de implementação | Fases, passos numerados com descrições de alto nível |

---

## Níveis de Complexidade

Classifique as features antes de gerar os documentos:

| Complexidade | Critério |
|------------|----------|
| `trivial` | Um único componente, sem mudanças de API, sem mudanças de BD, sem integrações |
| `simples` | Poucos componentes, 1-10 endpoints, pequenas mudanças no schema do BD, sem integrações |
| `médio` | Múltiplos componentes, 11-30 endpoints, mudanças regulares no schema do BD, integrações básicas |
| `complexo` | Múltiplas camadas, 30+ endpoints, migrations de BD complexas, serviços externos |

**Escala de profundidade por complexidade:**

| Seção | trivial | simples | médio | complexo |
|---------|---------|--------|--------|---------|
| 1. Overview | 2-3 parágrafos | 2-3 parágrafos | 3-4 parágrafos | 4-5 parágrafos |
| 2. Architecture | 1-2 componentes | 2-4 componentes | 4-8 componentes | 8+ componentes |
| 3. Decisions | 1 decisão | 1-2 decisões | 2-4 decisões | 4-6 decisões |
| 4. Components | 2-4 arquivos | 4-6 arquivos | 6-10 arquivos | 10+ arquivos |
| 5. API Contracts | Pular | 1-2 endpoints | 3-5 endpoints | 5+ endpoints |
| 6. Data Model | Pular | Schema básico | Schema completo + índices | Schema completo + migration |
| 7. Testing | Testes básicos | Arquivos de teste + funções | Abrangente | Matriz de testes completa |

**Escala do documento plan:**

| Complexidade | Fases | Passos | Detalhe da Descrição |
|------------|--------|-------|-------------------|
| trivial | 1 | 1 | Alto nível (1-2 frases) |
| simples | 2 | 3 | Alto nível (1-3 frases) |
| médio | 3-4 | 4-5 | Alto nível (1-3 frases) |
| complexo | 5-7 | 5-10 | Alto nível (1-3 frases) |

---

## Estrutura do Documento SPEC (7 Seções)

### Seção 1: Technical Overview

**Conteúdo:**
- **O quê (What):** Breve descrição do que será implementado
- **Por quê (Why):** Motivação técnica (não justificativa de negócio)
- **Scope:** O que está incluído vs. excluído

### Seção 2: Architecture Impact

**Conteúdo:**
- Lista de componentes afetados com caminhos de arquivo
- Diagrama Mermaid mostrando os componentes e o fluxo de dados

**Regra de citação de rótulos no Mermaid (deve ser seguida):**

Envolva qualquer rótulo de nó em aspas duplas quando ele contiver caracteres delimitadores de forma ou de aresta: `/`, `\`, `(`, `)`, `[`, `]`, `{`, `}`, `|`, ou `"`. Caso contrário, o parser do Mermaid trata esses caracteres como modificadores de forma e quebra o diagrama.

- Errado: `A[/login page]` — a `/` inicial abre um formato de trapézio que nunca é fechado
- Certo: `A["/login page"]`
- Errado: `B[src/app/page.tsx (RSC)]` — barra mais parênteses dentro do rótulo
- Certo: `B["src/app/page.tsx (RSC)"]`
- Identificadores ASCII simples podem ficar sem aspas: `[SiteHeader]`, `[Hero]`, `[Database]`

Regra geral: se um rótulo contém um caminho, uma anotação de tipo, um esclarecimento entre parênteses, ou qualquer pontuação além de espaços e hifens, coloque-o entre aspas.

**Padrões de diagrama:**

Somente frontend:
```mermaid
graph TD
    A[User] --> B[Component]
    B --> C[State Management]
    C --> D[UI Update]
```

Fullstack:
```mermaid
graph TD
    A[User] --> B[Frontend]
    B --> C[API Client]
    C --> D[API Endpoint]
    D --> E[Service Layer]
    E --> F[Database]
```

Com serviços externos:
```mermaid
graph TD
    A[User] --> B[Frontend]
    B --> C[Backend API]
    C --> D[Service Layer]
    D --> E[Database]
    D --> F[External API]
```

### Seção 3: Technical Decisions

**Formato:**

| Decisão | Abordagem Escolhida | Alternativa Considerada | Trade-off |
|----------|----------------|----------------------|-----------|
| [Decisão] | [Escolha] | [Alternativa] | [O que aceitamos] |

### Seção 4: Component Overview

**Tabelas por camada:**

**Frontend:**

| Caminho do Arquivo | Novo/Modificado | Finalidade | Principais Responsabilidades |
|-----------|--------------|---------|---------------------|
| `src/components/Feature.tsx` | Novo | Finalidade | 2-3 responsabilidades |

**Backend:**

| Caminho do Arquivo | Novo/Modificado | Finalidade | Principais Responsabilidades |
|-----------|--------------|---------|---------------------|
| `app/services/feature.py` | Novo | Lógica de negócio | 2-3 responsabilidades |

**Database:**

| Arquivo de Migration | Tabelas Afetadas | Operação | Notas |
|----------------|-----------------|-----------|-------|
| `YYYYMMDD_create_table.sql` | `table_name` | CREATE | Finalidade |

### Seção 5: API Contracts

**Para cada endpoint, inclua:**

- Method, Path, Authentication
- Tabela de request com: Field, Type, Required, Validation, Description
- Exemplo de request em JSON
- Tabela de response com: Field, Type, Description
- Exemplo de response em JSON
- Tabela de códigos de erro com: Code, HTTP Status, Description

**Exemplo:**

**Endpoint: Record Token Usage**
- **Method:** POST
- **Path:** `/api/v1/analytics/token-usage`
- **Authentication:** JWT Bearer

**Request:**

| Field | Type | Required | Validation | Description |
|-------|------|----------|------------|-------------|
| `video_id` | `uuid` | Yes | valid UUID | Reference to video |
| `service` | `string` | Yes | enum: openai, anthropic | AI provider |
| `tokens_input` | `integer` | Yes | min: 0 | Input tokens |

**Request Example:**
```json
{
  "video_id": "550e8400-e29b-41d4-a716-446655440000",
  "service": "openai",
  "tokens_input": 1500
}
```

**Response (Success - 201):**

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | Always "success" |
| `data.id` | `uuid` | Created record ID |
| `data.video_id` | `uuid` | Video reference |
| `data.tokens_total` | `integer` | Computed total tokens |
| `data.cost_usd` | `decimal` | Calculated cost |

**Response Example:**
```json
{
  "status": "success",
  "data": {
    "id": "660e8400-e29b-41d4-a716-446655440001",
    "video_id": "550e8400-e29b-41d4-a716-446655440000",
    "service": "openai",
    "tokens_input": 1500,
    "tokens_total": 1500,
    "cost_usd": 0.0045
  }
}
```

**Error Codes:**

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `TOKEN001` | 400 | Invalid service provider |
| `TOKEN002` | 404 | Video not found |

### Seção 6: Data Model

**Para cada tabela, inclua:**

**Table: `table_name`**

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | `uuid` | No | `gen_random_uuid()` | Primary key |
| `field` | `varchar(255)` | No | - | Description |

**Indexes:**

| Index Name | Columns | Type | Purpose |
|------------|---------|------|---------|
| `ix_table_field` | `field` | btree | Query optimization |

**Constraints:**

| Constraint | Type | Definition | Purpose |
|------------|------|------------|---------|
| `pk_table` | PRIMARY KEY | `id` | Unique identifier |
| `fk_table_ref` | FOREIGN KEY | `ref_id REFERENCES other(id)` | Referential integrity |

**Notas de Compatibilidade entre Bancos (Cross-Database):**
- Use `uuid` com um helper de GUID para compatibilidade entre PostgreSQL/SQLite
- Use `decimal(10,4)` em vez do tipo `money`
- Use o padrão `varchar(N)` com enum em vez de ENUM nativo para SQLite
- Use `timestamptz` (PostgreSQL) com fallback para `datetime` (SQLite)

**Exemplo de Migration:**
```sql
CREATE TABLE table_name (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    field VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX ix_table_field ON table_name(field);
```

### Seção 7: Testing Strategy

**Estrutura dos Arquivos de Teste:**

| Test File | Test Type | Target | Coverage Goal |
|-----------|-----------|--------|---------------|
| `tests/unit/test_service.py` | Unit | `service` | 90% |
| `tests/integration/test_api.py` | Integration | API endpoints | 80% |

**Para cada arquivo de teste, liste as funções:**

| Test Function | Description | Assertions |
|---------------|-------------|------------|
| `test_create_success` | Valid creation | Returns object, DB record exists |
| `test_create_invalid` | Validation failure | Raises ValidationError |

---

## Estrutura do Documento PLAN

### Cabeçalho

```markdown
# Implementation Plan: [Feature Name]

**Prerequisites:**
- Tools/libraries with versions
- Environment variables
- Configuration files
```

### Fases e Passos

**Formato:**
```markdown
### Stage N: [Phase Name]

**1. Component Name** - High-level description of what needs to be done. Reference the spec for technical details.

**2. Next Component** - Another high-level description...
```

**Numeração:** Contínua ao longo de todas as fases (1, 2, 3, 4...)

**Requisitos da descrição do passo:**
- 1-3 frases descrevendo O QUE precisa ser feito
- Foco no resultado, não nos detalhes de implementação
- Referencie a spec para os detalhes técnicos
- A spec contém todos os detalhes técnicos; o plan guia a ordem de execução

**Evite nas descrições dos passos:**
- Tipos de dados específicos, nomes de coluna, assinaturas de método
- Regras de validação, constraints, comportamentos de cascade
- Trechos de código ou pseudocódigo
- Referências a testes

---

## Diretrizes de Conteúdo

### Documento SPEC - FAÇA:

1. Inclua caminhos de arquivo completos com as responsabilidades
2. Inclua exemplos detalhados de request/response em JSON
3. Inclua tipos de campo, regras de validação, códigos de erro
4. Inclua schemas de tabela completos com índices e constraints
5. Inclua exemplos de migration em SQL
6. Inclua nomes específicos de arquivos de teste e funções
7. Use diagramas Mermaid para a arquitetura
8. Apresente os trade-offs das decisões
9. Referencie padrões já existentes: "Siga o padrão X da feature Y"

### Documento SPEC - NÃO FAÇA:

1. Não inclua implementação real de código
2. Não inclua instruções passo a passo
3. Não repita os requisitos de produto do PRD
4. Não inclua estimativas de tempo
5. Não adicione user stories ou justificativa de negócio

### Documento PLAN - FAÇA:

1. Use uma lista numerada ao longo de todas as fases
2. Formato: **Número. Nome do Componente** - parágrafo de alto nível
3. Descreva O QUE precisa ser feito (1-3 frases)
4. Referencie a spec para os detalhes técnicos
5. Agrupe em fases

### Documento PLAN - NÃO FAÇA:

1. Não inclua trechos de código ou pseudocódigo
2. Não inclua detalhes de implementação (tipos de dados, colunas, métodos)
3. Não adicione seções de teste dentro dos passos
4. Não mencione arquivos de teste ou implementação
5. Não repita decisões de arquitetura da spec
6. Não adicione estimativas de tempo
7. Não use bullets dentro dos passos
8. Não inclua níveis de prioridade

---

## Exemplos

### Passo de Plan Correto (Alto Nível)

```markdown
**1. Token Usage Model and Migration** - Create the database model and migration for tracking API token usage per video. Set up relationships to users and videos with appropriate indexes for query performance.
```

### Passo de Plan Errado (Detalhado Demais)

```markdown
**1. Token Usage Model and Migration** - Create the SQLAlchemy model for the `token_usage` table with fields including `user_id` (uuid, FK to users, ON DELETE CASCADE), `video_id` (uuid, FK to videos), `service` (varchar(50), enum: openai/anthropic/google)...
```

### Passo de Plan Errado (Vago Demais)

```markdown
**1. Token Usage Model** - Create a model to track token usage with the necessary fields.
```
