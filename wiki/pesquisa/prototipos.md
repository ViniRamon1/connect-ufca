# Protótipos — UFCA Connect

> Promessa 03 — Entregável (v1.9.0)
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026

---

## Seção 1 — Critérios de Priorização

Os 4 fluxos priorizados foram selecionados com base em três critérios convergentes: (1) cobertura das User Stories classificadas como **Must Have** (US01–US04, US07–US11, US13, US16–US19, US21–US25, US29–US32, US35, US36, US38, US39), que representam os requisitos inegociáveis do produto; (2) resolução das dores centrais das quatro personas com entrevista — Naruto Uzumaki (E1: perda de prazos e falta de orientação sequencial), Sakura Haruno (E2: pendências bloqueando pagamento, comunicação informal sem rastreabilidade), Iruka Umino (E3: cobranças manuais e ausência de dashboard consolidado) e Kakashi Hatake (E4: informação dispersa em múltiplos canais, acompanhamento de orientandos sem sistema); e (3) cobertura dos 4 processos BPMN modelados — registro e aprovação de relatório (P1), interação com o assistente com IA (P2), inscrição em evento (P3), criação e publicação de evento (P4). Juntos, os 4 fluxos abrangem 37 das 40 User Stories especificadas.

---

## Seção 2 — 4 Fluxos Priorizados

---

### Fluxo 1 — Assistente com ação contextual

| Campo | Valor |
|---|---|
| **Processo BPMN** | Processo 2 — Interação com o Assistente com IA |
| **Personas** | Sakura Haruno (bolsista) · Kakashi Hatake (orientador) |
| **US cobertas** | US01, US02, US03, US04, US29 |

**Objetivo:** Permitir que bolsistas e orientadores executem ações no sistema (criar tarefas, registrar horas, consultar status de orientandos) por comandos em linguagem natural, sem navegação por menus.

**Pré-condições:** Usuário autenticado com perfil ativo (bolsista ou orientador). Base de conhecimento da UFCA carregada no assistente.

**Telas e estados:**

| Estado | Descrição |
|---|---|
| Assistente — campo em destaque | Input com placeholder "Digite sua dúvida ou comando..." centralizado. Bolha de boas-vindas com sugestões de comandos frequentes. |
| Processamento | Indicador visual animado enquanto a IA responde. Timeout: 3 s (US01). |
| Card de confirmação | Resposta em linguagem natural com resumo da ação, data/hora e link direto ao recurso. Fonte rastreável no rodapé ("Fonte: Resolução PRPI 04/2026"). |
| Erro — ambiguidade | Bolha da IA apresenta pergunta de clarificação com 2–3 botões de resposta rápida. |
| Erro — fora da base | Mensagem "Não tenho informação sobre isso ainda" + botão "Falar com secretário da PRPI" (escalonamento US05). |

**Transições:**
- Input submetido → processamento → card de confirmação
- Ambiguidade detectada → clarificação → reinício do fluxo
- Erro de base → card de erro + escalonamento → formulário de encaminhamento

**Decisões de design rastreadas a evidências:**

| Decisão | Evidência |
|---|---|
| Confirmação textual de cada ação executada | E2: "WhatsApp sem rastreamento" — toda ação precisa de comprovante legível |
| Atalho "Criar tarefa para orientando" no assistente do orientador | E4: "filtrar a informação dispersa" — delegação sem sair da tela atual |
| Indicador de carregamento obrigatório | US01: resposta em ≤ 3 s — feedback visual indispensável para tolerância ao tempo |
| Botão "Falar com secretário" no card de erro | US05: assistente não pode ser beco sem saída |
| Telas no hi-fi | T3 (chat principal) · T3b (tutorial modal — primeiro acesso) |

---

### Fluxo 2 — Vínculo ativo: kanban + relatório

| Campo | Valor |
|---|---|
| **Processo BPMN** | Processo 1 — Registro e Aprovação de Relatório |
| **Personas** | Sakura Haruno (bolsista) · Kakashi Hatake (orientador) · Iruka Umino (servidor PROCULT) |
| **US cobertas** | US07, US08, US09, US10, US11, US13, US30, US31, US32, US38, US39 |

**Objetivo:** Cobrir o ciclo completo de gestão do vínculo: da entrada de atividades no kanban até a aprovação do relatório mensal pelo orientador, com visibilidade consolidada do servidor PROCULT.

**Pré-condições:** Bolsista com vínculo ativo e vigente. Orientador vinculado ao projeto do bolsista. Servidor com perfil de gestão de setor.

**Telas e estados:**

| Estado | Descrição |
|---|---|
| Dashboard do bolsista | Horas acumuladas vs. meta (barra de progresso), prazo do próximo relatório (badge amarelo), kanban com 3 colunas e contadores de cards |
| Formulário de lançamento | Seletor de data com retroatividade até o início do vínculo (US07), campo de horas com validação obrigatória (US39), categoria e descrição |
| Kanban | Cards com título, prazo, categoria e assignee. Drag-and-drop entre colunas. Campo de comentários por card (US33) |
| Dashboard do orientador | Lista de orientandos com badge visual (verde/amarelo/vermelho), última atividade, ações rápidas por card. Botão "Criar tarefa via Assistente" |
| Aprovação do orientador | Relatório com horas por categoria, campo de observação obrigatório na devolução (mínimo 20 caracteres — US11), botões "Aprovar" e "Devolver" |
| Dashboard do servidor PROCULT | Todos os bolsistas do setor com filtro por status — US14, US15 |
| Canal de mensagens | Conversa orientador–bolsista com timestamp, remetente e histórico completo — US38 |

**Transições de estado do relatório:**

```
rascunho → enviado → aprovado
enviado → devolvido → corrigido → reenviado → aprovado
```

**Decisões de design rastreadas a evidências:**

| Decisão | Evidência |
|---|---|
| Status do relatório em destaque no topo do dashboard do bolsista | E2: "pendências bloqueiam pagamento" — visibilidade imediata é crítica |
| Alerta automático no dashboard do servidor sem ação manual | E3: "cobranças manuais por WhatsApp" — sistema substitui notificação individual |
| Validação obrigatória de horas antes do envio | E4: "campo de horas frequentemente esquecido no SIGAA" + US39 |
| Canal formal de mensagens integrado ao sistema | E2: "comunicação via WhatsApp sem histórico" + US38 |
| Banner persistente 3 dias antes do prazo | US30: alerta antecipado previne suspensão de bolsa |
| Telas no hi-fi | T4 (dashboard bolsista) · T4b (prazo vencido) · T8 (kanban) · T9 (relatório) · T9b (confirmação) · T5 (orientador) · T10 (revisão) |

---

### Fluxo 3 — Evento: inscrição + check-in

| Campo | Valor |
|---|---|
| **Processo BPMN** | Processos 3 e 4 — Inscrição em Evento · Criação e Publicação |
| **Personas** | Naruto Uzumaki (participante) · Tenten (organizadora de eventos) |
| **US cobertas** | US16, US17, US18, US19, US20, US34, US35, US36, US37 |

**Objetivo:** Cobrir o ciclo completo de um evento: da descoberta e inscrição do participante até o check-in presencial e emissão automática do certificado.

**Pré-condições:** Evento publicado pelo organizador com vagas definidas. Participante com perfil autenticado.

**Telas e estados:**

| Estado | Descrição |
|---|---|
| Listagem de eventos | Grid com cards por evento: categoria, data, local, vagas disponíveis e badge de lista de espera. Filtros: categoria, período, status |
| Formulário de inscrição | Seleção de tipo de participação (ouvinte/apresentador/voluntário — US35). Campo de título para apresentadores. Confirmação por e-mail automática |
| Tela do QR Code | QR Code gerado após inscrição confirmada. Exibido na tela e enviado por e-mail. Funciona offline |
| Check-in do organizador | Scanner de QR Code. Presença registrada em tempo real (US19). Funciona offline com sincronização automática |
| Contador operacional por trilha | Confirmados/inscritos por trilha atualizado a cada 30 s (US20). Sem alertas de gestão nesta visão |
| Painel estratégico | Taxa de presença por trilha, alerta amarelo se < 50% após 30 min, exportação CSV — US37 |
| Certificado automático | PDF gerado em até 2 min após encerramento do check-in. QR Code de validação com URL pública da UFCA — US16, US17 |

**Transições de estado:**

```
inscrito → check-in confirmado → certificado emitido
inscrito → lista de espera → vaga aberta → notificado (48h) → confirma → inscrito
```

**Decisões de design rastreadas a evidências:**

| Decisão | Evidência |
|---|---|
| Feed integrado com card de inscrição rápida | E1: "eventos chegam pelo Instagram" — descoberta e ação no mesmo fluxo; US25 |
| Tipo de participação obrigatório na inscrição | US35: tipo reflete no texto do certificado |
| Notificação automática de vaga com prazo de 48 h | US36: elimina monitoramento manual pelo participante |
| UI diferencia visão operacional da visão estratégica | US20 vs US37: papéis distintos no evento (voluntário de check-in vs. organizador) |
| Telas no hi-fi | T6 (gestão de eventos) · T11 (detalhe do evento) · T12 (inscrição) · T13 (QR code) · T16 (meus eventos) |

---

### Fluxo 4 — Feed de notícias e oportunidades

| Campo | Valor |
|---|---|
| **Processo BPMN** | Sem processo modelado — fluxo novo |
| **Personas** | Naruto Uzumaki (estudante) · Sakura Haruno (bolsista) · Kakashi Hatake (orientador) |
| **US cobertas** | US21, US22, US23, US24, US25 |

**Objetivo:** Centralizar editais, comunicados e oportunidades de todas as pró-reitorias em um feed personalizado por perfil, eliminando a dependência do Informe UFCA e de canais informais.

**Pré-condições:** Usuário autenticado. Perfil configurado com área de interesse (opcional no primeiro acesso).

**Telas e estados:**

| Estado | Descrição |
|---|---|
| Feed principal | Cards por categoria (EDITAL/COMUNICADO/OPORTUNIDADE) com data, setor (PRAE/PRPI/PROEX/PROCULT) e prazo. Barra de filtros: categoria, setor, período |
| Card URGENTE | Borda esquerda vermelha, fundo levemente rosado, badge "URGENTE" quando prazo < 7 dias |
| Página do edital | Título, fonte, prazo, link externo, banner URGENTE. Botão "Salvar edital" |
| Tutorial contextual (1.º acesso) | 3 etapas numeradas com ação, prazo e material — US23. Botão "Não mostrar novamente" |
| Configurações de notificação | Preferências por categoria e setor, salvas no perfil entre sessões — US22 |

**Decisões de design rastreadas a evidências:**

| Decisão | Evidência |
|---|---|
| Banner URGENTE com antecedência mínima de 7 dias | E1: "prazo não comunicado — perdi período letivo" |
| Personalização por perfil configurada no primeiro acesso | E2: "descoberta tardia de editais" — filtro automático por vínculo ativo |
| Feed com filtro padrão por área do orientador pré-configurado | E4: "informe UFCA sobrecarregado" — redução de ruído sem ação manual |
| Agregação unificada de editais de todas as pró-reitorias | E4: "cada órgão tem sua página específica" |
| Filtros salvos entre sessões | US22: persistência no perfil do usuário |
| Telas no hi-fi | T7 (feed principal) · T14 (detalhe de edital/notícia) · T15 (candidatura a edital) |

---

## Seção 3 — Rastreabilidade Protótipo × US × Persona

| Fluxo do Protótipo | US cobertas | Persona principal | Processo BPMN |
|---|---|---|---|
| Assistente com ação contextual | US01, US02, US03, US04, US29 | Sakura · Kakashi | Processo 2 |
| Vínculo ativo: kanban + relatório | US07–US15, US30–US33, US38, US39 | Sakura · Kakashi · Iruka | Processo 1 |
| Evento: inscrição + check-in | US16–US20, US34–US37 | Naruto · Tenten | Processos 3 e 4 |
| Feed de notícias e oportunidades | US21–US25 | Naruto · Sakura · Kakashi | — |

---

## Seção 4 — Wireflow de Navegação

O wireflow documenta o fluxo de navegação entre as 7 telas, conectando as ações do usuário às telas de destino. Fonte editável: [`../uploads/wireflow.drawio`](../uploads/wireflow.drawio).

![Wireflow de Navegação — UFCA Connect](../uploads/wireflow.png)

```mermaid
flowchart TD
    T1["**T1 — Login**\n[ E-mail ] [ Senha ]\n[ ENTRAR ]"]
    T2["**T2 — Dashboard Geral**\n Naruto Uzumaki \n🔲 Assistente 🔲 Vínculo\n🔲 Eventos   🔲 Noticiário"]
    T3["**T3 — Assistente com IA**\nSakura Haruno\nChat + card de resposta"]
    T4["**T4 — Dashboard do Bolsista**\nSakura Haruno\n42h/80h · Kanban 3 colunas"]
    T5["**T5 — Dashboard do Orientador**\nKakashi Hatake\nLista de orientandos + status"]
    T6["**T6 — Gestão de Eventos**\nNaruto Uzumaki\nCards de eventos + inscrição"]
    T7["**T7 — Noticiário e Oportunidades**\nNaruto Uzumaki\nFeed com filtros + card URGENTE"]

    T1 -- "Entrar →" --> T2

    T2 -- "Módulo Assistente →" --> T3
    T2 -- "Módulo Vínculo →" --> T4
    T2 -. "Perfil orientador →" .-> T5
    T2 -- "Módulo Eventos →" --> T6
    T2 -- "Módulo Noticiário →" --> T7

    T3 -. "Criar tarefa via IA →" .-> T4
    T4 -. "Canal de mensagens →" .-> T5
```

> Seta sólida `-->` = navegação direta · Seta tracejada `-.->` = navegação condicional/contextual

---

## Seção 5 — Wireframes de Baixa Fidelidade

> **Ferramenta:** draw.io
> **Arquivo fonte:** [`../uploads/wireflow.drawio`](../uploads/wireflow.drawio)
> **Design system:** Blueprint Functionalist — exclusivamente cinza/preto/branco, sem sombras, cantos vivos, X-boxes para imagens
> **Versão:** v1.1 — Promessa 03 (baixa fidelidade)

Os wireframes de baixa fidelidade representam a estrutura da interface sem elementos visuais de estilo — apenas hierarquia de informação, posicionamento de componentes e fluxo de navegação. Gerados no draw.io para demonstrar a arquitetura das telas antes da decisão de estética visual.

### Telas geradas

| # | Tela | Persona | Status |
|---|---|---|---|
| 1 | Login UFCA Connect | — | ✅ |
| 2 | Dashboard Geral | Naruto Uzumaki | ✅ |
| 3 | Assistente com IA | Sakura Haruno | ✅ |
| 4 | Dashboard do Bolsista — Meu Vínculo | Sakura Haruno | ✅ |
| 5 | Dashboard do Orientador — Meus Orientandos | Kakashi Hatake | ✅ |
| 6 | Gestão de Eventos | Naruto Uzumaki | ✅ |
| 7 | Noticiário e Oportunidades | Naruto Uzumaki | ✅ |

### Princípios do wireframe (Blueprint Functionalist)

| Característica | Aplicação |
|---|---|
| Paleta | Exclusivamente preto (#333333), cinza claro (#CCCCCC) e branco (#FFFFFF) |
| Fundo | Cinza neutro (#F0F0F0) — efeito "planta baixa" |
| Bordas | 1px sólido para superfícies; 2–4px para hierarquia/ênfase |
| Imagens | Retângulos com X de canto a canto (placeholder padrão wireframe) |
| Tipografia | Inter — hierarquia por peso e tamanho, sem cor |
| Sombras | Ausentes — profundidade por espessura de borda |
| Bordas arredondadas | Ausentes — cantos 0px |
| Botões | Primário: fundo #333 + texto branco · Secundário: borda 2px + texto escuro |

---

## Seção 6 — Protótipo de Alta Fidelidade

> Implementado após revisão dos wireframes da Seção 5. Versão atual: **v1.6** (revisão do relatório do Marco 02 — cobertura de requisitos completada).

| Campo | Valor |
|---|---|
| **Ferramenta** | HTML + Vanilla JS — SPA (Single-Page Application) |
| **Publicação** | GitHub Pages — [abrir protótipo](https://viniramon1.github.io/ufca-connect/prototipo/) |
| **Versão** | v1.6 (publicada em 16/08/2026 — US06, US20 e US37 implementadas) |
| **Personas cobertas** | Sakura Haruno (bolsista) · Naruto Uzumaki (estudante) · Kakashi Hatake (orientador) · Iruka Umino (servidor PROCULT) · Tenten (organizadora) |
| **Telas implementadas** | 23 telas principais + estados: T3b (tutorial), T4b (prazo vencido), T9b (confirmação), T10 (revisão orientador), T13 (QR code) |
| **Cobertura de requisitos** | **40 de 40 US** (100%) · UC01–UC25 · US40/UC16/RNA06 (prorrogação de prazo) |

### Design System

| Token | Valor |
|---|---|
| `--primary` | `#1555A0` — azul institucional UFCA |
| `--ink` | `#0F2745` — texto principal |
| `--ground` | `#EFF3FA` — fundo da aplicação |
| `--surface` | `#FFFFFF` — superfície de cards |
| `--border` | `#C8D4E3` — bordas |
| `--success` | `#1B6E2E` — estado aprovado |
| `--warn` | `#B84E00` — estado pendente/atrasado |
| `--danger` | `#A01818` — erros e prazos vencidos |
| **Tipografia — títulos** | Georgia, serif |
| **Tipografia — corpo** | system-ui, sans-serif |
| **Tema** | Duplo: `prefers-color-scheme` + toggle `data-theme` |

### Telas (T1–T23)

| ID | Tela | Persona | Fluxo |
|---|---|---|---|
| T1 | Login — autenticação UFCA | — | — |
| T2 | Dashboard Geral | Naruto | — |
| T3 | Assistente com IA | Sakura | Fluxo 1 |
| T3b | Tutorial modal (primeiro acesso) | Sakura | Fluxo 1 |
| T4 | Dashboard Bolsista — Meu Vínculo | Sakura | Fluxo 2 |
| T4b | Prazo vencido — Prorrogação (US40/UC16) | Sakura | Fluxo 2 |
| T5 | Dashboard Orientador — Meus Orientandos | Kakashi | Fluxo 2 |
| T6 | Gestão de Eventos | Tenten | Fluxo 3 |
| T7 | Noticiário e Oportunidades | Naruto | Fluxo 4 |
| T8 | Kanban de Atividades | Sakura | Fluxo 2 |
| T9 | Formulário de Relatório | Sakura | Fluxo 2 |
| T9b | Confirmação de envio do relatório | Sakura | Fluxo 2 |
| T10 | Revisão do relatório (orientador) | Kakashi | Fluxo 2 |
| T11 | Detalhe do evento | Naruto | Fluxo 3 |
| T12 | Inscrição em evento | Naruto | Fluxo 3 |
| T13 | QR Code de confirmação | Naruto | Fluxo 3 |
| T14 | Detalhe de edital/notícia | Naruto | Fluxo 4 |
| T15 | Formulário de candidatura a edital | Naruto | Fluxo 4 |
| T16 | Meus Eventos | Naruto | Fluxo 3 |
| T17 | Secretaria / Área administrativa | Iruka | — |
| T17b | Relatório de Dúvidas Frequentes (US06/UC07) | Iruka | — |
| T18 | Análise e métricas | Iruka | — |
| T18b | Painel Estratégico do Evento — contador operacional + taxa de presença (US20/US37) | Tenten | Fluxo 3 |
| T19 | Notificações | Sakura | — |
| T20 | Ajuda e suporte | Sakura | — |
| T21 | Perfil do usuário | Sakura | — |

### 4 Fluxos Interativos

| Fluxo | Descrição | Telas |
|---|---|---|
| **Fluxo 1 — Assistente IA** | Chat com respostas baseadas em palavras-chave + indicador de digitação (1,2–1,8s); tutorial automático no primeiro acesso | T3 → T3b → T3 |
| **Fluxo 2 — Kanban + Relatório** | Drag-and-drop de cards entre colunas (Planejado → Em Execução → Concluído); horas incrementam/decrementam automaticamente; geração e revisão do relatório | T4 → T8 → T9 → T9b → T5 → T10 → devolução/aprovação; T4b (prazo vencido) |
| **Fluxo 3 — Eventos** | Listagem → detalhe → inscrição → confirmação por QR code; toast de sucesso | T6 → T11 → T12 → T13 |
| **Fluxo 3b — Painel Estratégico (organizador)** | Contador operacional de check-ins por trilha + tabela de taxa de presença com alerta automático (<50%) e exportação CSV real (Blob) | T16 → T18b |
| **Fluxo 4 — Noticiário** | Feed de notícias e editais → detalhe → candidatura a edital | T7 → T14 → T15 |

### Dados de Mock

| Persona | Dado | Valor |
|---|---|---|
| Sakura | Projeto | PIBIC-AF — "Análise de Cultura Popular em Festivais do Ceará" |
| Sakura | Orientador | Kakashi Hatake |
| Sakura | Horas | 42 de 80h (período atual) |
| Sakura | Prazo do relatório | 31/07/2026 |
| Kakashi | Orientandos | Sakura Haruno (aguardando, 12h), Naruto Uzumaki (atrasado, 3h), Rock Lee (aprovado, 0h) |

### Correções v1.1 (pós code review)

| # | Problema | Correção |
|---|---|---|
| 1 | T4b inacessível — `isPast=false` constante, sem rota | Criado `renderT4b()` + `solicitarProrrogacao()` + botão demo em T9 |
| 2 | Kanban inflava horas ao mover card para fora de "Concluído" | Adicionado decremento com `Math.max(0, ...)` |
| 3 | "Sakura Haruno" hardcoded em T9b | Substituído por `PERSONAS[S.persona].name` |
| 4 | Checkbox "não mostrar tutorial" não funcionava | `closeTutorial()` lê o checkbox e reseta `tutorialDone=false` se desmarcado |
| 5 | Badge "Aguardando revisão" hardcoded em T10 | Mapa dinâmico `revSt`/`revLbl` por `o.st` |
| 6 | Contador de caracteres do relatório mostrava 0 com texto salvo | `afterRender` atualiza `#rel-counter` após injetar `ta.value` |
| 7 | Iruka: "Assistente IA" duplicado na sidebar | Removido item duplicado do bloco `isS` |
| 8 | Naruto via dados da bolsa de Sakura em "Minha Bolsa" | `isB = p==='sakura'` (Naruto removido) |
| 9 | Kakashi: "Atividades" abria kanban da bolsista | Removido link do bloco `isO` na sidebar |
| 10 | "12h" hardcoded para todos os orientandos em T10 | Campo `ph` adicionado a cada orientando no STATE |

### Correções v1.2 (pós inspeção CAEQ + AH — P05)

Arquivo: `uploads/ufca-connect-prototipo-v1.2.html`

| # | Problema (inspeção) | Sev. | Correção |
|---|---|:---:|---|
| C03 | `addActivity()` com fallback silencioso `\|\|4` — horas 0 aceitas sem aviso | 3 | Substituído por validação explícita com `toast()` e `focus()` no campo; mensagem: "Informe as horas trabalhadas — a atividade não pode ter 0 horas." |
| H02 | Badge numérico no sidebar do orientador sem contexto (exibia "1" sem explicação) | 3 | Parâmetro `badgeTitle` adicionado a `item()`; badge exibe `title="X relatório(s) aguardando revisão"` no hover |
| H04 | Tela de correção (status `devolvido`) não destacava visualmente o campo a editar | 3 | Textarea com borda e box-shadow vermelhos quando `devolvido`; `afterRender` adiciona auto-scroll ao card de feedback |
| H08 | `renderOrientador()` sem campo de busca — inviável com 10+ orientandos | 3 | Campo de busca em tempo real adicionado; função `filterOrientandos()` filtra linhas da tabela por nome/projeto |

---

### Correções v1.3 (pós teste de usabilidade — P06 · 12/08/2026)

Publicação: [`https://viniramon1.github.io/ufca-connect/prototipo/`](https://viniramon1.github.io/ufca-connect/prototipo/) · Tag: `promessa-06`

| # | Problema | Sev. | Origem | Correção |
|---|---|:---:|---|---|
| H01 | Ícones 🔔 e 👤 da navbar sem rótulo de texto | 2 | Inspeção (backlog v1.3) | Span `.nav-btn-lbl` adicionado com "Notif." e "Perfil" em 10px abaixo de cada ícone |
| C04 | Campo de observação exige 20 chars mas sem contador | 2 | Inspeção (backlog v1.3) | Contador dinâmico: "X / 20 mínimo" em vermelho → "✓ X caracteres" em verde ao atingir o mínimo |
| T3-KB | Kanban drag-and-drop não descoberto espontaneamente (100% bolsistas, SEQ 6) | 2 | Teste P06 | Handle ⠿ em cada card com `cursor:grab`, dica "Arraste para mover" no topo de cada coluna |
| T6-GAP | Campo "tipo de participação" ausente no formulário de evento | 2 | Teste P06 | Select com Presencial / Online / Ouvinte adicionado ao formulário de inscrição |
| C05b | Envio de relatório sem banner de confirmação — bolsista não sabia se o envio foi registrado | 2 | Teste P06 | Banner "✓ Relatório enviado ao orientador" + redirect para tela de relatório em vez de dashboard |
| PAL | Paleta de cores não alinhada com identidade UFCA (3/10 participantes espontâneos) | 2 | Teste P06 | Paleta trocada para marrom `#4A2415` + laranja `#B55810` + creme `#F5EDE0`; dark mode automático desativado; login redesenhado com cabeçalho institucional |

---

### Correções v1.4 (backlog final — 12/08/2026)

Publicação: [`https://viniramon1.github.io/ufca-connect/prototipo/`](https://viniramon1.github.io/ufca-connect/prototipo/)

| # | Problema | Sev. | Origem | Correção |
|---|---|:---:|---|---|
| C01 | Barras de progresso sem legenda — usuário não sabe o que as cores significam | 2 | Inspeção CAEQ | Legenda inline abaixo da barra (`< 50%` / `50–75%` / `> 75%`) com amostras de cor; `title` com percentual exato |
| C05 | Lista de orientandos sem ordenação por prioridade | 2 | Inspeção CAEQ | Ordenação: Aguardando → Atrasado → Devolvido → Aprovado; label "Ordenado por prioridade de revisão" |
| C06 | Termos institucionais (PROCULT, PIBIC-AF, PRPI…) sem glossário ou tooltip | 2 | Inspeção CAEQ | Dicionário `TIPS` (9 termos) + `tipText()`; termos envolvidos em `<abbr class="tip" title="...">` inline |
| C07 | Mover card para "Concluído" sem confirmação nem desfazer | 2 | Inspeção CAEQ | Modal de confirmação com nome + horas + aviso de reversibilidade; `commitDrop()` só executa após confirmar |
| H03 | Sem indicador de carregamento entre inscrição e QR Code | 2 | Inspeção AH | `S.qrLoading=true` exibe spinner `⟳` animado por 1,4 s antes do QR |
| H05 | Dashboard do orientador sem indicação de última sincronização | 2 | Inspeção AH | "🔄 Atualizado às HH:MM · Sincronizado com o SIGAA" exibido no canto superior da página |
| H06 | Botão "Voltar e editar" competindo visualmente com ação primária | 2 | Inspeção AH | "Voltar e editar" virou link textual em `var(--muted)`; botão primário com `min-width:180px` |
| H07 | Respostas do bot sem citação de fonte normativa | 2 | Inspeção AH | Campo `f:{t,u}` em 6 respostas; exibido como "📄 [título]" abaixo da bolha |
| H09 | Nenhum feedback quando conexão de rede cai | 2 | Inspeção AH | `addEventListener('offline'/'online')` com toasts: "Sem conexão" / "Conexão restaurada" |
| H10 | Nenhuma tela oferece ajuda contextual | 2 | Inspeção AH | Botão "💬 Ajuda" em Atividades, Relatório e Eventos; aciona `askAssistente(q)` com pergunta pré-preenchida |
| T9-ORI | Formulário de criação de evento sem orientação, validação ou persistência | 2 | Teste P06 (T9) | Formulário com 8 campos, validação com foco automático e persistência em `S.eventos`; navega para "Meus Eventos" após criar |

---

### Correções v1.5 (revisão do relatório técnico — Marco 02 · 15/08/2026)

| # | Problema | Sev. | Origem | Correção |
|---|---|:---:|---|---|
| C02 | Dashboard do bolsista (T4) sem hierarquia visual — kanban, horas, prazo e atividades competindo pela atenção | 2 | Inspeção CAEQ (backlog v1.4) | Cartão de prioridade isolado no topo com prazo e status do relatório em destaque + CTA; estatísticas secundárias reagrupadas abaixo; kanban rotulado como "CONTEXTO SECUNDÁRIO" |
| C08 | Noticiário (T7) sem marcação de lido nem filtro por categoria | 1 | Inspeção CAEQ (backlog v1.4) | Filtro por categoria (Todas/Edital/Notícia/Resultado) via chips; marcação automática de "lida" ao abrir; badge "NOVA" nos não lidos; ação "Marcar todas como lidas" |

> Estes dois itens fecham definitivamente o backlog de usabilidade identificado na inspeção CAEQ+AH (Seção 10.2 do relatório técnico) — ver `pesquisa/registro-problemas-usabilidade.md` para o histórico completo.

---

### Correções v1.6 (cobertura de requisitos completada — 16/08/2026)

Três User Stories que constavam como "cobertas apenas no UCD, não no protótipo Hi-Fi" (38/40 → 40/40) ganharam telas reais e funcionais:

| # | US / UC | Tela | Implementação |
|---|---|---|---|
| 1 | **US06** — Servidor: assistente gera relatório das dúvidas mais frequentes do mês (UC07) | T17b (nova) | Tela "Relatório de Dúvidas Frequentes": ranking de 5 temas com contagem de ocorrências, barra de proporção e fonte normativa citada por tema; acessível pelo botão "🤖 Relatório de dúvidas (IA)" no painel da secretaria (antes um `toast()` sem conteúdo real) |
| 2 | **US20** — Organizador: contador de check-ins confirmados por trilha | T18b (nova) | Bloco "Contador Operacional" com card por trilha (`checkins/inscritos`) — dado de mock adicionado ao evento "Jornada Acadêmica UFCA 2026" (3 trilhas) |
| 3 | **US37** — Organizador: painel estratégico com taxa de presença e exportação CSV | T18b (nova) | Bloco "Painel Estratégico" com tabela de taxa de presença por trilha, alerta visual automático quando < 50% e botão "Exportar CSV" que gera e baixa um arquivo CSV real via `Blob`/`URL.createObjectURL` |

Acesso: "Meus Eventos" (Tenten) → botão "📊 Painel" na linha do evento → T18b. A UI diferencia claramente a visão operacional (contadores simples, para voluntários no dia do evento) da visão estratégica (taxa de presença, alerta e exportação, para o organizador), conforme a decisão de design original da Seção 2 (Fluxo 3).

**Cobertura de requisitos após v1.6: 40 de 40 User Stories (100%).**
