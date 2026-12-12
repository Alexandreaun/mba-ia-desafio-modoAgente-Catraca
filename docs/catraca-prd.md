# Catraca

## 1. Executive Summary

Catraca é uma plataforma de venda de ingressos para eventos pequenos — shows em bar, workshops e meetups — que conecta visitantes, participantes, organizadores e parceiros externos em um único fluxo de vendas e controle de acesso. O produto permite que qualquer pessoa descubra eventos publicados em uma vitrine pública, crie uma conta simples para comprar ingressos e acompanhe o status de cada compra; organizadores, com contas provisionadas via seed, criam, publicam, editam e cancelam seus próprios eventos, e contam com uma página de gestão por evento com painel de vendas e check-in na entrada.

O valor central do Catraca é unificar, em uma única lotação e um único painel, as vendas feitas pela vitrine própria e as vendas feitas por sistemas parceiros através de uma API autenticada por chave — evitando overselling e dando ao organizador uma visão completa e em tempo real de quantos ingressos foram confirmados, quantos estão pendentes, quantos já passaram pelo check-in e quanta receita o evento gerou, independentemente do canal de venda.

Em alto nível, o fluxo funciona assim: o organizador publica um evento com lotação e preço definidos; participantes compram pela vitrine informando um cartão simulado, e parceiros vendem pela API com o mesmo mecanismo de cartão simulado; cada compra ocupa uma vaga imediatamente e é confirmada ou recusada por um gateway de pagamento simulado conforme o final do número do cartão; no dia do evento, o organizador usa o código único de cada ingresso para liberar a entrada, com uma mensagem específica para cada situação possível.

## 2. Problem and Opportunity

**The Problem**

- **Eventos pequenos ficam de fora das grandes plataformas de ticketing**
  - Shows em bar, workshops e meetups têm volume baixo de ingressos e não justificam taxas e processos pensados para grandes eventos
  - Organizadores recorrem a planilhas, listas em grupos de mensagem ou cobrança na porta, sem controle de lotação em tempo real
  - Falta de um canal de venda digital reduz o alcance do evento a quem já conhece o organizador pessoalmente

- **Controle de entrada manual gera filas e fraude**
  - Conferência de lista em papel ou print de comprovante é lenta e sujeita a erro humano
  - Não há forma simples de impedir que o mesmo ingresso seja usado para entrar mais de uma vez
  - Organizador não sabe, em tempo real, quantas pessoas já chegaram ao evento

- **Vendas por canais externos ficam fora do controle do organizador**
  - Parceiros e revendedores que vendem por fora não compartilham dados de vendas com o organizador
  - Sem uma API padronizada, cada integração exige trabalho manual de reconciliação
  - Risco de vender mais ingressos do que a lotação permite quando múltiplos canais vendem ao mesmo tempo

- **Pagamentos recusados ou demorados geram confusão**
  - Participante não sabe se a compra foi concluída quando o pagamento demora a processar
  - Sem um status claro, organizador não sabe quais ingressos realmente valem para o dia do evento

**The Opportunity**

- Catraca oferece uma vitrine pública simples para eventos pequenos, sem fricção para o visitante descobrir e comprar — resolve a falta de canal digital de venda
- Uma página de gestão por evento, com check-in por código único e mensagens específicas para cada situação, resolve o controle manual de entrada na porta
- Uma API de parceiros com contrato fixo e autenticação por chave permite que canais externos vendam ingressos que contam automaticamente na mesma lotação e no mesmo painel do organizador — unificando os dois canais de venda e eliminando o risco de overselling entre eles
- Um status claro de ingresso (pendente, confirmado, recusado, cancelado, estornado), com simulação determinística do gateway de pagamento, dá visibilidade imediata e previsível do que aconteceu com cada compra, tanto para o participante quanto para o organizador

## 3. Target Audience

### Primary Users

**Participante**
- Chega primeiro como visitante anônimo navegando a vitrine, sem compromisso, e só cria conta quando decide comprar
- Quer saber rapidamente se sua compra foi confirmada e ter o código do ingresso em mãos para apresentar na entrada
- Compra ingressos esporadicamente, por isso valoriza um fluxo de cadastro e compra curto, sem etapas extras

**Organizador**
- Opera pequenos eventos recorrentes (shows em bar, workshops, meetups) e já recebe credenciais prontas, sem passar por cadastro ou aprovação
- Precisa de uma visão confiável e em tempo real da lotação e da receita do evento, somando vendas de todos os canais
- Está na porta do evento no momento do check-in e precisa de respostas rápidas e inequívocas sobre cada ingresso apresentado

**Parceiro (Integrador Técnico)**
- Representa um sistema externo de venda de ingressos que revende eventos do Catraca para sua própria base de clientes
- Não interage com telas — depende de um contrato de API fixo, estável e previsível, testável por linha de comando
- Precisa que sua venda conte exatamente como uma venda da vitrine para lotação, painel e check-in, sem tratamento especial

### Behavioral Profile

Nenhum dos três perfis tolera ambiguidade de estado: todos precisam saber, em poucos segundos ou segundos a mais no caso do gateway, se uma ação (compra, publicação, check-in) foi bem-sucedida, e todos dependem de que a lotação do evento nunca seja violada, mesmo com múltiplas ações simultâneas.

## 4. Objectives

**Product Objectives**

1. **Viabilizar** a venda de ingressos em dois canais simultâneos (vitrine própria e API de parceiros) sem duplicar ou perder nenhuma venda
2. **Garantir** a integridade da lotação de cada evento mesmo sob compras simultâneas pelos dois canais
3. **Oferecer** um controle de entrada confiável e inequívoco para o organizador no dia do evento
4. **Dar visibilidade** financeira e operacional em tempo real sobre cada evento, somando os dois canais de venda
5. **Simplificar** o acesso de cada perfil ao produto, sem etapas de cadastro ou aprovação desnecessárias

**Success Metrics**

- Para o objetivo 1: 100% das compras (vitrine e API) resultam em exatamente um ingresso com status rastreável, auditável pelo painel do evento
- Para o objetivo 2: em testes de concorrência (ex.: 30 compras simultâneas em evento com lotação 5), o número de ingressos pendentes + confirmados nunca excede a lotação — 0 casos de overselling
- Para o objetivo 3: o check-in retorna a mensagem correta para as 5 situações definidas em 100% dos casos testados, e nenhum código validado com sucesso libera entrada uma segunda vez
- Para o objetivo 4: os 6 números do painel do evento (confirmados, pendentes, check-ins, vagas disponíveis, receita, estornados) refletem corretamente o estado real dos ingressos a qualquer momento da conferência
- Para o objetivo 5: participante conclui cadastro com 3 campos (nome, e-mail, senha) e compra com 1 campo (número do cartão); organizador acessa sua área apenas com credenciais da seed, sem fluxo de aprovação manual

## 5. User Stories

### F01. Autenticação e Contas
- Como visitante, quero me cadastrar informando nome, e-mail e senha para me tornar participante e poder comprar ingressos
- Como participante, quero fazer login com e-mail e senha para acessar minha conta
- Como participante, quero fazer logout para encerrar minha sessão em um dispositivo compartilhado
- Como organizador, quero fazer login com as credenciais fornecidas na seed para acessar minha área de gestão
- Como sistema, quero impedir cadastro com e-mail já existente para manter cada conta de participante única

### F02. Gestão de Eventos pelo Organizador
- Como organizador, quero criar um evento informando nome, data/hora, local, lotação e preço para divulgá-lo
- Como organizador, quero publicar um evento em rascunho para que ele apareça na vitrine e na API
- Como organizador, quero editar um evento publicado para corrigir informações, respeitando as regras de lotação
- Como organizador, quero cancelar um evento publicado para interromper vendas quando ele não vai mais ocorrer
- Como organizador, quero acessar a página de gestão de cada evento por um endereço próprio, onde edito, publico, cancelo, faço check-in e vejo o painel
- Como organizador, quero que o sistema rejeite datas no passado ao criar ou editar um evento para evitar eventos inválidos
- Como sistema, quero impedir que um organizador veja ou opere eventos de outro organizador, mesmo pelo endereço direto, para proteger os dados de cada organizador

### F03. Vitrine de Eventos
- Como visitante, quero ver a lista de eventos publicados e não cancelados para descobrir o que está disponível
- Como visitante, quero ver os detalhes de um evento (nome, data/hora, local, preço, vagas disponíveis) para decidir se vou comprar
- Como visitante, quero ser direcionado ao cadastro/login ao tentar comprar um ingresso sem estar autenticado
- Como visitante, quero ver que um evento está esgotado quando não há mais vagas disponíveis

### F04. Motor de Compra e Pagamento Simulado
- Como sistema, quero criar um ingresso como pendente imediatamente ao receber uma compra, sem esperar o gateway, para responder rapidamente a vitrine e a API
- Como sistema, quero ocupar uma vaga no momento da criação do ingresso pendente para impedir overselling em compras simultâneas
- Como sistema, quero simular a resposta do gateway de pagamento conforme o final do número do cartão para permitir testes determinísticos
- Como sistema, quero confirmar o ingresso quando o gateway aprovar e liberar a vaga quando recusar, para manter a lotação correta
- Como sistema, quero rejeitar números de cartão que não tenham 16 dígitos antes de criar qualquer ingresso, para evitar registros inválidos

### F05. Compra de Ingressos na Vitrine
- Como participante, quero informar o número do cartão e confirmar a compra de um ingresso para um evento para garantir minha presença
- Como participante, quero ver que minha compra foi registrada como pendente imediatamente após confirmar, sem precisar esperar na mesma tela
- Como participante, quero ser impedido de comprar quando o evento estiver esgotado para não ser cobrado por algo que não existe
- Como sistema, quero vincular o ingresso criado à conta do participante que fez a compra, para que apareça em "Meus ingressos"

### F06. Meus Ingressos
- Como participante, quero ver a lista de ingressos que comprei, com evento, status e código, para acompanhar minhas compras
- Como participante, quero ver o status atualizado do meu ingresso (pendente, confirmado, recusado, cancelado, estornado) para saber se minha presença está garantida
- Como participante, quero ver o código do meu ingresso para apresentá-lo no check-in do evento

### F07. API de Parceiros
- Como parceiro, quero listar os eventos publicados e disponíveis via API para oferecê-los aos meus próprios clientes
- Como parceiro, quero criar uma compra de ingresso informando o e-mail do comprador e o número do cartão para vender ingressos pelo meu canal
- Como parceiro, quero consultar o status de um ingresso pelo seu identificador para saber se a compra foi confirmada
- Como sistema, quero rejeitar qualquer chamada à API de parceiros sem uma chave válida, para proteger o acesso à venda de ingressos

### F08. Check-in de Ingressos
- Como organizador, quero informar o código de um ingresso na página de gestão do evento para liberar a entrada do portador
- Como organizador, quero ver uma mensagem específica para cada situação do ingresso (inválido, evento cancelado, não confirmado, já utilizado, liberado) para saber exatamente como agir na portaria
- Como sistema, quero impedir que o mesmo código seja usado para check-in mais de uma vez, para evitar entradas duplicadas

### F09. Painel de Gestão do Evento
- Como organizador, quero ver, na página de gestão do evento, os números de confirmados, pendentes, check-ins, vagas disponíveis, receita e estornados, para acompanhar o desempenho do meu evento
- Como organizador, quero que os números do painel somem corretamente as vendas feitas na vitrine e pela API de parceiros, para ter uma visão completa do evento

## 6. Functionalities

### F01. Autenticação e Contas

**Capabilities:**
- Cadastro de participante: nome (texto livre, obrigatório), e-mail (formato válido, único na plataforma), senha (mínimo 8 caracteres)
- Login de participante: e-mail + senha
- Login de organizador: e-mail + senha, apenas com contas pré-criadas via seed, sem tela de cadastro disponível para esse perfil
- Logout invalida a sessão atual
- A seed cria 2 organizadores e 1 participante e pode ser executada novamente sem erro (idempotente); credenciais e a chave de parceiro ficam documentadas no README

**Experience:**
- Tela de cadastro com campos nome/e-mail/senha; ao enviar, a conta é criada e a sessão é iniciada automaticamente (login implícito)
- Tela de login com e-mail/senha, com mensagem genérica de erro em caso de credenciais inválidas
- Participante e organizador usam áreas distintas da aplicação após o login (vitrine/minha conta vs. área de organizador)
- Logout redireciona para a vitrine pública

**Error Handling:**
- E-mail já cadastrado → "Este e-mail já está em uso"
- Credenciais inválidas no login → mensagem genérica "E-mail ou senha inválidos" (sem revelar se o e-mail existe)
- Senha menor que 8 caracteres no cadastro → "A senha deve ter no mínimo 8 caracteres"
- Tentativa de acessar área autenticada sem sessão válida → redireciona para login

### F02. Gestão de Eventos pelo Organizador

**Provides:**
- Dados do evento (id, nome, data/hora de início, local, lotação, preço vigente, status: rascunho/publicado/cancelado) (used by F03, F04, F07, F08, F09)

**Capabilities:**
- Campos do evento: nome (texto, obrigatório), data/hora de início (obrigatória, deve estar no futuro na criação e em qualquer edição), local (texto, obrigatório), lotação (inteiro ≥ 1), preço (em reais, > 0)
- Evento nasce como rascunho; somente evento publicado e não cancelado aparece na vitrine e na listagem da API e aceita compras
- Publicar transiciona rascunho → publicado
- Editar evento publicado é permitido, exceto: a lotação não pode ser reduzida abaixo das vagas ocupadas atuais (pendentes + confirmados); aumentar a lotação é sempre aceito
- Alterar o preço de um evento publicado vale apenas para compras feitas após a alteração; compras anteriores mantêm o preço vigente no momento em que foram feitas
- Cancelar um evento publicado é uma ação irreversível: o evento sai da vitrine e da API, não vende mais, e não pode ser editado nem republicado
- Cada evento tem uma página de gestão própria, com endereço (URL) exclusivo, onde o organizador edita, publica, cancela, faz check-in e vê o painel
- Cada organizador só vê e opera os eventos que ele mesmo criou, inclusive ao acessar diretamente o endereço de gestão de um evento de outro organizador

**Experience:**
- Lista de "meus eventos" na área do organizador, com nome, status e data
- Formulário de criação/edição com validação dos campos (data futura, lotação ≥ 1, preço > 0)
- Ações de edição e publicação somem após o evento ser cancelado, restando apenas a visualização
- Botão de cancelar pede confirmação explícita, destacando que a ação é irreversível
- Acesso de um organizador à página de gestão de um evento de outro organizador resulta em página "não encontrado", sem revelar que o evento existe

**Error Handling:**
- Data de início no passado (criação ou edição) → "A data do evento deve estar no futuro"
- Lotação menor que 1 → "A lotação deve ser de pelo menos 1"
- Preço menor ou igual a zero → "O preço deve ser maior que zero"
- Reduzir a lotação abaixo das vagas já ocupadas → "A lotação não pode ser menor que as vagas já ocupadas"
- Tentativa de editar ou republicar evento cancelado → ação bloqueada com "Evento cancelado não pode ser editado"
- Acesso de organizador a evento de outro organizador → página não encontrada

### F03. Vitrine de Eventos

**Consumes:**
- F02: dados descritivos do evento publicado (nome, data/hora de início, local, preço)
- F04: vagas disponíveis do evento, para exibir "Ingressos esgotados"

**Provides:**
- Evento selecionado para iniciar a compra (eventId, preço vigente, vagas disponíveis exibidas) (used by F05)

**Capabilities:**
- Lista somente eventos com status publicado e não cancelado
- Ordenação por data de início mais próxima primeiro
- Página de detalhe do evento exibe nome, data/hora, local, preço e vagas disponíveis
- Evento sem vagas disponíveis exibe o rótulo "Ingressos esgotados" no lugar do botão de compra

**Experience:**
- Vitrine acessível sem login, como página inicial pública
- Clicar em um evento abre sua página de detalhe
- Botão "Comprar" para visitante leva ao cadastro/login antes de iniciar a compra; para participante já autenticado, leva direto ao fluxo de compra (F05)

### F04. Motor de Compra e Pagamento Simulado

**Consumes:**
- F02: preço vigente, lotação e status do evento, necessários para validar disponibilidade e capturar o preço no momento da compra

**Provides:**
- Registro do ingresso (ticketId, código único, eventId, status [pendente/confirmado/recusado/cancelado/estornado], checkedIn, canal de origem [vitrine/api], e-mail do comprador, preço pago) (used by F05, F06, F07, F08, F09)
- Contagem de vagas ocupadas e disponíveis do evento, recalculada a cada ingresso criado ou atualizado (used by F03, F09)

**Capabilities:**
- Cada compra gera exatamente um ingresso
- A vaga é ocupada no instante da criação do ingresso pendente, antes da resposta do gateway
- Vagas ocupadas = ingressos pendentes + confirmados; vagas disponíveis = lotação − vagas ocupadas; evento cancelado tem 0 vagas disponíveis
- Sem vaga disponível, a compra é recusada antes de criar qualquer ingresso: a vitrine exibe "Ingressos esgotados"; a API responde 409 com `{"error":"sold_out"}`
- Vagas ocupadas nunca excedem a lotação, mesmo sob compras simultâneas (concorrência segura)
- O número do cartão deve ter exatamente 16 dígitos numéricos; fora disso, a compra é rejeitada antes de criar o ingresso
- Simulação do gateway por final do número do cartão:
  - Final 0001: aprovado, resposta em 2 a 5 segundos
  - Final 0002: recusado, resposta em 2 a 5 segundos
  - Final 0003: aprovado, resposta em 30 a 40 segundos
  - Final 0004: recusado, resposta em 30 a 40 segundos
  - Qualquer outro final: recusado, resposta em 2 a 5 segundos
- Aprovação → ingresso confirmado; recusa → ingresso recusado e vaga liberada
- O preço pago no ingresso é o preço vigente do evento no momento exato da compra; mudanças posteriores de preço não afetam ingressos já criados
- Compra em evento cancelado é rejeitada: a vitrine impede o acesso à compra; a API responde 404 com `{"error":"event_not_available"}`
- Ao cancelar o evento, em até 10 segundos os ingressos confirmados passam a estornados e os pendentes a cancelados; uma resposta do gateway que chegue depois não altera mais nenhum desses status

**Experience:**
- A resposta à criação da compra é imediata, sem aguardar o gateway: a vitrine confirma o registro da compra como pendente; a API responde 202 com `{ticketId, code, status:"pending"}`

**Error Handling:**
- Cartão com formato inválido (não numérico ou diferente de 16 dígitos) → compra rejeitada antes de criar ingresso, com "Número de cartão inválido" (vitrine); nenhum registro é criado
- Evento sem vagas disponíveis → "Ingressos esgotados" (vitrine) / 409 `sold_out` (API)
- Evento cancelado → compra bloqueada (vitrine) / 404 `event_not_available` (API)
- 30 compras simultâneas em evento com lotação 5 → exatamente 5 ingressos pendentes criados e 25 rejeitados por esgotamento, sem exceder a lotação

### F05. Compra de Ingressos na Vitrine

**Consumes:**
- F03: evento selecionado (eventId, preço vigente, vagas disponíveis exibidas)
- F04: ingresso criado pelo motor de compra (ticketId, código, status pendente inicial)

**Provides:**
- Ingresso vinculado à conta do participante que realizou a compra (used by F06)

**Capabilities:**
- Compra exige participante autenticado
- Campo único de número de cartão (16 dígitos) no formulário de compra
- A confirmação da compra retorna imediatamente o ingresso como pendente; o participante pode navegar livremente enquanto aguarda a resposta do gateway
- A atualização do status (confirmado/recusado) é refletida em "Meus ingressos" (F06) tão logo o gateway responda, sem exigir ação do participante

**Experience:**
- Botão "Comprar" no detalhe do evento abre um formulário com o número do cartão
- Ao confirmar, a tela exibe a mensagem de compra registrada como pendente e orienta o participante a acompanhar o status em "Meus ingressos"
- O participante pode seguir para "Meus ingressos", onde o status do ingresso atualiza automaticamente quando o gateway responder

**Error Handling:**
- Evento esgotado entre a visualização e a confirmação → "Ingressos esgotados", compra não é criada
- Cartão inválido (formato) → "Número de cartão inválido", compra não é criada
- Tentativa de comprar sem estar logado → redirecionado para login/cadastro antes de poder confirmar

### F06. Meus Ingressos

**Consumes:**
- F04: status atual e código do ingresso
- F05: vínculo do ingresso com a conta do participante

**Capabilities:**
- Lista todos os ingressos comprados pelo participante autenticado, dos eventos em que comprou pela vitrine
- Cada item exibe: nome do evento, status atual (rótulo amigável) e código do ingresso
- Status exibido como rótulo em português: Pendente, Confirmado, Recusado, Cancelado, Estornado

**Experience:**
- Página acessível a partir do menu da conta do participante
- Lista ordenada pela data do evento, mais próximo primeiro
- Status "Pendente" exibe indicação de que a confirmação pode levar até 40 segundos

### F07. API de Parceiros

**Consumes:**
- F02: lista de eventos publicados (id, nome, data/hora de início, preço, lotação)
- F04: motor de compra (criação de ingresso pendente, consulta de status e checkedIn)

**Capabilities:**
- Toda rota exige o cabeçalho `X-Api-Key` com a chave de parceiro documentada no README; chave ausente ou inválida → 401 com `{"error":"unauthorized"}`
- `GET /api/partner/events` → 200 com a lista de eventos publicados e não cancelados: `[{id, name, startsAt, priceCents, availableSeats}]`
- `POST /api/partner/events/{eventId}/purchases` com `{buyerEmail, cardNumber}` → 202 com `{ticketId, code, status:"pending"}`; segue as mesmas regras de disponibilidade e simulação de gateway do F04
- `GET /api/partner/tickets/{ticketId}` → 200 com `{ticketId, code, eventId, status, checkedIn}`; ticket inexistente → 404 com `{"error":"ticket_not_found"}`
- Ingressos vendidos pela API não ficam vinculados a nenhuma conta de participante, mas contam normalmente para lotação, painel, check-in e cancelamento
- Os IDs retornados são strings, no formato definido pela implementação

**Experience:**
- O contrato da API é fixo; as respostas seguem exatamente os formatos acima para permitir testes automatizados via linha de comando

**Error Handling:**
- Chave ausente ou inválida em qualquer rota → 401 `{"error":"unauthorized"}`
- Compra em evento sem vaga → 409 `{"error":"sold_out"}`
- Compra em evento cancelado, inexistente ou não publicado → 404 `{"error":"event_not_available"}`
- Consulta de ticket inexistente → 404 `{"error":"ticket_not_found"}`
- Número de cartão com formato inválido (diferente de 16 dígitos) → compra rejeitada antes de criar o ingresso

### F08. Check-in de Ingressos

**Consumes:**
- F02: evento, organizador responsável e status (publicado/cancelado), para escopo e validação
- F04: status e checkedIn do ingresso localizado pelo código

**Provides:**
- Atualização do campo checkedIn do ingresso (used by F09)

**Capabilities:**
- Check-in realizado na página de gestão do evento, pelo organizador responsável por ele
- Organizador informa o código do ingresso; o sistema localiza o ingresso por esse código dentro do evento
- A avaliação segue a ordem de prioridade abaixo; a primeira condição verdadeira define a mensagem exibida:
  1. Código não existe ou pertence a outro evento → "Ingresso inválido para este evento"
  2. Evento está cancelado → "Evento cancelado"
  3. Ingresso não está confirmado → "Ingresso não confirmado"
  4. Ingresso já passou pelo check-in → "Ingresso já utilizado"
  5. Nenhuma das anteriores → "Entrada liberada", e o ingresso é marcado como utilizado (checkedIn)
- Em evento cancelado, a mensagem "Evento cancelado" pode aparecer no lugar do próprio campo de check-in; se o campo continuar disponível, vale a lista acima
- Repetir o check-in de um código já utilizado sempre resulta em "Ingresso já utilizado", nunca duplica a entrada

**Experience:**
- Campo de texto para o código do ingresso na página de gestão do evento, com botão de validar
- Mensagem de resultado exibida imediatamente após o envio do código, com o texto exato de cada situação

**Error Handling:**
- Código inexistente ou de outro evento → "Ingresso inválido para este evento"
- Evento cancelado → "Evento cancelado"
- Ingresso pendente, recusado, cancelado ou estornado (não confirmado) → "Ingresso não confirmado"
- Ingresso confirmado já utilizado → "Ingresso já utilizado"

### F09. Painel de Gestão do Evento

**Consumes:**
- F02: lotação e identificação do evento
- F04: registro de ingressos por status e preço pago; vagas ocupadas e disponíveis
- F08: campo checkedIn atualizado por ingresso

**Capabilities:**
- Painel exibido na página de gestão do evento, somando vendas da vitrine e da API, com os números:
  - Confirmados: ingressos confirmados, inclusive os que já passaram pelo check-in
  - Pendentes: ingressos pendentes
  - Check-ins: ingressos confirmados que já passaram pelo check-in
  - Vagas disponíveis: lotação menos vagas ocupadas (pendentes + confirmados); 0 se o evento estiver cancelado
  - Receita: soma do preço pago de cada ingresso confirmado, usando o preço vigente no momento de cada compra
  - Estornados: ingressos estornados
- Cada número do painel corresponde exatamente ao estado atual dos ingressos do evento

**Experience:**
- Painel exibido em destaque na página de gestão do evento, com os 6 números lado a lado

## 7. Out of Scope

**Pagamento**
- Integração real com gateway de pagamento (Stripe, Mercado Pago, etc.) — apenas simulação determinística por final do número do cartão
- Reembolso financeiro real (devolução bancária); "estornado" é apenas uma mudança de status no sistema
- Outras formas de pagamento (Pix, boleto) — apenas número de cartão

**Ingressos e Compras**
- Múltiplos tipos ou lotes de ingresso por evento (ex.: inteira/meia, pista/camarote)
- Compra de mais de um ingresso por transação
- Cancelamento ou reembolso de ingresso individual solicitado pelo próprio participante
- Transferência de ingresso entre contas de participantes

**Contas e Acesso**
- Autocadastro de organizador pelo produto — contas vêm exclusivamente da seed
- Confirmação de e-mail e recuperação/redefinição de senha
- Múltiplos parceiros com chaves de API individuais — apenas uma chave fixa via seed
- Autenticação multifator ou login social

**Comunicação**
- Notificações por e-mail, SMS ou push (confirmação de compra, cancelamento de evento, etc.)

**Painel e Relatórios**
- Gráficos, exportação de dados ou relatórios analíticos além dos seis números definidos no painel
- Histórico de eventos passados ou comparativos entre eventos

**Vitrine**
- Busca textual, filtros por categoria/local ou geolocalização na vitrine
- Avaliações, comentários ou compartilhamento social de eventos

## 8. Dependency Graph

| # | Feature | Priority | Dependencies |
|---|---------|----------|--------------|
| F01 | Autenticação e Contas | 1 | None |
| F02 | Gestão de Eventos pelo Organizador | 1 | F01 |
| F04 | Motor de Compra e Pagamento Simulado | 1 | F02 |
| F03 | Vitrine de Eventos | 1 | F02, F04 |
| F07 | API de Parceiros | 1 | F02, F04 |
| F08 | Check-in de Ingressos | 1 | F01, F02, F04 |
| F05 | Compra de Ingressos na Vitrine | 1 | F01, F03, F04 |
| F09 | Painel de Gestão do Evento | 1 | F01, F02, F04, F08 |
| F06 | Meus Ingressos | 1 | F01, F04, F05 |

### Foundation Features
These features set up shared project infrastructure. In a greenfield project they must be implemented sequentially before or alongside any feature that depends on them:
- **F01 Autenticação e Contas** — scaffolds the base app (framework scaffolding, layout, routing) and the shared auth/session layer used implicitly by every authenticated area of the product

### Execution Waves
Features within the same wave can be built in parallel. A wave starts only after every feature in earlier waves is complete.

**Note:** Foundation features (see "Foundation Features" above) cannot run in parallel in a greenfield project even if they appear together in a wave — they share scaffolding files and must be implemented sequentially until the base is in place.

- **Wave 1**: F01
- **Wave 2**: F02
- **Wave 3**: F04
- **Wave 4**: F03, F07, F08
- **Wave 5**: F05, F09
- **Wave 6**: F06

### Priority levels
- **1** = Essential — product does not work without it
- **2** = Important — significant value addition
- **3** = Desirable — incremental improvement

```mermaid
graph TD
  F01[Auth] --> F02[Eventos]
  F02 --> F04[Compra]
  F02 --> F03[Vitrine]
  F04 --> F03
  F02 --> F07[API Parceiros]
  F04 --> F07
  F01 --> F08[Check-in]
  F02 --> F08
  F04 --> F08
  F01 --> F05[Checkout]
  F03 --> F05
  F04 --> F05
  F01 --> F09[Painel]
  F02 --> F09
  F04 --> F09
  F08 --> F09
  F01 --> F06[Meus Ingressos]
  F04 --> F06
  F05 --> F06
```

## 9. Acceptance Criteria

### F01. Autenticação e Contas
- [ ] Participante consegue se cadastrar com nome, e-mail válido e senha de ao menos 8 caracteres
- [ ] Cadastro com e-mail já existente é rejeitado com mensagem de e-mail em uso
- [ ] Participante cadastrado consegue fazer login com e-mail e senha corretos
- [ ] Login com credenciais incorretas falha com mensagem genérica, sem indicar se o e-mail existe
- [ ] Organizador consegue fazer login apenas com credenciais criadas pela seed, sem tela de autocadastro disponível para esse perfil
- [ ] Logout encerra a sessão e impede acesso a páginas autenticadas até novo login
- [ ] A seed pode ser executada novamente sem erro, mantendo 2 organizadores e 1 participante

### F02. Gestão de Eventos pelo Organizador
- [ ] Organizador cria evento informando nome, data/hora futura, local, lotação ≥ 1 e preço > 0
- [ ] Evento recém-criado nasce com status rascunho e não aparece na vitrine nem na API
- [ ] Publicar um evento rascunho faz com que ele passe a aparecer na vitrine e na listagem da API
- [ ] Criar ou editar evento com data no passado é rejeitado
- [ ] Reduzir a lotação abaixo das vagas ocupadas é rejeitado; aumentar a lotação é aceito
- [ ] Alterar o preço de um evento publicado não altera o preço pago por compras já realizadas
- [ ] Cancelar um evento publicado o remove da vitrine e da API e impede novas compras, edição e republicação
- [ ] Organizador não consegue visualizar ou operar evento de outro organizador, mesmo acessando a URL de gestão diretamente
- [ ] Cada evento possui uma página de gestão própria com edição, publicação, cancelamento, check-in e painel

### F03. Vitrine de Eventos
- [ ] Vitrine lista apenas eventos publicados e não cancelados
- [ ] Evento rascunho ou cancelado não aparece na vitrine
- [ ] Página de detalhe do evento mostra nome, data/hora, local, preço e vagas disponíveis
- [ ] Evento sem vagas disponíveis exibe "Ingressos esgotados" no lugar da opção de compra
- [ ] Visitante sem login é direcionado ao cadastro/login ao tentar comprar

### F04. Motor de Compra e Pagamento Simulado
- [ ] Compra cria ingresso pendente imediatamente, sem aguardar a resposta do gateway
- [ ] A vaga é ocupada no momento da criação do ingresso pendente
- [ ] Cartão terminado em 0001 resulta em ingresso confirmado em até 5 segundos
- [ ] Cartão terminado em 0002 resulta em ingresso recusado em até 5 segundos, com liberação da vaga
- [ ] Cartão terminado em 0003 resulta em ingresso confirmado entre 30 e 40 segundos
- [ ] Cartão terminado em 0004 resulta em ingresso recusado entre 30 e 40 segundos, com liberação da vaga
- [ ] Qualquer outro final de cartão resulta em ingresso recusado em até 5 segundos
- [ ] Número de cartão com formato diferente de 16 dígitos numéricos é rejeitado antes de criar qualquer ingresso
- [ ] Em evento com lotação 5, 30 compras simultâneas resultam em exatamente 5 ingressos pendentes criados e 25 rejeitados por esgotamento
- [ ] O preço pago no ingresso corresponde ao preço vigente do evento no momento exato da compra
- [ ] O cancelamento do evento muda ingressos confirmados para estornados e pendentes para cancelados em até 10 segundos, e respostas tardias do gateway não alteram esse status depois

### F05. Compra de Ingressos na Vitrine
- [ ] Participante autenticado compra um ingresso informando um número de cartão de 16 dígitos
- [ ] A confirmação da compra retorna o ingresso como pendente, sem bloquear a navegação do participante
- [ ] Tentativa de compra em evento esgotado é bloqueada com "Ingressos esgotados"
- [ ] Participante não autenticado é impedido de concluir a compra sem antes fazer login/cadastro

### F06. Meus Ingressos
- [ ] "Meus ingressos" lista todos os ingressos comprados pelo participante, com evento, status (rótulo) e código
- [ ] O status exibido muda automaticamente de pendente para confirmado/recusado quando o gateway responde, sem ação manual do participante
- [ ] Ingressos comprados via API de parceiros não aparecem em "Meus ingressos" de nenhuma conta

### F07. API de Parceiros
- [ ] Chamada a qualquer rota da API sem `X-Api-Key` ou com chave inválida responde 401 `{"error":"unauthorized"}`
- [ ] `GET /api/partner/events` retorna apenas eventos publicados e não cancelados, no formato `{id, name, startsAt, priceCents, availableSeats}`
- [ ] `POST .../purchases` com cartão terminado em 0001 retorna 202 `{ticketId, code, status:"pending"}` e confirma em até 5 segundos
- [ ] `POST .../purchases` em evento sem vaga retorna 409 `{"error":"sold_out"}`
- [ ] `POST .../purchases` em evento cancelado ou não disponível retorna 404 `{"error":"event_not_available"}`
- [ ] `GET /api/partner/tickets/{ticketId}` retorna `{ticketId, code, eventId, status, checkedIn}` para ingresso existente
- [ ] `GET /api/partner/tickets/{ticketId}` retorna 404 `{"error":"ticket_not_found"}` para ingresso inexistente

### F08. Check-in de Ingressos
- [ ] Informar código inexistente ou de outro evento exibe "Ingresso inválido para este evento"
- [ ] Informar código de ingresso de evento cancelado exibe "Evento cancelado"
- [ ] Informar código de ingresso pendente, recusado, cancelado ou estornado exibe "Ingresso não confirmado"
- [ ] Informar código de ingresso confirmado já utilizado exibe "Ingresso já utilizado"
- [ ] Informar código de ingresso confirmado e não utilizado exibe "Entrada liberada" e marca o ingresso como utilizado
- [ ] Repetir o check-in do mesmo código após sucesso sempre resulta em "Ingresso já utilizado"

### F09. Painel de Gestão do Evento
- [ ] Painel exibe Confirmados, Pendentes, Check-ins, Vagas disponíveis, Receita e Estornados para o evento
- [ ] Cada número do painel soma corretamente ingressos vindos da vitrine e da API
- [ ] Receita soma o preço pago (preço vigente no momento de cada compra) apenas dos ingressos confirmados
- [ ] Vagas disponíveis exibidas no painel correspondem exatamente à fórmula lotação menos vagas ocupadas
- [ ] Evento cancelado exibe 0 vagas disponíveis no painel

### Cross-Feature Integration
- [ ] Dados do evento publicado pelo organizador (F02) aparecem corretamente na vitrine (F03), no painel (F09), na API de parceiros (F07) e no check-in (F08)
- [ ] Vagas disponíveis calculadas pelo motor de compra (F04) refletem corretamente o rótulo "Ingressos esgotados" na vitrine (F03)
- [ ] Ingresso criado pelo motor de compra (F04) a partir de uma compra na vitrine (F05) aparece corretamente em "Meus ingressos" (F06), vinculado à conta do participante
- [ ] Ingresso criado pelo motor de compra (F04) a partir da API de parceiros (F07) é validado corretamente no check-in (F08) e contabilizado no painel (F09), mesmo sem vínculo a conta de participante
- [ ] A atualização do campo checkedIn feita no check-in (F08) reflete corretamente no número de "Check-ins" do painel (F09)
- [ ] Lotação e preço vigente definidos na gestão do evento (F02) são usados corretamente pelo motor de compra (F04) para validar disponibilidade e capturar o preço pago
