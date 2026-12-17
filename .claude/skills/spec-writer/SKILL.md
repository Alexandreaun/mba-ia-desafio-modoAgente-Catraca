---
name: spec-writer
description: Gera a especificação técnica de implementação (spec) e o plano (plan) para uma ou mais features com base no PRD, na análise do codebase e em clarificação iterativa. Suporta modo batch para gerar múltiplas features da mesma wave em paralelo.
---

# Feature Specs Writer

Gera especificações técnicas prontas para implementação com base no PRD do projeto e nos padrões já existentes no codebase. A skill tem dois modos:

- **Modo single-feature (padrão):** opera em uma feature por vez, identificada pelo seu ID de feature no PRD (F01, F02...), com uma entrevista interativa (Passos 1–6 abaixo).
- **Batch Mode:** opera em múltiplas features da mesma wave em paralelo, aceitando automaticamente todas as recomendações da entrevista (Auto-Accept). É ativado automaticamente quando a entrada contém múltiplos IDs, uma referência de wave, ou uma mistura dos dois. Veja a seção **Batch Mode** perto do final deste arquivo.

**Output:** são necessários DOIS arquivos:
1. `spec.md` - Especificação técnica (7 seções)
2. `plan.md` - Plano de implementação (fases e passos)

**Local do output:** `docs/<feature-id>-<kebab-name>/spec.md` e `docs/<feature-id>-<kebab-name>/plan.md`
- O `<kebab-name>` é derivado do nome da feature na Seção 6 do PRD (minúsculas, espaços → hífens, caracteres especiais removidos). Exemplo: `F03. Vitrine de Eventos` → `docs/F03-vitrine-de-eventos/`.

---

## Passos de Execução (6 Passos)

Nota: estes são passos internos de execução do agente. O documento de plano (plan) gerado terá de 1 a 5 fases, dependendo da complexidade da feature.

### Passo 1: Resolver Entrada e Pré-Análise

**1.1: Identificar o PRD e a feature alvo**

Aceite entrada livre do usuário. O usuário pode referenciar a feature pelo ID (`F03`), pelo nome (`Video Upload`), pelo caminho (`docs/PRD.md F03`), ou qualquer combinação. Resolva a referência:

- Localize o arquivo do PRD a partir da referência do usuário ou procure em `docs/PRD.md`, `PRD.md`, ou locais convencionais similares. Se existirem múltiplos PRDs plausíveis, pergunte ao usuário qual usar.
- Identifique a feature alvo dentro do PRD pelo ID ou nome.
- Se a entrada for ambígua (ex.: "upload" corresponde a múltiplas features), confirme com o usuário antes de prosseguir.
- Se a feature referenciada não existir no PRD, liste as features disponíveis na Seção 8 e peça ao usuário para esclarecer.

**O PRD é obrigatório.** Se nenhum PRD for encontrado no projeto, pare e instrua o usuário a gerar um primeiro com a skill `prd-writer`. Não recorra a uma entrevista não estruturada como alternativa.

**1.2: Verificar prontidão de dependências e Foundation features (greenfield)**

Leia a Seção 8 do PRD (Dependency Graph). Para cada feature na coluna `Dependencies` da feature alvo, verifique se ela parece estar implementada no codebase (existem arquivos de código correspondentes ao escopo da feature). Se alguma dependência ainda não estiver implementada, avise o usuário: "F<X> depende de F<Y> (ainda não implementada). Continuar mesmo assim?" Prossiga apenas se confirmado.

Se o PRD contiver uma subseção **Foundation Features** na Seção 8, aplique estas verificações adicionais com base no estado de implementação de cada Foundation feature:

- **Detecção do estado de Foundation (o sinal correto de greenfield):** para cada feature listada em Foundation Features, verifique se ela parece implementada no codebase procurando por um ou mais arquivos de saída característicos que a feature deveria criar — por exemplo, um schema/migration de ORM para uma Foundation de banco de dados, um módulo de sessão/middleware para uma Foundation de auth, um arquivo de layout/template raiz para uma Foundation de layout, ou qualquer artefato equivalente na stack em uso (framework web, serviço backend, app mobile, etc.). NÃO se baseie apenas na presença de marcadores genéricos de projeto, como uma pasta de código-fonte ou um arquivo de manifesto/pacote — qualquer ferramenta de scaffolding (`create-next-app`, `rails new`, `django-admin startproject`, etc.) já cria esses artefatos, mas as Foundation features do PRD ainda podem não estar implementadas.
  - **Greenfield** = nenhuma Foundation feature está implementada ainda.
  - **Foundation parcial** = algumas Foundation features estão implementadas, outras ainda pendentes.
  - **Foundation completa** = todas as Foundation features estão implementadas.
- **Cenário 1 — greenfield + a feature alvo É uma Foundation feature:** prossiga sem aviso extra. Este é o caminho esperado para um projeto greenfield.
- **Cenário 2 — greenfield + a feature alvo NÃO está em Foundation Features:** avise o usuário: "Este parece ser um projeto greenfield (nenhuma Foundation feature está implementada ainda). F<target> não é uma Foundation feature. As Foundation features (F<ID>, ...) configuram a infraestrutura compartilhada e deveriam ser implementadas primeiro. Recomendo começar com F<first-foundation>. Continuar com F<target> mesmo assim?" Prossiga apenas se confirmado.
- **Cenário 3 — Foundation parcial (algumas Foundation features implementadas, outras pendentes) e o alvo não é uma das Foundations restantes:** liste as Foundation features pendentes e avise: "As Foundation features F<ID1>, F<ID2>... ainda não estão implementadas. Implementar F<target> antes delas pode gerar conflitos de arquivos no scaffolding. Continuar mesmo assim?" Prossiga apenas se confirmado.
- **Foundation completa (codebase maduro para fins de Foundation):** pule todas as verificações específicas de Foundation. A verificação normal de prontidão de dependências acima já é suficiente.

**Nota de Batch Mode:** No Batch Mode, o orquestrador realiza essas verificações de dependência e Foundation uma única vez para todo o batch (B.2 e B.3) e filtra as features antes do dispatch. Os sub-agentes pulam todo prompt de "avisar o usuário / Continuar mesmo assim?" neste passo — assuma que a verificação já foi resolvida pelo orquestrador e prossiga.

**1.3: Descoberta de Padrões do Codebase (duas camadas)**

Explore o codebase antes de escrever a spec (antes da entrevista no modo single-feature; antes de aplicar a Auto-Accept Policy no Batch Mode) para extrair padrões. Isso é obrigatório sempre que o codebase não estiver vazio — não espere o usuário fornecer caminhos.

**Camada 1 — Baseline (piso, não teto):** no mínimo, extraia padrões observáveis nestas categorias. Os exemplos são ilustrativos em múltiplas stacks — as categorias são a intenção agnóstica de stack.
- Runtime e linguagem (qualquer uma — Node, Python, Ruby, Go, Java, .NET, Rust, PHP, etc.)
- Framework e layout do projeto (qualquer um — Next.js/Remix, Django/Flask/FastAPI, Rails, Spring, Phoenix, etc.)
- Banco de dados e acesso a dados (qualquer um — Postgres/MySQL/Mongo/SQLite; Prisma/SQLAlchemy/ActiveRecord/GORM/Entity Framework; SQL puro)
- Estratégia e biblioteca de autenticação
- Estilo de API ou ponto de entrada (REST, GraphQL, RPC, CLI, job queue, event handler — o que o projeto usar) e formato de resposta/erro
- Abordagem de validação (schemas tipados, validadores em runtime, checagens manuais — o que o codebase preferir)
- Framework e estilo de testes (unitários e de integração)
- Tratamento de erros (exceptions, Result types, códigos de erro, panic/recover, etc.)
- Estrutura de pastas e convenções de nomenclatura

**Camada 2 — Exploração ampla (também obrigatória):** além do baseline, capture qualquer padrão adicional observado que possa informar a implementação — decisões arquiteturais, idiomas do codebase, abstrações recorrentes, logging/observabilidade, gestão de configuração, convenções de deploy, internacionalização, acessibilidade, qualquer coisa. Não se restrinja à lista do baseline. Um relatório completo em um projeto de porte médio tipicamente tem de 8 a 15 padrões.

**1.4: Tratamento de codebase vazio**

Se o codebase estiver vazio ou tiver apenas scaffolding (ex.: apenas `package.json` com valores padrão, sem implementação em `src/` ainda), pule a descoberta das Camadas 1/2 e planeje perguntar questões transversais de stack diretamente durante o Passo 2 (essas perguntas serão feitas apenas uma vez — na primeira feature. As features seguintes encontrarão as respostas no codebase).

**Nota de Batch Mode:** No Batch Mode não há entrevista do Passo 2. Aplique a linha "Empty codebase bootstrap" da Auto-Accept Policy: recorra às melhores práticas de mercado para a stack detectada (ou para o scaffolding existente, se houver), e documente toda escolha de bootstrap explicitamente na seção Assumptions/Decisions da spec.

**1.5: Ler os dados da feature no PRD**

Extraia a definição completa da feature alvo no PRD e carregue-a como contexto para a spec (usado pela entrevista no modo single-feature, e pela Auto-Accept Policy no Batch Mode):
- Nome e ID da feature
- Bloco Consumes (se presente)
- Bloco Provides (se presente)
- Bloco Core Scope (se presente)
- Bloco Full Scope additions (se presente)
- Capabilities
- Experience
- Error Handling (se presente)
- Critérios de aceitação por feature da Seção 9
- Critérios de Cross-Feature Integration da Seção 9 que referenciam esta feature (como consumidora ou como provedora)

**1.6: Apresentar o entendimento ao usuário**

```
Com base na minha análise, entendo que você quer implementar:

**Feature:** F<ID>. <Nome>
**Resumo Técnico:** [1-2 frases derivadas de Capabilities + Experience do PRD]
**Padrões observados no codebase:** [resumo dos achados da Camada 1 + Camada 2, ou "codebase vazio — faremos bootstrap"]
**Contexto do PRD carregado:** Consumes, Provides, Core Scope, Full Scope, Capabilities, Experience, Error Handling, critérios de aceitação

Preciso esclarecer algumas decisões técnicas que o PRD e o codebase ainda não respondem.
```

**Nota de Batch Mode:** Os sub-agentes pulam este passo — não há um usuário interativo para quem apresentar. O plano consolidado do orquestrador (B.4) cobre o entendimento compartilhado para o batch.

### Passo 2: Entrevista

**Substituição em Batch Mode:** No Batch Mode, este passo inteiro é substituído pela Auto-Accept Policy (veja a seção Batch Mode). Os sub-agentes pulam o Passo 2 e seguem direto para o Passo 3 com os defaults de Auto-Accept aplicados. Toda instrução "pergunte ao usuário" abaixo se torna "aplique o default de Auto-Accept e documente a escolha nas assumptions da spec".

Entreviste o usuário insistentemente sobre todos os aspectos deste plano até chegarmos a um entendimento compartilhado. Percorra cada ramo da árvore de decisão, resolvendo as dependências entre decisões uma a uma. Para cada pergunta, forneça sua resposta recomendada.

Faça as perguntas uma por vez.

Se uma pergunta puder ser respondida explorando o codebase ou lendo o PRD, explore ou leia em vez de perguntar.

**Pergunta de escopo (faça primeiro, quando aplicável):** Se a feature tiver os blocos `Core Scope` e `Full Scope additions` no PRD, pergunte: "A spec deve cobrir apenas o Core Scope, ou Core + Full Scope additions?". Se apenas um dos blocos estiver presente, ou nenhum deles, pule esta pergunta e assuma o escopo completo da feature.

**Regra anti-redundância:** NÃO pergunte sobre nada já observável em:
- A definição da feature no PRD (Consumes, Provides, Core Scope, Capabilities, Experience, Error Handling)
- Os critérios de aceitação da feature no PRD
- Os padrões do codebase descobertos no Passo 1.3
- Um `spec.md` ou `plan.md` já gerado anteriormente para outra feature no mesmo projeto (quando existirem e forem relevantes)

Concentre a entrevista em decisões que o PRD e o codebase **ainda não** respondem: arquitetura interna, detalhes do schema do banco de dados (colunas, índices, constraints), assinaturas de endpoint, regras de validação não especificadas em Capabilities, nomenclatura de novos arquivos, escolha entre bibliotecas quando os padrões não estão estabelecidos, edge cases não cobertos por Error Handling.

**Especificações parciais do PRD:** Quando o PRD menciona uma capacidade mas omite um detalhe específico (ex.: "chunked upload" sem o tamanho do chunk), pergunte pelo detalhe faltante em vez de assumir um default.

**Bootstrap de codebase vazio:** Se o Passo 1.4 sinalizou codebase vazio, faça as perguntas transversais de stack diretamente durante este passo (framework, ORM, auth, estilo de API, validação, testes, tratamento de erros, estrutura de pastas). Uma vez implementada a primeira feature, o codebase se torna a referência para as features seguintes.

### Passo 3: Resumo e Assumptions

Após receber as respostas:
- Resuma as decisões técnicas tomadas
- Liste as assumptions derivadas do PRD, dos padrões do codebase e das respostas da entrevista
- Anote explicitamente quais blocos do PRD informaram quais partes da spec (rastreabilidade)

**Nota de Batch Mode:** No Batch Mode não há respostas de entrevista. Trate cada default de Auto-Accept aplicado como se fosse uma resposta de entrevista — liste-o nas assumptions, nomeie a linha da policy que o produziu, e sinalize-o para que o usuário possa revisar e sobrepor depois. A rastreabilidade com os blocos do PRD funciona do mesmo jeito que no modo single-feature.

### Passo 4: Gerar os Documentos

**Anuncie:** "Gerando DOIS documentos: SPEC e PLAN..."

**Orientação de escala por complexidade:**
- trivial: 1-2 fases, 2-4 passos
- simples: 2-3 fases, 5-8 passos
- médio: 3-4 fases, 10-15 passos
- complexo: 4-5 fases, 15-25 passos

Nota: a profundidade do documento SPEC (schemas, índices, migrations) escala com a complexidade. Os passos do PLAN são sempre de alto nível, independentemente da complexidade.

**4.1: Gerar SPEC**:
- Escale as seções com base no COMPLEXITY_LEVEL:
  - trivial/simples: pule API Contracts e Data Model se não aplicáveis
  - médio/complexo: todas as 7 seções são obrigatórias
- Escale a profundidade dentro das seções com base na complexidade
- Inclua exemplos em JSON, migrations SQL, especificações de teste
- **Se FEATURE_CROSS_CUTTING existir:** inclua os aspectos transversais integrados na seção Scope:
  ```
  **Included:**
  - Core feature functionality
  - Integrated from cross-cutting concerns:
  ```

**Mapeamento PRD → SPEC (aplique de forma consistente em todas as specs):**

| Bloco do PRD | Destino no spec.md |
|-----------|---------------------|
| Consumes | Scope (contratos de entrada) + API Contracts (quando a entrada chega via API) |
| Provides | Scope (contratos de saída) + API Contracts (quando a saída é exposta via API) |
| Core Scope | Scope → "Included" |
| Full Scope additions | Scope → "Deferred" (quando o usuário escolheu apenas Core) ou "Included" (quando o usuário escolheu Core + Full) |
| Capabilities | Requirements / Business Rules |
| Experience | Requirements / UX Flows |
| Error Handling | seção Error Handling |
| Critérios de aceitação por feature da Seção 9 | Testing Strategy → testes de aceitação |
| Critérios de Cross-Feature Integration da Seção 9 (referenciando esta feature) | Testing Strategy → testes de integração |

**4.2: Gerar PLAN**:
- Seção de Pré-requisitos
- Fases com passos numerados (1-3 frases cada, alto nível)
- Descreva O QUE fazer, referenciando a spec para o COMO

Use o seguinte template para gerar os arquivos: `references/feature-template.md`

**Anuncie:** "Ambos os documentos prontos. Seguindo para salvar..."

### Passo 5: Validar e Salvar

**Valide antes de salvar:**

Documento SPEC:
- [ ] Seções obrigatórias presentes (todas as 7 para médio/complexo, pule API/DB se N/A para trivial/simples)
- [ ] A visão geral dos componentes tem caminhos de arquivo completos
- [ ] Os contratos de API têm exemplos em JSON (se incluídos)
- [ ] O modelo de dados tem tipos de coluna, índices, constraints (se incluído)
- [ ] A estratégia de testes tem funções de teste específicas
- [ ] Os blocos do PRD foram mapeados corretamente conforme a tabela PRD → SPEC
- [ ] Consumes/Provides do PRD estão refletidos em Scope ou API Contracts
- [ ] Os critérios de Cross-Feature Integration da Seção 9 do PRD que referenciam esta feature aparecem como testes de integração

Documento PLAN:
- [ ] Passos numerados ao longo das fases
- [ ] Formato: **N. Componente** - Parágrafo de alto nível (1-3 frases)
- [ ] Os passos descrevem O QUE, não COMO (a spec tem os detalhes)

**Salve ambos os arquivos em `docs/<feature-id>-<kebab-name>/spec.md` e `docs/<feature-id>-<kebab-name>/plan.md`.** Crie a pasta se ela não existir. Verifique ambos os arquivos com a ferramenta Read.

### Passo 6: Reportar o Resultado

Informe o caminho dos arquivos de spec e plan, o nível de complexidade da feature, e quantas fases há no plano.

---

## Batch Mode

Gera specs para múltiplas features da mesma wave em paralelo, aceitando automaticamente todas as recomendações da entrevista (Auto-Accept). Este modo é uma camada fina de orquestração sobre os Passos 1–6: os sub-agentes executam o fluxo completo de single-feature; o orquestrador apenas resolve a entrada, valida, dispara (dispatch) e reporta.

### Ativação

A skill entra em Batch Mode automaticamente quando a entrada corresponde a qualquer um destes formatos:
- Múltiplos IDs de feature: `F01 F02 F03`
- Referência de wave: `wave 3`
- Mistura dentro da mesma wave: `wave 3 F04`
- Múltiplos nomes de feature, ou nomes misturados com IDs, desde que todos resolvam para a mesma wave

Entradas de uma única feature (ex.: `F03`, `Video Upload`) continuam usando o fluxo interativo (Passos 1–6).

### Regra da mesma wave

Todas as features em um único batch devem pertencer à mesma wave (conforme a Seção 8 do PRD).

- Entradas cross-wave (ex.: `wave 3 wave 4`, ou `F04 F05` onde F04 é da wave 3 e F05 é da wave 4) são rejeitadas. Mensagem: "Features de waves diferentes não podem ser geradas no mesmo batch. Specs de waves posteriores são mais ricas quando geradas depois que as waves anteriores já foram implementadas, pois o codebase tem mais padrões para observar. Execute a wave N primeiro."
- Misturar `wave N` com nomes/IDs de feature adicionais só é permitido se todas as features listadas pertencerem à wave N. Qualquer exceção dispara a mesma rejeição.
- Número de wave desconhecido → rejeite, listando as waves disponíveis na Seção 8.
- ID/nome de feature desconhecido → rejeite, listando as features disponíveis.

### Fluxo de orquestração

O Passo 1 (Resolver Entrada e Pré-Análise) é adaptado para o contexto de batch como descrito abaixo. Os Passos 2–6 NÃO são executados pelo orquestrador — eles rodam dentro de cada sub-agente, um por feature, conforme a Auto-Accept Policy.

**B.1: Resolver o batch**

- **Localize o PRD** usando as regras do Passo 1.1 (caminho fornecido pelo usuário, `docs/PRD.md`, `PRD.md`, ou local similar). Se nenhum PRD for encontrado, pare e direcione o usuário para `prd-writer`. Se existirem múltiplos PRDs plausíveis, pergunte ao usuário qual usar ANTES de continuar — esta é a primeira pausa interativa possível no orquestrador.
- Converta a entrada em uma lista de features alvo (expanda waves, mescle listas, remova duplicatas).
- Se o PRD não tiver uma subseção `Execution Waves` na Seção 8 e a entrada referenciar uma wave (ex.: `wave 3`), rejeite com: "Referências a wave exigem uma subseção 'Execution Waves' na Seção 8 do PRD, que este PRD não possui. Use IDs de feature diretamente ou atualize o PRD." Não tente sintetizar waves.
- Se algum nome de feature na entrada for ambíguo (corresponde a múltiplas features no PRD, ex.: "upload" corresponde a F03 e F11), liste os candidatos ao usuário e peça desambiguação ANTES de prosseguir com o restante do B.1. Esta é a segunda pausa interativa possível antes do plano consolidado.
- Se algum ID ou nome de feature não existir no PRD, rejeite com a lista de features disponíveis.
- Valide a regra da mesma wave.
- Para cada alvo, verifique se `docs/<feature-id>-<kebab-name>/spec.md` já existe. Marque essas features como "já tem spec".

**B.2: Classificação de greenfield e Foundation**

Aplique a detecção de estado de Foundation do Passo 1.2 uma única vez para todo o batch. Classifique cada feature alvo como:
- **Foundation, não implementada** → deve rodar sequencialmente (o scaffolding compartilhado impede paralelismo).
- **Não-Foundation, ou Foundation já implementada** → elegível para o pool paralelo.

**B.3: Prontidão de dependências**

Para cada feature alvo, verifique suas dependências no PRD (Seção 8). Se uma dependência não estiver implementada E não estiver ela mesma no batch atual, marque a feature como "dependência faltante — vai abortar". Dependências satisfeitas por outras features do mesmo batch são aceitáveis (elas serão especificadas juntas; a ordem de implementação é decisão do usuário).

**B.4: Apresentar o plano consolidado e aguardar confirmação**

Mostre o plano e aguarde confirmação explícita. Template padrão:

```
Plano de batch para <entrada>:
- F04 Video Library (apenas Core) — nova
- F07 Background Processing Pipeline (escopo completo) — já tem spec (pular / regenerar?)
- F12 Administration Panel (escopo completo — sem divisão Core/Full) — nova

Modo: paralelo (N sub-agentes)   # ou "sequencial (Foundation detectada)" quando aplicável
Estado do codebase: Foundation completa   # ou greenfield / Foundation parcial
Auto-accept: todas as recomendações do spec-writer serão aplicadas
Destino: docs/F04-video-library/, docs/F07-background-processing-pipeline/, docs/F12-administration-panel/

OK para prosseguir? (sim/não)
```

Tag de escopo por feature (escolha a correta conforme o formato do PRD):
- `(apenas Core)` — a feature tem no PRD tanto o bloco `Core Scope` quanto `Full Scope additions` (Auto-Accept escolhe Core).
- `(escopo completo)` — a feature tem no PRD apenas um dos blocos de escopo, então Core e Full são o mesmo.
- `(escopo completo — sem divisão Core/Full)` — a feature não tem nenhum dos dois blocos no PRD; a feature inteira está no escopo.

Tags de status por feature: `nova`, `já tem spec (pular / regenerar?)`, `dependência faltante — vai abortar`, `Foundation, vai rodar sequencialmente`, `já implementada (Foundation), pulando`.

Prossiga apenas com "sim" explícito. Com "não" ou qualquer resposta negativa/ambígua, aborte de forma limpa sem disparar sub-agentes e sem criar nenhum arquivo. Se o usuário quiser mudar o plano, ele reinvoca a skill com a entrada atualizada. Features marcadas "já tem spec" são puladas por padrão; o usuário pode solicitar a regeneração na resposta de confirmação (ex.: "sim, regenere F07").

**B.5: Disparar os sub-agentes**

- **Fase sequencial (apenas Foundations, quando greenfield ou Foundation parcial):** dispare os sub-agentes de Foundation um a um, aguardando cada um terminar antes de iniciar o próximo, na ordem em que aparecem na Seção 8 do PRD.
- **Fase paralela:** dispare todos os demais sub-agentes em uma única mensagem com múltiplas chamadas da ferramenta Agent, sem limite de concorrência.
- Cada prompt de sub-agente inclui:
  - O ID da feature alvo e o caminho do PRD
  - Instrução para executar os Passos 1–6 deste SKILL.md para essa feature
  - A Auto-Accept Policy abaixo, substituindo a entrevista interativa (Passo 2)
  - Lembrete para salvar `spec.md` e `plan.md` conforme o Passo 5

Cada sub-agente realiza sua própria Descoberta de Padrões (Passo 1.3) de forma independente — sem compartilhamento entre sub-agentes.

**B.6: Coletar e reportar**

Aguarde todos os sub-agentes. Reporte o resultado consolidado:

```
Batch completo: 3/4 features geradas com sucesso
✓ F04 → docs/F04-video-library/
✓ F07 → docs/F07-background-processing-pipeline/
✓ F12 → docs/F12-administration-panel/
✗ F05 → falhou: <motivo>
```

Falhas de sub-agente são isoladas — os demais sub-agentes continuam. Features que falharem podem ser executadas novamente de forma individual.

### Auto-Accept Policy

Cada sub-agente pula a entrevista interativa (Passo 2) e aplica estes defaults para as decisões que a entrevista teria levantado:

| Decisão | Default |
|---|---|
| Escopo (Core vs Core+Full, quando ambos os blocos existem) | Apenas Core |
| Decisões técnicas com recomendação clara do spec-writer | Aplicar a recomendação |
| Dependência ainda não implementada (aviso do Passo 1.2) | O orquestrador trata isso no B.3 — o sub-agente nunca recebe uma feature com uma dependência externa não satisfeita; pule o aviso do Passo 1.2 inteiramente |
| Avisos de Foundation em greenfield (Cenários 2/3 do Passo 1.2) | O orquestrador trata isso no B.2 — o sub-agente pula esses cenários |
| Feature requer tecnologia nova não presente no codebase | Confirmar automaticamente; documentar a nova dependência nas decisions/assumptions da spec |
| Múltiplos padrões conflitantes no codebase | Escolher o mais frequente (ou o mais recente em caso de empate); documentar a escolha |
| Referência de feature ambígua | Não pode ocorrer — o orquestrador pede ao usuário para desambiguar no B.1 antes do dispatch |
| Bootstrap de codebase vazio (Passo 1.4) | Recorrer às melhores práticas de mercado para a stack detectada; documentar as assumptions explicitamente |
| Especificações parciais do PRD (Passo 2 — capacidade mencionada mas um detalhe técnico omitido, ex.: "chunked upload" sem o tamanho do chunk) | Aplicar um default padrão de mercado para o detalhe faltante; documentá-lo como uma assumption explícita na spec. NÃO bloquear. |
| Descrição muito vaga (a definição da feature deixa muitas decisões abertas) | Aplicar defaults de melhores práticas para cada decisão aberta e documentá-los como assumptions explícitas na spec; nunca inferir silenciosamente |
| Nenhum padrão de codebase encontrado (codebase não vazio, mas a Descoberta de Padrões não retornou nada) | Recorrer às melhores práticas de mercado para a stack detectada; documentar como uma assumption explícita |

Todas as demais regras do spec-writer (conteúdo guiado pelo PRD, aderência aos padrões do codebase, validação de SPEC/PLAN, nomenclatura kebab-case, estrutura de arquivos) se aplicam sem alteração.

**Requisito de documentação:** sempre que um sub-agente aplicar um default de Auto-Accept para uma decisão que o PRD não respondeu, ele DEVE registrar essa decisão em uma subseção "Assumptions" ou "Decisions" da spec, para que o usuário possa revisar e corrigir depois.

---

## Regras

**Precedência:** Quando uma feature está rodando em Batch Mode, os grupos de regra `(Batch Mode)` abaixo sobrepõem qualquer regra conflitante nas listas gerais `Sempre`/`Nunca` — notadamente, o Batch Mode sobrepõe as regras relacionadas à entrevista ("Preservar o estilo iterativo da entrevista", "Pular perguntas da entrevista...", etc.). Todas as regras não conflitantes continuam se aplicando.

**Sempre:**
- Gerar DOIS arquivos (spec e plan) em `docs/<feature-id>-<kebab-name>/`
- Validar ambos os documentos antes de salvar
- Executar a Descoberta de Padrões do Codebase em duas camadas (baseline + ampla) antes da entrevista
- Ler a feature alvo no PRD e usar Consumes/Provides/Core Scope/Full Scope/Capabilities/Experience/Error Handling/critérios de aceitação como contexto primário
- Pular perguntas da entrevista cujas respostas já estão no PRD, no codebase, ou em specs anteriores
- Aplicar o mapeamento PRD → SPEC de forma consistente em todas as features
- Preservar o estilo iterativo da entrevista: uma pergunta por vez, percorrendo a árvore de decisão, com uma resposta recomendada

**Nunca:**
- Colocar código real na spec (descrever apenas a estrutura)
- Colocar decisões de arquitetura no plan
- Incluir estimativas de tempo
- Criar fases de teste no documento plan
- Incluir metadados de ID de Feature/Data/Versão
- Incluir detalhes de implementação nos passos do plan (tipos de dados, colunas, métodos)
- Prosseguir sem um PRD — sempre exigir um e direcionar o usuário para `prd-writer` se ausente
- Repetir perguntas cujas respostas são observáveis no codebase ou já estão declaradas no PRD
- Restringir a exploração do codebase ao checklist do baseline — o baseline é um piso, não um teto

**Sempre (Batch Mode):**
- Validar a regra da mesma wave antes do dispatch; rejeitar batches cross-wave
- Apresentar um plano consolidado e aguardar confirmação explícita antes de disparar os sub-agentes
- Pular features cujo `spec.md` já exista, a menos que o usuário solicite explicitamente a regeneração
- Rodar Foundation features sequencialmente quando o codebase for greenfield ou Foundation parcial
- Aplicar a Auto-Accept Policy dentro de cada sub-agente em vez de rodar a entrevista interativa

**Nunca (Batch Mode):**
- Misturar features de waves diferentes no mesmo batch
- Disparar Foundation features em paralelo enquanto alguma Foundation ainda não estiver implementada
- Cancelar sub-agentes em execução porque outro sub-agente falhou
- Compartilhar uma única Descoberta de Padrões entre sub-agentes — cada um executa a sua própria

---

## Casos de Borda

**Precedência do Batch Mode:** No Batch Mode, qualquer caso de borda abaixo que instrua o sub-agente a "perguntar ao usuário", "confirmar com o usuário", ou "ir mais a fundo na entrevista" é sobreposto pela linha correspondente da Auto-Accept Policy (seção Batch Mode). Os sub-agentes nunca pausam para perguntar; os casos de borda em nível de orquestrador ("Múltiplos arquivos de PRD", "Referência de feature ambígua", avisos de dependência) são resolvidos uma única vez em B.1–B.3 antes do dispatch.

**Nenhum PRD encontrado:** Pare e instrua o usuário a gerar um primeiro com `prd-writer`. Não execute a skill sem um PRD.

**Feature não encontrada no PRD:** Liste as features disponíveis na Seção 8 do PRD e pergunte ao usuário qual era a pretendida.

**Referência de feature ambígua:** Se a entrada do usuário corresponder a múltiplas features (ex.: "upload" corresponde a F03 e F11), liste os candidatos e pergunte ao usuário para desambiguar.

**Múltiplos arquivos de PRD no projeto:** Pergunte ao usuário qual PRD usar.

**Dependência ainda não implementada:** Avise o usuário (ex.: "F08 depende de F07, que ainda não está implementada. Continuar mesmo assim?") e prossiga apenas se confirmado. A spec ainda pode ser gerada — a ordem de implementação é decisão do usuário.

**Codebase vazio/apenas com scaffolding (primeira feature):** Pule a Descoberta de Padrões e faça as perguntas transversais de stack diretamente no Passo 2. As features seguintes vão ler o codebase em vez disso.

**O PRD não tem blocos Core Scope / Full Scope para a feature:** Pule a pergunta de escopo; assuma o escopo completo da feature.

**O PRD só tem Core Scope (sem Full Scope additions):** Assuma escopo = Core; não pergunte.

**Descrição muito vaga:** Se a definição da feature no PRD for incomumente rasa e deixar muitas decisões abertas, vá mais a fundo na entrevista — não assuma defaults silenciosamente.

**Nenhum padrão de codebase encontrado (mas o codebase não está vazio):** Peça ao usuário para confirmar o uso das melhores práticas de mercado ou fornecer uma referência.

**Feature requer tecnologias novas não presentes no codebase:** Liste as novas dependências, peça ao usuário para confirmar, documente nas decisions.

**Múltiplos padrões conflitantes no codebase:** Apresente ambos, pergunte qual seguir, documente a escolha.

**Sanitizar o nome da feature para kebab-case:** deixe o nome em minúsculas, substitua espaços por hífens, remova caracteres fora de `[a-z0-9-]`. Exemplo: `F07. Background Video Processing Pipeline` → `F07-background-video-processing-pipeline`.

**Entrada de batch cross-wave:** Rejeite com uma mensagem apontando para a Seção 8 do PRD e explicando que as waves rodam sequencialmente para que o codebase acumule padrões entre elas. Não divida automaticamente em dois batches — o usuário deve rodar a wave anterior primeiro, implementá-la, e então rodar a próxima.

**Referência de wave desconhecida:** Liste as waves disponíveis na Seção 8 do PRD e pergunte ao usuário para esclarecer.

**Batch contém uma feature que já tem spec:** O plano consolidado a sinaliza como "já tem spec"; o default é pular. O usuário pode solicitar a regeneração explicitamente na resposta de confirmação.

**Batch contém uma feature cuja dependência externa não está implementada:** Marque a feature como "dependência faltante — vai abortar" no plano; gere as specs para as demais features e reporte a feature abortada no resultado final. Dependências satisfeitas por outra feature do mesmo batch não contam como faltantes.

**Batch com múltiplas Foundation features em um projeto greenfield:** As Foundations rodam sequencialmente na ordem em que aparecem na Seção 8 do PRD. O plano declara isso explicitamente ("Modo: sequencial (Foundation detectada)"). As features não-Foundation do mesmo batch ainda rodam em paralelo depois que as Foundations terminarem.

**Falha de sub-agente no batch:** Os demais sub-agentes continuam até a conclusão. O relatório final lista sucessos e falhas com os motivos. Features que falharem podem ser executadas novamente de forma individual ou como um batch menor.

**PRD sem subseção "Execution Waves" no modo batch:** Referências a wave (`wave N`) exigem essa subseção para serem expandidas em features. Rejeite com: "Referências a wave exigem uma subseção 'Execution Waves' na Seção 8 do PRD. Este PRD não possui uma. Use IDs de feature diretamente ou atualize o PRD." Não tente sintetizar waves.

**Usuário rejeita o plano consolidado (responde "não" no B.4):** Aborte de forma limpa. Nenhum sub-agente é disparado, nenhum arquivo é criado, nenhum estado parcial é deixado. O usuário reinvoca a skill com a entrada ajustada.