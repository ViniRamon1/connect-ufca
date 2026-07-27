# Validação e Verificação dos Artefatos — UFCA Connect

> Promessa 04 — Entregável (v1.0.0)
> Equipe 11 · Antônio Lô · Vinicius Ramon · IHC · UFCA · 2026
> Norma de referência: ISO 9241-11:2018 (efetividade · eficiência · satisfação em contexto de uso)

---

## Metodologia

Dois métodos de inspeção complementares foram selecionados com base nos padrões de mercado (NNGroup · PMC/Springer 2022):

| Método | Foco | Avaliadores | Quando aplicar |
|---|---|---|---|
| **Avaliação Heurística (Nielsen)** | Amplitude — encontra mais problemas no total; cobre effectiveness e error handling | 3–5 especialistas independentes | Após wireflows e protótipos definidos |
| **Cognitive Walkthrough** | Profundidade — encontra problemas de aprendizabilidade com severidade maior; simula usuário novo | 1–3 especialistas por fluxo | Nos fluxos mais críticos para usuários novos |

**Complementaridade confirmada:** HE encontra ~3× mais problemas em volume; CW encontra problemas com severidade média maior. Usados juntos maximizam a cobertura de tipos de problema. *(Fonte: PMC9206256 — BMC Medical Informatics, 2022)*

---

## Parte 1 — Avaliação Heurística (Nielsen)

### As 10 Heurísticas de Nielsen

| ID | Heurística | O que verificar |
|---|---|---|
| H1 | **Visibilidade do status do sistema** | O usuário sabe o que está acontecendo? Feedback claro após cada ação? |
| H2 | **Correspondência com o mundo real** | Linguagem familiar ao bolsista e orientador? Ícones intuitivos? |
| H3 | **Controle e liberdade do usuário** | Existe desfazer/cancelar? O usuário pode voltar sem perder trabalho? |
| H4 | **Consistência e padrões** | Mesmos rótulos, ícones e comportamentos entre módulos? |
| H5 | **Prevenção de erros** | O design evita que o usuário cometa erros antes de acontecerem? |
| H6 | **Reconhecimento em vez de memorização** | Opções visíveis? Usuário não precisa lembrar de sessão anterior? |
| H7 | **Flexibilidade e eficiência de uso** | Atalhos para usuários experientes? Fluxos otimizados disponíveis? |
| H8 | **Design estético e minimalista** | Apenas informações necessárias visíveis? Sem ruído visual? |
| H9 | **Ajuda a reconhecer, diagnosticar e recuperar de erros** | Mensagem de erro em linguagem clara + solução sugerida? |
| H10 | **Ajuda e documentação** | Existe suporte contextual disponível sem sair da tela? |

### Escala de Severidade

| Nível | Descrição | Prioridade |
|---|---|---|
| 0 | Não é um problema de usabilidade | Ignorar |
| 1 | Cosmético — ocorre raramente | Corrigir se houver tempo |
| 2 | Menor — dificulta mas usuário consegue prosseguir | Baixa prioridade |
| 3 | Maior — atrapalha significativamente a tarefa | Alta prioridade |
| 4 | Catastrófico — impede a conclusão da tarefa | Corrigir antes de lançar |

### Tabela de Registro de Problemas

> Preencher durante a avaliação do protótipo de alta fidelidade com **3–5 avaliadores independentes**. Os problemas identificados antes do protótipo estão na seção abaixo.

| ID | Tela / Fluxo | Heurística violada | Descrição do problema | Severidade | Recomendação |
|---|---|---|---|:---:|---|

---

### Inspeção Heurística Individual — Baseada nos Wireframes (pré-prototipagem)

> **Nota metodológica:** Inspeção realizada por 1 avaliador sobre a documentação dos wireframes — **não é uma Avaliação Heurística formal de Nielsen**. Uma HE formal exige 3–5 avaliadores independentes para cobertura esperada de ~75% dos problemas; com 1 avaliador, a cobertura esperada é ~35%. Esta tabela serve como guia de prioridades para o protótipo hi-fi.

Inspeção realizada sobre a documentação dos wireframes em `pesquisa/prototipos.md` antes da criação do protótipo de alta fidelidade. Serve como guia de prioridades para o design.

| ID | Tela / Fluxo | Heurística | Problema identificado | Severidade | Recomendação |
|---|---|---|---|:---:|---|
| HE-P01 | Fluxo 2 — Formulário de atividade | H5 — Prevenção de erros | Campo de horas sem validação antes do envio (E4: campo frequentemente esquecido) | 4 | Bloquear envio se horas = 0; destacar campo em vermelho com mensagem contextual (US39) |
| HE-P02 | Fluxo 2 — Dashboard do bolsista | H1 — Visibilidade do status | Status do relatório (pendente/aprovado/devolvido) não está em destaque no wireframe | 3 | Banner persistente de status com cor semântica no topo do dashboard (US31) |
| HE-P03 | Fluxo 2 — Tela de aprovação (orientador) | H6 — Reconhecimento | Sem visão do histórico de atividades do bolsista na mesma tela do relatório | 3 | Painel side-by-side: relatório + histórico de horas/tarefas do período (US11) |
| HE-P04 | Fluxo 1 — Assistente | H9 — Recuperação de erros | Tratamento de "fora da base de conhecimento" não documentado como tela separada | 3 | Tela de erro com botão "Falar com secretário" + resumo automático do contexto (US05) |
| HE-P05 | Fluxo 2 — Tela de devolução | H3 — Controle e liberdade | Não há confirmação antes de devolver — ação com consequências relevantes | 3 | Modal de confirmação "Confirmar devolução?" antes de registrar |
| HE-P06 | Fluxo 3 — Inscrição em evento | H1 — Visibilidade do status | Não há confirmação explícita de inscrição bem-sucedida documentada | 2 | Tela de sucesso com QR Code gerado + botão "Adicionar ao calendário" (US16) |
| HE-P07 | Todos os fluxos | H4 — Consistência | Wireframes de baixa fidelidade não definem padrão de botões primários × secundários | 2 | Design system no protótipo hi-fi deve definir hierarquia visual consistente entre módulos |
| HE-P08 | Fluxo 2 — Dashboard do orientador | H7 — Eficiência | Orientador com 20+ orientandos não tem filtro rápido por status (atrasado/pendente) | 2 | Filtros rápidos por status no topo da lista (US13) |
| HE-P09 | Fluxo 4 — Feed de notícias | H8 — Design minimalista | Feed sem hierarquia clara entre notícias regulares e editais com prazo urgente | 2 | Banner URGENTE com contraste visual para prazos < 7 dias (US22) |
| HE-P10 | Fluxo 2 — Formulário de atividade | H2 — Correspondência com mundo real | Termos técnicos do SIGAA podem não ser familiares a calouros de extensão | 1 | Usar rótulos em linguagem natural; tooltip contextual em termos técnicos |

**Distribuição de severidade:**

| Severidade 4 | Severidade 3 | Severidade 2 | Severidade 1 |
|:---:|:---:|:---:|:---:|
| 1 | 4 | 4 | 1 |

**Prioridade máxima antes do protótipo hi-fi:** HE-P01 (catastrófico), HE-P02, HE-P03, HE-P04, HE-P05.

---

## Parte 2 — Cognitive Walkthrough (Percurso Cognitivo)

### Método

Para cada ação do usuário em um fluxo, responder as 4 perguntas prescritas por Wharton et al. (1994) / NNGroup:

1. **O usuário vai tentar atingir o resultado correto?** (intenção correta)
2. **O usuário vai perceber que a ação correta está disponível?** (visibilidade)
3. **O usuário vai associar a ação ao resultado desejado?** (mapeamento semântico)
4. **Após executar a ação, o usuário vai perceber que está progredindo?** (feedback)

**Resposta positiva** (`✅`) = não há problema de learnability neste passo.
**Resposta negativa** (`❌`) = problema identificado — registrar severidade e recomendação.

---

### Walkthrough — Fluxo 2: Envio do Relatório Mensal (Sakura Haruno)

**Persona:** Sakura Haruno — bolsista de primeiro mês, nunca enviou relatório pelo UFCA Connect.
**Objetivo:** Enviar o relatório mensal de atividades antes do prazo.
**Pré-condição:** Sakura está logada no dashboard do UFCA Connect.

| Passo | Ação esperada | P1: Intenção correta? | P2: Visibilidade? | P3: Mapeamento? | P4: Feedback? | Problema / Recomendação |
|---|---|:---:|:---:|:---:|:---:|---|
| 1 | Clicar no banner "Prazo em 3 dias — Enviar relatório" | ✅ Motiva corretamente | ✅ Banner em destaque no dashboard | ✅ Rótulo claro | ✅ Abre tela de relatório | — |
| 2 | Clicar em "Lançar atividade" para registrar horas | ✅ Necessidade óbvia | ⚠️ Botão pode não estar em destaque se Sakura já está no formulário | ✅ Rótulo descritivo | ✅ Abre formulário | Verificar se CTA "Lançar atividade" é visível sem rolagem (HE-P07) |
| 3 | Selecionar data retroativa no seletor de datas | ✅ Precisa registrar dias passados | ✅ Seletor de data visível | ⚠️ Usuário novo pode não saber que retroatividade é permitida | ✅ Data selecionada | Adicionar hint "Datas do período do vínculo são permitidas" (HE-P10) |
| 4 | Preencher campo "Horas" | ✅ Campo visível no formulário | ✅ Campo de horas presente | ✅ Rótulo "Horas trabalhadas" claro | ✅ Valor aceito | — |
| 5 | Clicar "Salvar atividade" | ✅ | ✅ Botão visível | ✅ | ✅ Card da atividade aparece na lista | — |
| 6 | Clicar "Gerar e enviar relatório" | ✅ Objetivo final | ⚠️ Se o CTA for pequeno ou estiver no rodapé, Sakura pode não encontrar | ✅ Rótulo descritivo | ⚠️ Sem tela de confirmação, não sabe se enviou ou só salvou | **Problema:** CTA deve ser primário e visível; tela de confirmação obrigatória antes do envio (HE-P05) |
| 7 | Revisar resumo na tela de confirmação | ✅ Confirma antes de enviar | ✅ Resumo visível | ✅ Contexto de confirmação claro | — | — |
| 8 | Clicar "Confirmar envio" | ✅ | ✅ Botão primário em destaque | ✅ | ✅ Tela de sucesso + status "Aguardando aprovação" | — |

**Problemas identificados no walkthrough:**

| ID | Passo | Pergunta | Problema | Severidade | Recomendação |
|---|---|---|---|:---:|---|
| CW-01 | 3 | P3 | Usuário novo pode não saber que data retroativa é permitida | 2 | Hint contextual "Todas as datas do seu período de vínculo são aceitas" |
| CW-02 | 6 | P2 | CTA "Gerar e enviar relatório" pode não ser visível sem rolagem | 3 | CTA fixo no rodapé da tela ou banner flutuante ao completar todas as atividades |
| CW-03 | 6 | P4 | Sem tela de confirmação, usuário não distingue "salvo" de "enviado" | 4 | Tela de confirmação obrigatória com resumo antes do envio final (HE-P05) |

---

### Walkthrough — Fluxo 1: Primeira Interação com o Assistente com IA (Sakura Haruno)

**Persona:** Sakura Haruno — bolsista de primeiro mês, nunca usou o Assistente com IA.
**Objetivo:** Descobrir qual é o prazo de submissão do relatório PROCULT sem sair do sistema.
**Pré-condição:** Sakura está no Dashboard Geral (T2), autenticada.

| Passo | Ação esperada | P1: Intenção correta? | P2: Visibilidade? | P3: Mapeamento? | P4: Feedback? | Problema / Recomendação |
|---|---|:---:|:---:|:---:|:---:|---|
| 1 | Clicar no card "Assistente com IA" em T2 | ✅ Quer tirar dúvida institucional | ✅ Card visível no dashboard | ✅ Ícone + rótulo descritivo | ✅ T3 abre | — |
| 2 | Ler o tutorial contextual (UC08 — primeiro acesso) | ✅ Curioso sobre o que o assistente faz | ✅ Tutorial aparece automaticamente | ⚠️ Pode não saber que pode dispensar | ✅ Progresso visual exibido | Indicar claramente o botão "Pular tutorial" no início, não apenas ao final |
| 3 | Dispensar ou navegar até o fim do tutorial | ✅ Quer chegar à pergunta | ⚠️ Botão "Pular" pode não ser proeminente | ✅ "Pular" é semanticamente claro | ✅ Tutorial fecha, campo de texto em foco | **CW-04:** Botão "Pular tutorial" deve ter contraste suficiente e posição fixa (não no rodapé) |
| 4 | Digitar a dúvida em linguagem natural no campo de texto | ✅ Campo de entrada visível | ✅ Placeholder com exemplo de pergunta | ⚠️ Usuário novo pode formular de forma muito genérica ("relatório") | ✅ Caracteres aparecem ao digitar | **CW-05:** Placeholder deve conter exemplo real: "Ex.: Qual é o prazo para envio do relatório PROCULT?" (HE-P10) |
| 5 | Pressionar Enter ou clicar em "Enviar" | ✅ | ✅ Botão de envio visível | ✅ | ⚠️ Sem indicador de carregamento, os 3–5s de processamento parecem erro | **CW-06:** Indicador de digitação ("...") ou spinner obrigatório durante o processamento (HE-P04); RNF-DES-02 |
| 6 | Ler a resposta com fonte citada | ✅ | ✅ Resposta visível na conversa | ⚠️ Usuário pode não perceber a fonte citada se estiver em texto corrido | ✅ Resposta completa exibida | Destacar visualmente a fonte: badge "[PROCULT]" em vez de texto corrido |
| 7 | Clicar na fonte citada para verificar (opcional) | ✅ | ⚠️ Link da fonte pode não parecer clicável se não houver sublinhado ou ícone externo | ✅ Clique abre link ou painel de contexto | ✅ Contexto exibido | Usar ícone de link externo ao lado da fonte para indicar que é clicável |

**Problemas identificados no walkthrough:**

| ID | Passo | Pergunta | Problema | Severidade | Recomendação |
|---|---|---|---|:---:|---|
| CW-04 | 3 | P2 | Botão "Pular tutorial" pode não ser proeminente o suficiente | 2 | Posição fixa no canto superior direito desde a primeira tela do tutorial |
| CW-05 | 4 | P3 | Usuário novo pode não saber como formular a pergunta | 2 | Placeholder com exemplo real de pergunta institucional |
| CW-06 | 5 | P4 | Ausência de feedback durante 3–5s de processamento parece erro ou travamento | 3 | Indicador de digitação/spinner obrigatório (alinhado a HE-P04 e RNF-DES-02) |

---

### Template — Cognitive Walkthrough para novos fluxos

> Copiar esta tabela para cada fluxo a avaliar no protótipo de alta fidelidade.

**Fluxo:** _______________
**Persona:** _______________
**Objetivo:** _______________
**Pré-condição:** _______________

| Passo | Ação esperada | P1 | P2 | P3 | P4 | Problema / Recomendação |
|---|---|:---:|:---:|:---:|:---:|---|
| 1 | | | | | | |
| 2 | | | | | | |

---

## Parte 3 — Verificação de Consistência entre Artefatos

Verificação cruzada: os artefatos produzidos são internamente consistentes?

| Verificação | Status | Observação |
|---|---|---|
| Todas as US Must Have cobertas em pelo menos um wireframe/wireflow | ✅ | Wireflow de Antônio disponível: D1–D5 cobrem 37/40 US; 3 restantes (US06, US20, US37) cobertas no UCD (UC07, UC19/21) |
| Todas as dores do Mapa de Jornada têm oportunidade mapeada para um fluxo | ✅ | Verificado nas tabelas de rastreabilidade dos dois mapas |
| Todas as oportunidades do Mapa de Jornada mapeadas para uma US | ✅ | Colunas US nas tabelas de rastreabilidade preenchidas |
| Todas as US mapeadas no Service Blueprint têm wireframe/tela correspondente | ✅ | Wireflow cobre P1; protótipo hi-fi v1.1 implementa T1–T21, cobrindo 38/40 US |
| Service Blueprint consistente com BPMN P1 | ✅ | Seção de rastreabilidade do Blueprint confirma alinhamento |
| Personas dos fluxos do protótipo correspondem às personas das US | ✅ | Verificado em `pesquisa/prototipos.md` |
| RNF de desempenho (DES-02: ≤3s/≤5s) verificável no protótipo | ✅ | Indicador de digitação (1,2–1,8s) implementado em T3 (Fluxo 1); timeout de 3 s documentado em `pesquisa/prototipos.md` § Fluxos |
| RNF de acessibilidade (RNF-ACE-01: WCAG 2.1 AA) verificável no protótipo | ⚠️ | Contraste `--ink` (#0F2745) sobre fundo: 13,5:1 ✅ · `--primary` (#1555A0) sobre branco: 7,4:1 ✅ · `--muted` corrigido de #6B82A0 (3,9:1 ❌) para #52698A (5,6:1 ✅) · `aria-label` adicionado aos botões de ícone do navbar (🔔 👤) · Verificação completa de ARIA em toda a aplicação pendente |
| Casos de uso descritivos consistentes com User Stories | ✅ | UC01–UC28 mapeados; RNA07 (UC04), RNA08 (UC12) e RNA09 (UC15) formalizadas em v1.1 — [Regras de Negócio e RNF](pesquisa/regras-rnf) |
| Diagramas de fluxo consistentes com BPMN e UCD | ✅ | D1–D5 alinhados com P1–P4 e UC01–UC25; swim lanes pendentes em D3 e D4b para revisão futura |
| Ator Administrador Geral com UCs correspondentes | ✅ | UC26 (Gerenciar Usuários e Permissões) · UC27 (Logs de Auditoria) · UC28 (Parâmetros Globais) especificados no Pacote F — `pesquisa/diagrama-casos-de-uso` e `pesquisa/casos-de-uso-descritivos` |

---

### Correspondência US (Promessa 04) × UC (Antônio Lô)

Ponte de rastreabilidade entre os User Stories referenciados nos Mapas de Jornada e no Service Blueprint e os Casos de Uso descritivos.

| User Story | Oportunidade / Fluxo | Caso de Uso | Passo / Regra |
|---|---|---|---|
| US07 | Retroatividade de datas no lançamento | UC09 — Registrar e Enviar Relatório | Passo 3 + RNA01 |
| US08 | Notificação de aprovação/devolução com texto | UC10 — Aprovar ou Devolver Relatório | Pós-condição; FA1 |
| US09 | Linha do tempo de tarefas do período | UC13 — Atualizar e Comentar Progresso | Histórico obrigatório |
| US10 | Alerta de inatividade ao orientador (7 dias) | UC14 — Consultar Dashboard de Vínculos | FA1 |
| US11 | Painel do orientador + notificações automáticas | UC10, UC14 | Pós-condição UC10; fluxo principal UC14 |
| US12 | Geração automática de PDF após aprovação | UC10 — Aprovar ou Devolver Relatório | Pós-condição (RNA04) |
| US13 | Dashboard de status de todos os orientandos | UC14 — Consultar Dashboard de Vínculos | Fluxo principal |
| US30 | Alerta proativo D-3 ao bolsista | UC09 — Registrar e Enviar Relatório | FA1 |
| US31 | Dashboard com prazo em destaque | UC09 (passo 1) + UC14 | Passo 1; fluxo principal |
| US38 | Devolução formal com observação rastreável | UC10 — Aprovar ou Devolver Relatório | FA1 (RNA05) |
| US39 | Validação de horas antes do envio | UC09 — Registrar e Enviar Relatório | Passo 5 (RNA03); FE2 |

---

## Parte 4 — Checklist Final de Entrega

> Marcar cada item antes da submissão da Promessa 04.

### Mapa de Jornada
- [x] Duas personas cobertas (Sakura + Kakashi)
- [x] Colunas obrigatórias: etapa · ação · pensamento · emoção · ponto de dor · oportunidade · canal
- [x] Curva emocional com momentos críticos identificados
- [x] Rastreabilidade de oportunidades → US
- [x] Visão comparativa entre personas
- [x] Dores rastreadas a entrevistas (E2, E4)
- [x] 8 etapas por mapa — Sakura: 8 ✅; Kakashi: 9 (etapa 9 cobre visão geral do painel do orientador — US13; desvio documentado da recomendação NNGroup)

### Service Blueprint
- [x] 5 camadas horizontais por etapa
- [x] 3 linhas estruturais documentadas
- [x] Pontos de falha marcados com distinção estado atual × estado futuro
- [x] Rastreabilidade Blueprint × Mapa de Jornada × BPMN
- [x] Diagrama visual gerado — SVG em `uploads/service-blueprint-visual.svg`, referenciado na página do blueprint

### Artefatos de Software (Promessa 03 — Antônio Lô)
- [x] Diagrama de Casos de Uso — 6 diagramas (Visão Geral + Pacotes A–E), 9 atores, 25 UCs — [`pesquisa/diagrama-casos-de-uso`](pesquisa/diagrama-casos-de-uso)
- [x] Casos de Uso Descritivos — 25 UCs no formato Cockburn com fluxos, regras e relações — [`pesquisa/casos-de-uso-descritivos`](pesquisa/casos-de-uso-descritivos)
- [x] Diagrama de Fluxo de Interação — 5 diagramas (D1–D5) com notação Blueprint Functionalist e regras de negócio — [`pesquisa/diagrama-fluxo-interacao`](pesquisa/diagrama-fluxo-interacao)
- [x] Matriz de Rastreabilidade — 40 US + 25 RNF × 6 artefatos; análise de cobertura — [`pesquisa/matriz-rastreabilidade`](pesquisa/matriz-rastreabilidade)
- [x] UCs do Administrador Geral — UC26 · UC27 · UC28 especificados no Pacote F (v1.1)
- [x] RNA formal para UC04 (RNA07 — fallback SIGAA), UC12 (RNA08 — campos obrigatórios kanban), UC15 (RNA09 — retenção e notificação de mensagens)
- [ ] Swim lanes em D3 (vínculos) e D4b (inscrição/certificação)

### Protótipos de Alta Fidelidade
- [x] 4 fluxos com interatividade — HTML + Vanilla JS SPA (Claude Artifact v1.1); Figma substituído por implementação web direta
- [x] Design system com componentes e estados — tokens CSS (`--primary`, `--ink`, `--ground`, `--surface`, `--border`, `--success`, `--warn`, `--danger`); tema claro/escuro
- [x] Conteúdo real (não Lorem Ipsum) — dados PIBIC-AF, orientandos, eventos e notícias da UFCA
- [ ] Responsivo mobile (bolsista usa celular — E2) — layout sidebar otimizado para desktop; mobile pendente
- [x] Link navegável publicado em `pesquisa/prototipos.md` — [Seção 6](pesquisa/prototipos.md) com link para o Artifact

### Validação e Verificação
- [x] Inspeção heurística individual — pré-prototipagem (10 problemas, 1 avaliador)
- [x] Cognitive walkthrough do Fluxo 1 — Assistente IA (7 passos, 3 problemas: CW-04, CW-05, CW-06)
- [x] Cognitive walkthrough do Fluxo 2 — Relatório (8 passos, 3 problemas: CW-01, CW-02, CW-03)
- [ ] Avaliação heurística formal no protótipo hi-fi (3–5 avaliadores independentes — preencher tabela HE-01+)
- [ ] Cognitive walkthrough dos Fluxos 3 e 4
- [ ] Verificação de consistência completa após wireflow e protótipo

---

## Instruções para o que não pode ser feito em Markdown

### Service Blueprint visual (Miro/FigJam)

O blueprint em markdown documenta todas as informações, mas o artefato visual é recomendado para apresentações. Para criar:

```
Claude Code + MCP Miro (se disponível):
  "Crie um service blueprint no Miro com 5 linhas e 8 colunas para o
   cenário de relatório mensal do UFCA Connect, usando os dados de
   pesquisa/service-blueprint.md"

Alternativa manual (Miro gratuito):
  1. Abrir miro.com → template "Service Blueprint"
  2. Usar as 8 etapas deste arquivo como colunas
  3. Preencher linha por linha com os dados de cada camada
  4. Marcar pontos de falha com sticky vermelho
```

### Protótipos de Alta Fidelidade (Figma)

```
Claude Code + MCP Figma (instalar via Figma Plugin):
  Opção 1 — Figma MCP oficial (disponível em 2025):
    claude mcp add figma-mcp
    "Crie telas de alta fidelidade para o Fluxo 2 do UFCA Connect
     seguindo o design system Blueprint Functionalist:
     escala de cinza, bordas 1px, sem arredondamento"

  Opção 2 — Gerar HTML como referência para o Figma:
    "Gere um HTML interativo do dashboard do bolsista com as telas
     de registro de atividade e envio de relatório — vou usar como
     referência para o Figma"

  Opção 3 — MCP Stitch (disponível nesta sessão):
    Usar para gerar telas individuais por prompt em design system
    predefinido, depois exportar para Figma
```
