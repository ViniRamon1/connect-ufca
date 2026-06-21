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

---

## Seção 3 — Rastreabilidade Protótipo × US × Persona

| Fluxo do Protótipo | US cobertas | Persona principal | Processo BPMN |
|---|---|---|---|
| Assistente com ação contextual | US01, US02, US03, US04, US29 | Sakura · Kakashi | Processo 2 |
| Vínculo ativo: kanban + relatório | US07–US15, US30–US33, US38, US39 | Sakura · Kakashi · Iruka | Processo 1 |
| Evento: inscrição + check-in | US16–US20, US34–US37 | Naruto · Tenten | Processos 3 e 4 |
| Feed de notícias e oportunidades | US21–US25 | Naruto · Sakura · Kakashi | — |

---

## Seção 4 — Protótipo de Alta Fidelidade

> **Ferramenta:** Google Stitch
> **Versão:** v1.0 — Promessa 03
> **Fluxos incluídos:** Assistente · Vínculo · Evento · Feed

### Telas geradas

| Tela | Persona | Módulo |
|---|---|---|
| Login UFCA Connect | — | Acesso |
| Dashboard Geral | Naruto Uzumaki | Visão geral |
| Assistente com IA | Sakura Haruno | Assistente com IA |
| Dashboard do Bolsista — Meu Vínculo | Sakura Haruno | Gestão de Vínculos |
| Dashboard do Orientador — Meus Orientandos | Kakashi Hatake | Gestão de Vínculos |
| Gestão de Eventos | Naruto Uzumaki | Gestão de Eventos |
| Noticiário e Oportunidades | Naruto Uzumaki | Noticiário e Oportunidades |

### Decisões de design documentadas

| Decisão | Justificativa | US / Evidência |
|---|---|---|
| Campo de input do assistente em destaque na tela inicial | E2 e E4: ação mais frequente de bolsista e orientador | US02, US29 |
| Status do relatório e prazo no topo do dashboard do bolsista | E2: pendências bloqueiam pagamento — visibilidade imediata | US30, US31 |
| Badge visual (verde/amarelo/vermelho) por orientando | E3 e E4: cobranças manuais substituídas por visibilidade automática | US10, US32 |
| Card URGENTE com borda vermelha para editais com prazo < 7 dias | E1: prazo não comunicado custou um período letivo | US21, US23 |
| Grid de 4 módulos no dashboard geral com atalho rápido | E1: múltiplos sites para uma resposta — centralização de acesso | US01, US28 |
