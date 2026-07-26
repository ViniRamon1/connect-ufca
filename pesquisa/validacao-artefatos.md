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

> Preencher durante a avaliação do protótipo de alta fidelidade.

| ID | Tela / Fluxo | Heurística violada | Descrição do problema | Severidade | Recomendação |
|---|---|---|---|:---:|---|
| HE-01 | — | — | — | — | — |

---

### Avaliação Preliminar — Baseada nos Wireframes Documentados (P3 Etapa 3)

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
| Todas as US Must Have cobertas em pelo menos um wireframe/wireflow | ⏳ | Aguarda wireflow de Antônio para verificação completa |
| Todas as dores do Mapa de Jornada têm oportunidade mapeada para um fluxo | ✅ | Verificado nas tabelas de rastreabilidade dos dois mapas |
| Todas as oportunidades do Mapa de Jornada mapeadas para uma US | ✅ | Colunas US nas tabelas de rastreabilidade preenchidas |
| Todas as US mapeadas no Service Blueprint têm wireframe/tela correspondente | ⏳ | Aguarda protótipo hi-fi |
| Service Blueprint consistente com BPMN P1 | ✅ | Seção de rastreabilidade do Blueprint confirma alinhamento |
| Personas dos fluxos do protótipo correspondem às personas das US | ✅ | Verificado em `pesquisa/prototipos.md` |
| RNF de desempenho (DES-02: ≤3s/≤5s) verificável no protótipo | ❌ | Indicadores de carregamento precisam estar presentes nas telas do assistente |
| RNF de acessibilidade (USA-01: WCAG 2.1 AA) verificável no protótipo | ⏳ | Verificar contraste de cores e atributos ARIA no protótipo hi-fi |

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
- [ ] Diagrama visual gerado (Miro/FigJam) — ver instruções abaixo

### Protótipos de Alta Fidelidade
- [ ] 4 fluxos com interatividade no Figma
- [ ] Design system com componentes e estados
- [ ] Conteúdo real (não Lorem Ipsum)
- [ ] Responsivo mobile (bolsista usa celular — E2)
- [ ] Link navegável publicado em `pesquisa/prototipos.md`

### Validação e Verificação
- [x] Avaliação heurística preliminar (10 problemas identificados nos wireframes)
- [x] Cognitive walkthrough do Fluxo 2 (8 passos, 3 problemas identificados)
- [ ] Avaliação heurística completa no protótipo hi-fi (preencher tabela HE-01+)
- [ ] Cognitive walkthrough dos Fluxos 1, 3 e 4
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
