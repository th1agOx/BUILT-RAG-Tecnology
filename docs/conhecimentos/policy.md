---
title: "Policy: o que é, onde decide e como avaliar"
status: aprovado pelo owner em 2026-12-16 (seções 6 e 11); limites e lista de ações seguem pendentes
updated_at: 2026-12-16
sources: "Especificação Técnica de Produto v0.1, ADR-0001 a ADR-0004, Built Knowledge Model V1, sprint US-01"
---

# Policy: o que é, onde decide e como avaliar

Este documento existe para a equipe falar de `policy` com uma só linguagem. Ele parte do levantamento do owner de 16/12/2026, corrige o que não bate com a arquitetura aprovada e acrescenta o que faltava. A seção 8 mostra cada ponto do levantamento e o ajuste feito.

Marcações: **DECIDIDO** (já aprovado em outro documento), **PROPOSTO** (vale depois da aprovação do owner), **PENDENTE** (falta decisão).

## 1. A definição em uma frase

> A `policy` responde, sempre do mesmo jeito, a uma pergunta: **este ator pode fazer esta ação, sobre este recurso, deste cliente, agora?** E devolve sim ou não, com o motivo.

Ela **decide**. Ela não busca, não guarda, não executa e não mede. Quem busca, guarda, executa e mede são outros contextos, que perguntam à `policy` antes de agir.

Uma comparação: a `policy` é o juiz, não a polícia. Ela diz o que é permitido. Quem faz cumprir é quem chama: o servidor MCP, o orquestrador, a API e a pipe.

## 2. O que a policy é e o que ela não é

| A policy **decide** | Quem **faz** (não é a policy) |
|---|---|
| Quais documentos um ator pode ver (o filtro de busca) | `knowledge` grava os documentos e dá a eles visibilidade e escopo na ingestão |
| Se um ator pode executar uma ação (criar usuário, aprovar PR, aprovar produção) | O contexto de cadastros (EP-01) guarda usuários, clientes e identidades |
| Se uma execução pode continuar dentro dos limites (janela de contexto, orçamento, ritmo) | A telemetria (EP-09) mede tokens e custo; a configuração guarda os valores dos limites |
| Se uma identidade de agente pode chamar uma ferramenta, para qual cliente | O servidor MCP executa a ferramenta |
| Quem pode aprovar cada portão, sem que o autor aprove o próprio trabalho | A esteira pausa e retoma; a trilha registra a aprovação |
| Quem pode aprovar um deploy em produção de um cliente | A pipe faz o deploy; a proteção de ambiente do GitHub impõe a aprovação |

**A policy nunca:** cadastra usuário ou cliente, gera `client_id`, define a visibilidade de um documento, escolhe a coleção do banco vetorial, provisiona infraestrutura, mede custo, gerencia personas, grava a trilha de auditoria nem fala com Qdrant, banco, LLM ou rede. Tudo isso tem dono próprio.

## 3. Como uma decisão funciona

### 3.1 Entradas e saída

```
Ator (Principal)   +   Ação   +   Recurso   +   Contexto
        │                                          │
        └──────────────► policy ◄──────────────────┘
                           │
            AccessDecision (permitido ou negado, com o motivo)
            ou AccessFilter (o que pode ser visto, como dados simples)
```

| Entrada | O que carrega | De onde vem |
|---|---|---|
| **Ator** (`Principal`) | Tipo (pessoa, agente ou anônimo), papel (`Role`), cliente do ator ou clientes atribuídos, `run_id` quando for agente | Da identidade autenticada. **Nunca** do texto, de um campo do navegador ou de um argumento escolhido pelo modelo |
| **Ação** | O que se quer fazer: ler documentos, criar usuário, aprovar especificação, chamar ferramenta, continuar execução | De quem chama |
| **Recurso** | Sobre o quê: as etiquetas de acesso de um documento (`AccessTags`), um projeto, um cliente, uma ferramenta | Dos dados, já gravados por quem é dono deles |
| **Contexto** | Números do momento: tokens já usados, custo já gasto, limites configurados | Da telemetria e da configuração, passados como parâmetro |

### 3.2 Duas formas de resposta

- **Decisão pontual** (`AccessDecision`): para uma ação ou um item. Exemplo: “o Revisor pode aprovar este PR?” ou “este chunk pode entrar no prompt?”.
- **Filtro** (`AccessFilter`): para uma busca. A busca não pode trazer tudo e depois checar item por item, porque o dado proibido já teria saído do banco. O filtro vai junto com a consulta.

As duas usam **a mesma regra** (DECIDIDO, sprint US-01, D5). A busca e o gate nunca discordam.

## 4. Princípios

1. **Negar por padrão.** Valor ausente, desconhecido ou inválido significa negado (AGENTS.md, regra 9).
2. **O cliente vem da identidade.** O tenant nunca vem de argumento, texto ou payload (regra 14).
3. **Um lugar só.** Nenhum `if profile == ...` fora da `policy` (regra 9).
4. **Pura e determinística.** Mesma entrada, mesma resposta. Sem relógio escondido, sem rede, sem banco. O que ela precisa saber chega como parâmetro.
5. **Explicável.** Toda negação tem um código de motivo (`STATUS`, `VISIBILITY`, `SCOPE`, `DOC_TYPE`, e os novos das seções 6 e 7). Nunca texto livre com dados.
6. **Defesa em camadas.** O filtro protege a busca, o gate confere de novo antes do prompt e o linter confere a saída. Um erro numa camada não vaza sozinho.
7. **Sem tecnologia.** Só biblioteca padrão (R2, R7 e regra 10).
8. **Quem chama registra.** A `policy` não grava nada. Quem pergunta registra a decisão na trilha (US-38), com o motivo.

## 5. Os pontos do sistema que perguntam à policy

| # | Ponto | Quem pergunta | Pergunta | Forma | Fatia |
|---|---|---|---|---|---|
| PD1 | Busca na base (RAG) | Servidor MCP, ao executar a ferramenta de busca | Que documentos este ator pode ver? | Filtro | 1 e 3 |
| PD2 | Gate de contexto | Orquestrador, antes de montar o prompt | Cada trecho recuperado é permitido para este ator? | Decisão por item | 3 |
| PD3 | Chamada de ferramenta | Servidor MCP, em toda chamada | Esta identidade pode usar esta ferramenta, para este cliente? | Decisão | 1 e 4 |
| PD4 | Cadastros e administração (EP-01) | API | Este ator pode criar usuário, conceder este papel, cadastrar cliente? | Decisão | 1 |
| PD5 | Portões humanos | API, quando alguém aprova | Este ator pode aprovar esta especificação, este PR ou esta produção? Ele é o autor? | Decisão | 4 |
| PD6 | Limites | Orquestrador, antes de cada chamada ao LLM | Cabe na janela? O orçamento permite? O ritmo está dentro do limite? | Decisão com números | 2 e 3 |
| PD7 | Montagem do prompt | Orquestrador | Consome PD1, PD2 e PD6. Não é uma pergunta nova | — | 3 |
| PD8 | Deploy | API (ao registrar a aprovação) e pipe | Quem pode aprovar produção deste cliente? | Decisão | 4 e 5 |
| PD9 | Portal do cliente | API do portal | O que este cliente pode ver do próprio projeto? | Filtro e decisão | depois do MVP |
| PD10 | Acesso emergencial | API | Este pedido de acesso ao conteúdo de um cliente foi aprovado e ainda vale? | Decisão | 1 |

## 6. O modelo de papéis (RBAC)

Até a sprint US-01, a `policy` só conhecia três **perfis** de acesso a documentos (`lead`, `client`, `operation`). A matriz RBAC da especificação (seção 6) acrescenta **papéis** com permissões de ação. **DECIDIDO (16/12/2026):**

- `Role` é o papel do ator (Administrador, Revisor Técnico, Agente Desenvolvedor…). É dele que saem as permissões de ação.
- `Profile` continua existindo, mas passa a ser **derivado** do papel, só para a regra de documentos. A correspondência está na especificação, seção 6.4.
- O ator interno e o agente carregam a **lista de clientes atribuídos**. O `operation` deixa de ver “qualquer escopo” e passa a ver a Built mais os clientes atribuídos (resolve o ponto P11 da especificação).

| Papel (`Role`, nome no código) | Perfil derivado |
|---|---|
| `VISITOR` | `lead` |
| `CLIENT_OWNER`, `CLIENT_TECH` | `client` |
| `ADMIN`, `OWNER`, `SALES`, `FINANCE`, `DELIVERY_OPERATOR`, `TECH_REVIEWER`, `SECURITY_ANALYST` | `operation` (com clientes atribuídos) |
| `ARCHITECT_AGENT`, `DEVELOPER_AGENT`, `SECURITY_QA_AGENT` | `operation` (só o cliente da execução) |

**Motivos novos de negação (PROPOSTO):** `ROLE` (o papel não permite a ação), `TENANT` (cliente fora da lista do ator), `SELF_APPROVAL` (o autor tentou aprovar o próprio trabalho), `LIMIT` (janela, orçamento ou ritmo esgotado), `EXPIRED` (acesso emergencial vencido).

> **Linguagem.** `Profile`, `Role` e persona são três coisas diferentes, já registradas no glossary: **Profile** é o nível de acesso a documentos, **Role** é o papel no RBAC, **persona** é só o system prompt da biblioteca (agency-agents). A seção “Personas” da especificação (seção 2.2, nome herdado do template) deve ser lida como “papéis”.

## 7. Limites: a policy decide, a telemetria mede

O levantamento diz que a `policy` combina regras de negócio, DDD e custo por execução. A ideia certa por trás disso: **o custo vira uma regra de limite**. A divisão é esta:

| Peça | Responsável |
|---|---|
| Medir tokens, custo e tempo de cada execução | Telemetria (US-37) |
| Guardar os valores (orçamento do projeto, janela por perfil, mensagens por minuto) | Configuração, com aprovação do Owner para aumentar |
| Decidir “pode continuar?” com esses números | `policy` |
| Pausar a execução quando a resposta for “não” | Orquestrador |

Regra **PROPOSTA:** aviso em 80% do orçamento, negação (`LIMIT`) em 100%. Os valores são PENDENTES e nunca ficam no código (regra 13).

## 8. Avaliação do levantamento de 16/12

| Ponto do levantamento | Avaliação | Como fica |
|---|---|---|
| “A policy organiza a que ponto o tenantId ou userId pode acessar o quê, e até que momento pode usar” | **Certo.** É a essência: acesso e limite | Mantido, com a definição da seção 1 |
| “Combinando business roles, DDD architecture e custo por execução” | **Parcial.** DDD é a forma de organizar o código, não uma entrada da decisão. O custo entra como número, não como medição | Seções 6 e 7: papéis, regras de documento e limites |
| “Toda janela de contexto que o RAG hidratado pelo MCP… se inicia dos filtros que a policy estabeleceu” | **Certo** para busca e prompt | PD1, PD2 e PD7 |
| “…e o que pode subir ou não (escopo de devops)” | **Parcial.** A policy decide **quem pode aprovar** um deploy. Quem impede o deploy sem aprovação é a pipe (proteção de ambiente) | PD8 |
| “Para consulta: toda busca passa pelo filtro de contexto da policy” | **Certo.** Ajuste: quem aplica o filtro é o servidor MCP, que traduz o `AccessFilter` para o Qdrant. A policy nunca chama o Qdrant | PD1 |
| “O RAG na base do cliente usa do seu escopo para atribuir a visibilidade” | **Invertido.** Visibilidade e escopo são **etiquetas do documento**, gravadas pelo `knowledge` na ingestão (frontmatter). A policy não atribui: ela lê as etiquetas e decide quem vê | Seção 2 |
| “A policy delimita a infra do cliente… o banco recebe uma collection única filtrada pela atribuição de id feita na policy” | **Não é papel da policy.** O `client_id` nasce no cadastro do cliente (US-01). Coleção única ou por cliente é decisão de infraestrutura (P4 da especificação). A policy só exige que **toda** busca leve o filtro do cliente certo | Seção 2 e PD1 |
| “Na montagem do prompt, o orquestrador monta… a partir do filtro de permissão” | **Certo, com dois ajustes.** A policy não decide **como** os agentes atuam (isso é a persona e a tarefa). E falta o ponto mais importante: a autorização de **cada chamada de ferramenta** do agente | PD3 e PD7 |
| Pergunta: “a policy é a responsável pelas personas?” | **Não.** Veja a seção 9 | Seção 9 |
| “Primeiro um administrador deverá conseguir cadastrar um usuário” | **Certo como objetivo da fatia 1.** Mas cadastrar é do contexto de cadastros. A policy decide se o administrador **pode** cadastrar | PD4 e seção 11 |

**Pontos que faltavam no levantamento:** autorização de ferramenta (PD3), portões humanos com segregação de funções (PD5), limites (PD6), acesso emergencial (PD10), gate de contexto como segunda checagem (PD2) e o princípio “quem chama registra” (seção 4, item 8).

## 9. A policy e as personas

A `policy` **não** é responsável pelo ciclo de vida das personas. Importar, adaptar, versionar, avaliar e escolher qual persona cada etapa da esteira usa é trabalho do domínio de Produção de Software (EP-06, histórias US-23 e US-24).

A `policy` toca as personas em só dois pontos, como faz com qualquer recurso:

1. **Leitura:** as personas são documentos `escopo: built`, `visibilidade: interno`. O filtro comum já resolve quem pode lê-las (os agentes e a operação, nunca o cliente nem o visitante).
2. **Ação:** “este ator pode publicar uma nova versão de persona?” é uma decisão RBAC, com segregação: quem propõe não aprova (especificação, seção 6.2).

Qual persona vai para qual nó da esteira é **configuração da esteira**, não permissão.

## 10. Como avaliar a performance da policy

“Performance”, aqui, quer dizer quatro coisas. As quatro são medidas, não opinião.

| Dimensão | Como medir | Meta |
|---|---|---|
| **Correção** | Matriz de casos do dono (sprint US-01: 39 casos) mais os casos de RBAC e limites | 100% dos casos passam |
| **Isolamento** | Invariantes (“o cliente A nunca vê o cliente B”, para todas as combinações) e teste de vazamento ponta a ponta no CI (US-18, US-39) | Zero vazamento, em todo PR |
| **Cobertura** | Teste de arquitetura: nenhum caminho de busca ou de ferramenta existe sem passar pela policy | Nenhum caminho sem decisão |
| **Custo de execução** | Tempo por decisão, medido num teste de carga simples. Como é pura e sem I/O, deve ser desprezível perto da busca e do LLM | PENDENTE: definir o valor após a primeira medição |
| **Observabilidade** | Contagem de negações por motivo e por ponto de decisão, sem texto (ADR-0002) | Disponível a partir da fatia 3 |

## 11. Onde mora no código e a ordem de construção

```
src/built/policy/
├── published/        # vocabulário: Principal, Role, Profile, Action, AccessTags,
│                     # AccessFilter, AccessDecision, motivos de negação
├── domain/           # regras puras: documentos, papéis × ações, segregação, limites
├── application/      # casos de uso: obter filtro, conferir documento,
│                     # autorizar ação, conferir limite
└── infrastructure/   # vazio na V1 (token e sessão entram com a autenticação)
```

O cadastro de usuários, clientes e identidades de agentes **não** cabe na `policy`. Ele precisa de um contexto novo (nome proposto: `identity`), com persistência, que pergunta à `policy` antes de cada ação. Pela regra da árvore fechada (ADR-0003 e AGENTS.md), ele só nasce com um ADR aprovado. **DECIDIDO:** o contexto será criado pelo ADR-0005, ainda a escrever.

**Ordem da fatia 1 (DECIDIDO)** (cada passo com prova de aceite antes do próximo):

| Passo | O que entra | Por que nessa ordem |
|---|---|---|
| 1 | `policy`: regras de documentos, com os clientes atribuídos (sprint US-01, decisão D8) | Já especificado; é a base do isolamento |
| 2 | `policy`: papéis × ações, segregação e acesso emergencial | “O administrador pode cadastrar?” é uma regra pura, sem banco |
| 3 | ADR-0005 (`identity` e banco de dados) | Decide onde e como os cadastros são guardados |
| 4 | `identity`: clientes (US-01), usuários e papéis (US-04), identidades de agentes (US-05) | Agora o administrador cadastra de fato, perguntando à `policy` |
| 5 | Trilha (US-38) e testes de vazamento no CI (US-39) | Cada decisão passa a ser registrada e o isolamento vira portão do CI |

## 12. Pendências deste documento

- Escrever o ADR-0005: contexto `identity`, banco de dados e onde ele mora (seção 11).
- Atualizar a seção 6.3 do Built Knowledge Model: a operação deixa de ver qualquer escopo e passa a ver os clientes atribuídos.
- Valores dos limites: janela por perfil, orçamento, ritmo do chatbot (seção 7).
- Lista final de ações do RBAC, a partir da matriz da especificação (seção 6.1).
