# Roteiro de Slides — UFCA Connect

> Para Antônio Lô implementar no Canva  
> Baseado no Relatório Técnico v2.0.0  
> Equipe 11 · 2026.1

---

**Legenda dos marcadores:**

- `[MESMO]` — conteúdo não mudou, slide existente está correto
- `[ATUALIZADO]` — conteúdo expandido/corrigido no relatório v2.0.0; revisar o slide
- `[NOVO]` — slide que não existia antes; criar do zero

---

## Slide 1 — Capa `[MESMO]`

**Título:** UFCA Connect  
**Subtítulo:** Trabalho Prático I — Engenharia de Requisitos e IHC · Marco 01  
**Equipe:** Antônio Lô · Vinicius Ramon  
**Rodapé:** UFCA · 2026.1

---

## Slide 2 — Agenda `[ATUALIZADO]`

Lista de seções (reordenar se necessário para bater com os slides):

1. Introdução e Questão de Pesquisa
2. Caracterização do Problema
3. Metodologia DCU
4. Resultados das Entrevistas
5. Personas — PATHY 4.1 + CHATY 2.0
6. Mapa de Empatia
7. Mapa de Jornada ← **(novo item na agenda)**
8. HTA — Análise Hierárquica de Tarefas
9. Storyboard
10. Requisitos — US · BPMN · Regras de Negócio · RNF
11. Protótipos e Wireflow
12. Conclusão

> **O que mudou:** adicionado "Mapa de Jornada" como item separado de Personas.

---

## Slide 3 — Introdução `[MESMO]`

**Título:** O que é o UFCA Connect?

- Plataforma integrada para a comunidade acadêmica da UFCA
- Centraliza: gestão de vínculos · eventos · comunicação · editais
- Framework: **Design Centrado no Usuário (DCU)** — Barbosa e Silva, 2010

---

## Slide 4 — Questão de Pesquisa `[MESMO]`

**Título:** Questão de Pesquisa

> *"Como uma solução interativa centrada no usuário e apoiada por um agente conversacional baseado em texto pode ajudar estudantes, professores e servidores da UFCA a navegar pela vida acadêmica, gerenciar vínculos institucionais e descobrir oportunidades acadêmicas de forma centralizada?"*

---

## Slide 5 — Caracterização do Problema `[ATUALIZADO]`

**Título:** O Ecossistema Fragmentado

Tabela resumida (5 linhas):

| Situação | Perfil | Consequência |
|---|---|---|
| Bolsistas usam Excel + SIGAA sem integração | Bolsista | Bolsa bloqueada por pendência invisível |
| Orientadores acompanham por WhatsApp | Orientador | Sem rastreabilidade de orientandos |
| Servidores cobram relatórios manualmente | Gestor | Retrabalho semanal |
| Editais descobertos via Instagram | Calouro | Período letivo perdido |
| Canal de e-mail sem filtro por área | Orientador | Editais críticos perdidos |

**Quote de destaque (caixa separada):**
> *"A informação existe. O problema é que ninguém sabe onde ela está."*

> **O que mudou:** tabela reformulada com a coluna de consequência mais explícita; quote adicionado.

---

## Slide 6 — Consequências Concretas `[NOVO]`

**Título:** Quando a Fragmentação Tem Custo Real

Dois casos documentados nas entrevistas:

- **E1 — Calouro:** perdeu **um período letivo inteiro** por prazo de matrícula não comunicado em nenhum canal oficial
- **E2 — Bolsista:** teve o **pagamento da bolsa suspenso** por pendência não registrada pela PRPI, sem notificação prévia

**Subtítulo:** O problema não é de usabilidade — é de ausência de feedback automático do sistema.

---

## Slide 7 — Metodologia DCU `[ATUALIZADO]`

**Título:** Metodologia — Design Centrado no Usuário

Tabela das 5 etapas:

| Etapa | Atividade | Artefatos |
|---|---|---|
| 1 | Entrevistas com 4 perfis | Análise · Onion Model · Benchmarking |
| 2 | Modelagem de tarefas | HTA · Storyboard (9 quadros) |
| 3 | Especificação de requisitos | 40 US · 4 BPMNs · Rastreabilidade 40×9 |
| 4 | Personas e empatia | 6 Personas · Mapa de empatia · Mapa de jornada |
| 5 | Prototipagem | Wireflow (7 telas) |

> **O que mudou:** etapa 3 agora mostra "40 US" (eram 37) e "40×9" na matriz; etapa 4 inclui "Mapa de jornada".

---

## Slide 8 — Entrevistas — Visão Geral `[ATUALIZADO]`

**Título:** 4 Entrevistas · 4 Perfis

Tabela:

| ID | Perfil | Conduzida por |
|---|---|---|
| E1 | Estudante Calouro — Engenharia de Software | Vinicius Ramon |
| E2 | Bolsista PIBIC-AF/FUNCAP | Vinicius Ramon |
| E3 | Servidor PROCULT — Gestor de Bolsistas | Vinicius Ramon |
| E4 | Professor Orientador — 3 projetos / 20+ voluntários | Antônio Lô |

Metodologia: semiestruturada · 4 dimensões temáticas · survey quantitativo por perfil

> **O que mudou:** "conduzida por" agora atribui corretamente E4 a Antônio Lô.

---

## Slides 9–12 — Um slide por entrevista `[ATUALIZADO]`

Criar **4 slides individuais**, um por entrevista. Estrutura de cada:

**Título:** E[N] — [Perfil]

- **Contexto:** ferramentas utilizadas hoje
- **Episódio crítico:** o pior caso documentado
- **Quote direto** do entrevistado (caixa de destaque)
- **Padrões identificados** (3 bullets)
- **Survey:** ferramentas usadas · dificuldade (1–5) · impacto IA

**Dados por entrevista:**

### Slide 9 — E1 · Calouro
- Ferramentas: SIGAA · site UFCA · Instagram · amigos
- Episódio: período letivo perdido por prazo não comunicado
- Quote: *"A coordenação não me ajudou em nada, pelo contrário, todas as vezes que eu ia entregar o formulário eles explicavam apenas um dos erros."*
- Survey: 3–4 ferramentas · dificuldade 3/5 · impacto IA moderado

### Slide 10 — E2 · Bolsista
- Ferramentas: Trello · WhatsApp · bloco de notas · SIGAA
- Episódio: bolsa bloqueada por pendência não registrada pela PRPI
- Quote: *"O estresse burocrático é só para quando tem um BO na PRPI, porque você só recebe bolsa se não tiver nenhuma pendência."*
- Survey: 5+ ferramentas · impacto IA altíssimo

### Slide 11 — E3 · Servidor PROCULT
- Ferramentas: WhatsApp · planilha Excel · SIGAA
- Episódio: cobranças manuais toda segunda-feira; histórico impossível de reconstruir
- Quote: *"Se o sistema me avisasse automaticamente quando um bolsista não entregou o relatório semanal, eu já conseguiria agir antes de virar um problema maior."*
- Survey: 3–4 ferramentas · impacto IA altíssimo

### Slide 12 — E4 · Orientador
- Ferramentas: Informe UFCA (e-mail) · SIGAA · sites das pró-reitorias
- Episódio: 20+ voluntários sem visibilidade; campo de horas esquecido gera devoluções evitáveis
- Quote: *"Você tem uma base distribuída, cheia de informação, com vários locais, mas não é nada integrado."*
- Survey: 3–4 ferramentas · dificuldade 1/5 (máximo) · impacto IA moderado

> **O que mudou:** quotes diretos adicionados; dados do survey incluídos por slide.

---

## Slide 13 — Padrão Transversal `[NOVO]`

**Título:** Padrão Identificado em Todos os Perfis

Tabela de recorrência:

| Padrão | E1 | E2 | E3 | E4 |
|---|:---:|:---:|:---:|:---:|
| Fragmentação de ferramentas (3+) | ✓ | ✓ | ✓ | ✓ |
| Descoberta tardia de editais | ✓ | ✓ | — | ✓ |
| Comunicação via WhatsApp sem rastreamento | — | ✓ | ✓ | — |
| Ausência de histórico organizado | — | ✓ | ✓ | ✓ |
| Pendências invisíveis gerando bloqueios | — | ✓ | ✓ | ✓ |
| Sobrecarga do canal institucional | — | — | — | ✓ |

**Síntese (destaque):** Causa raiz comum: **ausência de feedback automático do sistema**

---

## Slide 14 — Benchmarking `[ATUALIZADO]`

**Título:** Benchmarking — O que o Mercado Oferece

Tabela compacta (5 linhas):

| Funcionalidade | Referências | Diferencial UFCA Connect |
|---|---|---|
| Assistente com IA | Intercom · Notion AI | Domínio acadêmico nativo (pró-reitorias, editais) |
| Gestão de tarefas | Linear · Asana | Aprovação hierárquica orientador com alerta automático |
| Relatório de atividades | Clockify · Harvest | Geração automática do relatório final |
| Gestão de eventos | Sympla · Eventbrite | Certificado automático pós-QR Code |
| Feed institucional | LinkedIn · Slack | Filtrado por vínculo ativo e pró-reitoria |

**Conclusão:** Nenhum sistema cobre o ciclo completo do vínculo acadêmico com contexto institucional nativo.

> **O que mudou:** tabela reformulada com coluna "Diferencial" mais explícita e síntese adicionada.

---

## Slide 15 — Personas — Visão Geral `[ATUALIZADO]`

**Título:** 6 Personas — PATHY 4.1 + CHATY 2.0

Tabela resumida:

| Persona | Perfil | Base |
|---|---|---|
| Naruto Uzumaki | Calouro · ES | E1 |
| Sakura Haruno | Bolsista PIBIC-AF | E2 |
| Iruka Umino | Gestor de Bolsistas | E3 |
| Kakashi Hatake | Professor Orientador | E4 |
| Shizune | Secretária de Atendimento | Papel |
| Tenten | Organizadora de Eventos | Papel |

Metodologias: **PATHY 4.1** (perfil narrativo) · **CHATY 2.0** (comportamento de comunicação)

> **O que mudou:** CHATY 2.0 agora aparece explicitamente ao lado do PATHY 4.1.

---

## Slides 16–19 — Fichas de Personas `[ATUALIZADO]`

Criar **4 slides** para as 4 personas com entrevista (ou 2 slides com 2 personas cada):

Estrutura por persona:
- **Nome + idade + perfil**
- **Ferramentas atuais** (lista rápida)
- **Pontos de dor** (2–3 bullets)
- **Objetivos** (2–3 bullets)
- **CHATY** — estilo de comunicação com o bot (1 linha)

**Destaque visual:** ícone ou avatar representando o perfil

> **O que mudou:** seção CHATY adicionada em cada persona — mostrar como cada perfil interage com o assistente conversacional.

---

## Slide 20 — Mapa de Empatia `[NOVO]`

**Título:** Mapa de Empatia — Comparativo entre Perfis

Tabela 6 linhas × 4 colunas (Naruto / Sakura / Iruka / Kakashi):

| Dimensão | Naruto | Sakura | Iruka | Kakashi |
|---|---|---|---|---|
| Pensa e sente | Perdido nos processos | Sob pressão de pendências | Carrega conformidade sozinho | Sobrecarregado de informação dispersa |
| Vê | Formulários recusados parcialmente | Trello e WhatsApp como workaround | Planilha desatualizada e SIGAA manual | Informe UFCA com dezenas de e-mails |
| Ouve | Dicas inconsistentes de amigos | WhatsApp da orientadora | Avisos de relatório atrasado | Aluno lembrando de aprovação pendente |
| Diz e faz | Vai ao site → pergunta a amigos → vai presencialmente | Usa Trello + anota horas + WhatsApp | Cobra via WhatsApp; SIGAA por bolsista | Delega ao estudante líder informal |
| Pontos de dor | Prazo não comunicado | Pendências bloqueiam bolsa | Cobranças sem rastreamento | Canal sobrecarregado sem filtro |
| Ganhos esperados | Orientação passo a passo | Alertas antecipados + status visível | Dashboard único + alertas automáticos | Feed filtrado + dashboard de orientandos |

---

## Slide 21 — Mapa de Jornada `[NOVO]`

**Título:** Mapa de Jornada — Sakura · Entrega do Relatório Mensal

Mostrar linha do tempo com 6 momentos-chave:

1. **Descoberta do prazo** → via WhatsApp da orientadora (reativo) → Solução: alerta automático 3 dias antes
2. **Consulta do prazo** → SIGAA sem destaque → Solução: badge com dias restantes
3. **Lançamento de horas** → bloco de notas externo → Solução: lançamento retroativo integrado
4. **Preenchimento** → campo de horas esquecido → Solução: validação obrigatória com mensagem descritiva
5. **Espera pela aprovação** → WhatsApp como canal "oficial" → Solução: canal formal integrado
6. **Confirmação de pagamento** → pendências só detectadas no bloqueio → Solução: status em destaque no dashboard

**Curva emocional:** dois vales — etapas 1–2 (ansiedade) e etapas 5–6 (frustração máxima)

---

## Slide 22 — HTA — Visão Geral `[ATUALIZADO]`

**Título:** HTA — Análise Hierárquica de Tarefas

Dois objetivos analisados:

- **HTA 1A:** Rotina completa de bolsas — Sakura · 4 subtarefas (semanal / diário / mensal)
- **HTA 1B:** Ciclo de eventos — Tenten / Naruto · 4 fases (antes / inscrição / no dia / pós)
- **HTA 2A:** Interação com o Assistente — Capturar > Processar > Agir
- **HTA 2B:** Feed institucional — Configurar > Consumir > Agir

> **O que mudou:** HTAs agora têm planos numerados explícitos (semanal/diário/mensal) e rastreabilidade por persona. Criar diagrama visual de árvore para pelo menos HTA 1A.

---

## Slide 23 — Storyboard `[ATUALIZADO]`

**Título:** Storyboard — 9 Quadros

Dividir em dois blocos visuais:

**Estado atual (4 quadros):**
1. 📋 Sakura no labirinto burocrático
2. 🚪 "Mande por e-mail" — Kakashi no corredor
3. 👨‍🏫 20+ voluntários sem visibilidade
4. 💬 WhatsApp como canal oficial: e-mail mudou, anexo não visto

**Ponto de virada + estado futuro (5 quadros):**
5. ✨ O UFCA Connect chega
6. 🤖 Kakashi: "Cria tarefa Revisão Bibliográfica para a Sakura, prazo sexta" → assistente executa
7. 📱 Sakura registra horas pelo celular na biblioteca
8. ✅ Card move para "Concluído" — sem Excel, sem e-mail
9. 🎯 Kakashi consulta pendências → resposta: **0**

> **O que mudou:** quadros 6–9 agora têm rastreabilidade explícita às US (US01·US04·US07·US08·US09·US11·US32).

---

## Slide 24 — User Stories — Visão Geral `[ATUALIZADO]`

**Título:** 40 User Stories — Priorização MoSCoW

Pizza/gráfico ou tabela de distribuição:

| Prioridade | Qtd | % |
|---|---|---|
| Must Have | 24 | 60% |
| Should Have | 14 | 35% |
| Could Have | 2 | 5% |
| Won't Have | 0 | 0% |

Módulos: Assistente com IA · Gestão de Vínculos · Gestão de Eventos · Noticiário · Perfil

> **O que mudou:** total subiu de 37 para **40 US** (US38, US39, US40 adicionadas); distribuição MoSCoW revisada.

---

## Slide 25 — US Exemplo — Must Have `[ATUALIZADO]`

**Título:** User Story — Exemplo Must Have

**US01 — Consulta Institucional via Assistente** (Must Have)

```
DADO QUE o estudante está logado
QUANDO digita "Quais documentos preciso para auxílio moradia da PRAE?"
ENTÃO o assistente retorna a lista, o prazo vigente e o link da PRAE
E a resposta é exibida em até 3 segundos
```

**US39 — Validação de Horas antes do Envio** (Must Have)
```
DADO QUE o bolsista tenta enviar o relatório com campo de horas vazio
QUANDO confirma o envio
ENTÃO o sistema bloqueia e exibe: "Preencha o total de horas antes de enviar"
```

> **O que mudou:** US39 é nova (adicionada com base em E4 — campo esquecido com frequência).

---

## Slide 26 — BPMN `[MESMO]`

**Título:** BPMN — 4 Processos Modelados

Tabela:

| Processo | Atores | Fluxo principal |
|---|---|---|
| P1 — Relatório de Atividades | Bolsista · Orientador · PROCULT · Sistema | Rascunho → Enviado → Aprovado → PDF gerado |
| P2 — Interação com Assistente | Usuário · Assistente · Secretário | Pergunta → Processa → Responde ou Escala |
| P3 — Inscrição em Evento | Participante · Organizador · Sistema | Inscrição → QR Code → Check-in → Certificado |
| P4 — Criação de Evento | Organizador · Aprovador · Sistema | Criação → Publicação no feed |

---

## Slide 27 — Regras de Negócio `[ATUALIZADO]`

**Título:** 21 Regras de Negócio — 4 Módulos

Distribuição visual (pode ser 4 blocos coloridos ou tabela):

| Módulo | Sigla | Qtd | Exemplos |
|---|---|---|---|
| Assistente com IA | RNI | 5 | Domínio restrito · Escalonamento com protocolo · Fonte obrigatória |
| Gestão de Vínculos | RNA | 6 | Período de vínculo · Aprovação hierárquica · Devolução com observação mínima |
| Gestão de Eventos | RNE | 5 | QR único · Vagas controladas · 48h na lista de espera |
| Noticiário | RNN | 5 | Feed filtrado por perfil · Prazo crítico em destaque · Alertas segmentados |

> **O que mudou:** regras agora têm condição e consequência formalizadas; RNN01–05 substituem a versão anterior mais genérica.

---

## Slide 28 — RNF `[ATUALIZADO]`

**Título:** 25 Requisitos Não Funcionais — 6 Categorias

Tabela ou gráfico de barras:

| Categoria | Qtd | Critérios principais |
|---|---|---|
| Segurança (SEG) | 7 | LGPD · RBAC · TLS 1.2+ · Log de auditoria |
| Desempenho (DES) | 6 | ≤ 2 s para páginas · ≤ 5 s assistente · 99,5% disponibilidade |
| Confiabilidade (CON) | 3 | RPO ≤ 24 h · Isolamento de módulos |
| Usabilidade (USA) | 3 | Tarefa em ≤ 15 min · Feedback ≤ 1 s |
| Acessibilidade (ACE) | 3 | WCAG 2.1 AA · ARIA · Contraste 4,5:1 |
| Portabilidade (POR) | 3 | 2 versões mais recentes de Chrome/Firefox/Safari/Edge |

> **O que mudou:** cada categoria agora tem critério mensurável explícito. Atualizar o slide se a versão anterior mostrava apenas contagens.

---

## Slide 29 — Rastreabilidade `[ATUALIZADO]`

**Título:** Matriz de Rastreabilidade — 40 US × 9 Fontes

Fontes: E1 · E2 · E3 · E4 · SV (stakeholders) · BM (benchmarking) · HTA · SB (storyboard) · BP (BPMN)

**Resultado:** 100% das Must Have rastreadas a ≥ 2 fontes independentes

Exemplos de rastreabilidade (tabela amostral):

| US | Fontes |
|---|---|
| US01 — Assistente | E1 · E2 · E3 · E4 · HTA · BM |
| US10 — Alerta de inatividade | E3 · E4 · BPMN · Storyboard |
| US39 — Validação de horas | E4 · RNA03 · HTA · BPMN |

> **O que mudou:** matriz agora é 40×9 (era 37×9); coluna E4 consolidada.

---

## Slide 30 — Wireflow `[ATUALIZADO]`

**Título:** Protótipos — Wireflow de Navegação

Inserir imagem: `uploads/wireflow.png`

Tabela das 7 telas:

| Tela | Conteúdo | Elemento de origem |
|---|---|---|
| T1 — Login | E-mail + senha + ENTRAR | Botão ENTRAR |
| T2 — Dashboard | Alerta prazo · 4 módulos | Cards de módulo |
| T3 — Assistente | Input · resposta com fonte · escalamento | — |
| T4 — Dashboard Bolsista | 42h/80h · kanban · canal orientador | Botão Canal Orientador |
| T5 — Dashboard Orientador | Contadores · lista com badge de status | — |
| T6 — Gestão de Eventos | Cards de evento + botão Inscrever-se | — |
| T7 — Noticiário | Feed filtrado · badge URGENTE | — |

> **O que mudou:** wireflow redesenhado — setas agora partem dos botões/cards específicos dentro das telas, não das bordas dos containers. Arquivo-fonte: `uploads/wireflow.drawio`.

---

## Slide 31 — Design System `[NOVO]`

**Título:** Blueprint Functionalist — Decisões de Design

Mostrar paleta e princípios lado a lado:

**Paleta:** `#333333` · `#CCCCCC` · `#F0F0F0` · `#FFFFFF` (apenas grayscale)

**Princípios:**
- Bordas 1px sem sombra — profundidade por espessura
- Cantos 0px — sem arredondamento
- Imagens: retângulos com × (placeholder técnico)
- Fundo: cinza neutro referência de planta baixa técnica

**Rastreabilidade de 3 decisões:**
- Alerta de prazo no topo → E1: período perdido por prazo não comunicado
- Badge verde/vermelho por orientando → E4: 20+ sem visibilidade
- Botão Canal Orientador em T4 → E2: WhatsApp sem histórico formal

---

## Slide 32 — Conclusão `[ATUALIZADO]`

**Título:** Conclusão — O que Entregamos

**Problema identificado:** ausência de feedback automático em processos com consequências financeiras e acadêmicas graves

**Solução especificada:** UFCA Connect — 4 módulos integrados

**Artefatos entregues:**
- 40 User Stories · 21 Regras de negócio · 25 RNFs
- 4 BPMNs · Matriz 40×9
- 6 Personas PATHY + CHATY · Mapa de empatia · Mapa de jornada
- 2 HTAs · Storyboard 9 quadros
- 7 wireframes + wireflow redesenhado

**Próximos passos:** testes de usabilidade com E1–E4 sobre o protótipo hi-fi · especificação técnica da integração SIGAA · implementação do MVP

> **O que mudou:** conclusão atualizada para 40 US (era 37) e lista de artefatos expandida com Mapa de Jornada.

---

## Slide 33 — Referências `[ATUALIZADO]`

**Título:** Referências

- BARBOSA, S. D. J.; SILVA, B. S. **Interação Humano-Computador**. Elsevier, 2010.
- FERREIRA, B. et al. **PATHY 4.1**. Anais IHC, 2022.
- FERREIRA, B. et al. **CHATY 2.0**. Anais IHC, 2023.
- PRESSMAN, R. S.; MAXIM, B. **Engenharia de Software: Uma Abordagem Profissional**. 8. ed. AMGH, 2016.
- SOMMERVILLE, I. **Engenharia de Software**. 10. ed. Pearson, 2019.
- BRASIL. **Lei n. 13.709/2018 — LGPD**. 2018.
- W3C. **WCAG 2.1** — tradução para PT-BR. 2020.
- OMG. **BPMN Versão 2.0**. 2011.

> **O que mudou:** referências em inglês removidas; todas em português brasileiro (ABNT).

---

## Slide 34 — Encerramento `[MESMO]`

**Título:** Obrigado

- UFCA Connect — Equipe 11
- Antônio Lô · Vinicius Ramon
- Engenharia de Requisitos e IHC · 2026.1

---

## Resumo das Alterações para Antônio

| Tipo | Slides |
|---|---|
| Criar do zero | 6 (Consequências Concretas) · 13 (Padrão Transversal) · 20 (Mapa de Empatia) · 21 (Mapa de Jornada) · 31 (Design System) |
| Revisar conteúdo | 2 (Agenda) · 5 (Problema) · 7 (Metodologia) · 8 (Entrevistas geral) · 9–12 (quotes + survey) · 14 (Benchmarking) · 15 (Personas geral) · 16–19 (CHATY) · 22 (HTA) · 23 (Storyboard) · 24–25 (US) · 27–29 (Regras/RNF/Rastreabilidade) · 30 (Wireflow) · 32 (Conclusão) · 33 (Referências) |
| Sem alteração | 1 (Capa) · 3 (Introdução) · 4 (Questão de Pesquisa) · 26 (BPMN) · 34 (Encerramento) |
