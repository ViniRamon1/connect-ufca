# Relatório Técnico — UFCA Connect

> Trabalho Prático I — Marco 01 · Relatório Técnico Final (v1.0.0)
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos e IHC · 2026

---

## 1. Introdução

A Universidade Federal do Cariri (UFCA) concentra uma comunidade acadêmica com perfis distintos — estudantes de graduação, bolsistas vinculados a projetos de pesquisa e extensão, professores orientadores e servidores técnico-administrativos — que precisam colaborar continuamente em processos institucionais. Contudo, essa colaboração ocorre hoje de forma fragmentada: cada setor opera com seus próprios canais, formulários e fluxos, resultando em informação dispersa, prazos perdidos e retrabalho sistemático.

O presente relatório documenta o processo de investigação, modelagem e prototipagem do **UFCA Connect**, uma plataforma digital integrada concebida para centralizar a gestão de vínculos acadêmicos, a descoberta de oportunidades e a comunicação institucional na UFCA. O trabalho foi desenvolvido no âmbito da disciplina de Engenharia de Requisitos e Interação Humano-Computador, aplicando metodologia de Design Centrado no Usuário (DCU) ao longo de três promessas de entrega.

### 1.1 Questão de Pesquisa

> Como uma solução interativa centrada no usuário e apoiada por um agente conversacional baseado em texto pode ajudar estudantes, professores e servidores da UFCA a navegar pela vida acadêmica, gerenciar vínculos institucionais e descobrir oportunidades acadêmicas de forma centralizada?

### 1.2 Objetivos

- Identificar e documentar as dores dos diferentes perfis de usuário da UFCA por meio de entrevistas qualitativas
- Especificar requisitos funcionais e não-funcionais a partir das evidências coletadas
- Modelar os processos críticos do sistema em notação BPMN
- Construir personas detalhadas e artefatos de empatia para orientar as decisões de design
- Entregar protótipos de baixa fidelidade com fluxo de navegação documentado e rastreável

---

## 2. Caracterização do Problema

A vida acadêmica na UFCA é operada por meio de um ecossistema não integrado. Cada pró-reitoria — PRPI, PRAE, PROEX, PROCULT — mantém seus próprios canais de comunicação, portais e processos, sem interoperabilidade entre si ou com o SIGAA, sistema acadêmico oficial.

Na prática, o resultado é:

- Bolsistas gerenciam atividades em planilhas Excel enviadas por e-mail e registradas manualmente no SIGAA, sem rastreabilidade entre os dois ambientes
- Orientadores acompanham orientandos por WhatsApp, sem visibilidade consolidada do andamento dos projetos
- Servidores técnico-administrativos realizam cobranças manuais individuais por falta de dashboard centralizado
- Estudantes descobrem editais e oportunidades por canais informais (Instagram, grupos de WhatsApp, avisos em sala) com frequente perda de prazo

> *"A informação existe. O problema é que ninguém sabe onde ela está."* — síntese do problema identificada na análise das entrevistas

Essa fragmentação não é percebida como um problema tecnológico pelos usuários, mas como uma falha de organização institucional. A ausência de um ponto de entrada único para processos, prazos e comunicação gera retrabalho diário e, em casos concretos documentados nas entrevistas, consequências diretas como **perda de período letivo** (E1) e **suspensão de bolsa por pendência não registrada** (E2).

---

## 3. Metodologia de Investigação

A pesquisa seguiu o framework de **Design Centrado no Usuário** (DCU), estruturado em cinco etapas sequenciais:

| Etapa | Atividade | Artefatos produzidos |
|---|---|---|
| 1 | Pesquisa de campo — entrevistas semiestruturadas com 4 perfis | Análise de entrevistas · Onion Model · Benchmarking |
| 2 | Modelagem de tarefas e narrativas | HTA (2 análises) · Storyboard (9 quadros) |
| 3 | Especificação de requisitos | 40 User Stories · 4 BPMNs · Matriz de rastreabilidade 40×9 |
| 4 | Modelagem de personas e empatia | 6 personas PATHY 4.1 + CHATY 2.0 · Mapa de empatia · Mapa de jornada |
| 5 | Prototipagem de baixa fidelidade | Wireflow (7 telas) · Decisões de design rastreadas |

### 3.1 Coleta de Dados — Entrevistas

Foram conduzidas quatro entrevistas semiestruturadas com roteiros organizados em quatro dimensões: (1) fluxo atual de trabalho, (2) pontos de dor e fricção, (3) canais de comunicação utilizados e (4) visão do sistema ideal. Os roteiros foram adaptados por perfil para garantir relevância das perguntas ao contexto de cada entrevistado.

| Entrevista | Perfil | Conduzida por | Data |
|---|---|---|---|
| E1 | Estudante calouro · Engenharia de Software | Vinicius Ramon | Jun/2026 |
| E2 | Bolsista ativa · PIBIC-AF/FUNCAP | Vinicius Ramon | Jun/2026 |
| E3 | Servidor técnico-administrativo · PROCULT | Vinicius Ramon | Jun/2026 |
| E4 | Professor orientador · 3 projetos de extensão | Antônio Lô | 17/Jun/2026 |

### 3.2 Análise dos Dados

Os dados coletados foram tratados por análise temática: identificação de padrões recorrentes entre os 4 perfis, extração de citações diretas como evidências e classificação por dimensão de dor (rastreabilidade, visibilidade, comunicação, descoberta). Cada padrão identificado foi posteriormente mapeado às User Stories correspondentes, garantindo rastreabilidade direta entre evidência empírica e requisito especificado.

---

## 4. Resultados das Entrevistas

### 4.1 E1 — Estudante Calouro (Naruto Uzumaki)

O estudante do primeiro semestre relatou ausência total de orientação sequencial para processos acadêmicos. A coordenação de curso fornecia feedback parcial — corrigindo um erro por vez nos formulários — o que gerou múltiplas idas presenciais sem resolução. O evento de maior impacto foi a perda de um período letivo por prazo de matrícula não comunicado oficialmente.

> *"A coordenação não me ajudou em nada, pelo contrário, todas as vezes que eu ia entregar o formulário eles explicavam apenas um dos erros."* (E1)

**Padrões identificados:** dependência de canais informais para descoberta de prazos · ausência de orientação estruturada para calouros · informação de eventos chegando exclusivamente por Instagram.

### 4.2 E2 — Bolsista Ativa (Sakura Haruno)

A bolsista com vínculo vigente descreveu um ecossistema paralelo de ferramentas (Trello pessoal, bloco de notas, WhatsApp, SIGAA) operado simultaneamente sem integração. O episódio mais crítico foi o bloqueio de pagamento por pendência não registrada corretamente pela PRPI, sem notificação prévia.

> *"O estresse burocrático é só para quando tem um BO na PRPI, porque você só recebe bolsa se não tiver nenhuma pendência. Só que às vezes essas pendências ocorrem porque eles não registram no sistema."* (E2)

**Padrões identificados:** comunicação com orientadora via WhatsApp sem rastreabilidade · pendências invisíveis com impacto direto no recebimento · editais descobertos fora do prazo.

### 4.3 E3 — Servidor PROCULT (Iruka Umino)

O servidor responsável pelo acompanhamento de bolsistas demonstrou o problema de rastreabilidade pelo lado institucional. Sem sistema centralizado, a única forma de saber o status dos relatórios era contato individual — por WhatsApp — com cada bolsista. A impossibilidade de reconstruir o histórico quando o relatório final divergia dos mensais representava risco institucional concreto.

> *"Se o sistema me avisasse automaticamente quando um bolsista não entregou o relatório semanal, eu já conseguiria agir antes de virar um problema maior."* (E3)

**Padrões identificados:** cobranças manuais como substituto de automação · ausência de dashboard consolidado · risco de inconsistência histórica entre relatórios mensais e finais.

### 4.4 E4 — Professor Orientador (Kakashi Hatake)

O professor com 3 projetos de extensão simultâneos e mais de 20 voluntários relatou dependência de um estudante-líder informal para fazer o trabalho de acompanhamento que o sistema deveria executar. A entrada de dados no SIGAA era reativa — somente quando lembrado pelo aluno — e o Informe UFCA por e-mail havia se tornado tão sobrecarregado que editais críticos passavam despercebidos.

> *"Seria ótimo, porque a grande dificuldade que a gente tem hoje é filtrar a informação. Você tem uma base distribuída, cheia de informação, com vários locais, mas não é nada integrado."* (E4)

**Padrões identificados:** informação dispersa forçando verificação em múltiplos canais · campo de horas esquecido pelos alunos antes do envio do relatório · ausência de visibilidade consolidada dos orientandos.

### 4.5 Padrão Transversal

A análise cruzada das quatro entrevistas revelou um padrão comum independente de perfil: **ausência de rastreabilidade e feedback automático do sistema**. Em todos os casos, a resposta adaptativa dos usuários foi a mesma — adoção de ferramentas genéricas de terceiros (WhatsApp, planilhas, Trello) como workaround institucional. Essa adaptação resolve o problema imediato mas introduz novos problemas: ausência de histórico formal, risco de perda de informação e desconexão com os processos oficiais.

### 4.6 Benchmarking

Quatro sistemas foram avaliados por funcionalidade: SIGAA, Notion, Trello e Portal do Aluno UFCA. Nenhum cobriu o ciclo completo do vínculo bolsista. O SIGAA, sistema oficial, apresentou lacunas em assistente com IA, feed centralizado de editais e check-in de eventos com QR Code. Os sistemas genéricos (Notion, Trello) carecem de contexto acadêmico nativo — sem noção de bolsa, relatório mensal, orientador ou edital institucional.

---

## 5. Personas

As personas foram construídas com a metodologia **PATHY 4.1** (Ferreira et al.), que organiza o perfil em seções narrativas: Perfil, Ambiente, Tarefas, Habilidades, Yearnings (objetivos) e Pain points (barreiras e frustrações). Para cada persona foi aplicada também a análise **CHATY 2.0**, que mapeia o comportamento de comunicação por canal — identificando o canal preferido, o canal necessário e os gaps entre ambos.

Foram produzidas 6 personas: 4 baseadas diretamente nas entrevistas (E1–E4) e 2 criadas por papel no sistema (Shizune — gestora de TI, Tenten — organizadora de eventos), validadas pelos processos BPMN P3 e P4.

| Persona | Base | Perfil | US-chave |
|---|---|---|---|
| Naruto Uzumaki | E1 | Calouro · Engenharia de Software | US01, US16, US17, US21, US23, US25, US28 |
| Sakura Haruno | E2 | Bolsista PIBIC-AF ativa | US02, US03, US07, US08, US09, US21, US22, US29, US30, US31, US38, US39 |
| Iruka Umino | E3 | Servidor PROCULT | US04, US10, US12, US14, US15 |
| Kakashi Hatake | E4 | Professor orientador | US01, US04, US10, US11, US21, US22, US24, US32, US40 |
| Shizune | Papel | Servidora de Atendimento · Secretaria Acadêmica | US05, US06, US26 |
| Tenten | Papel | Organizadora de eventos · PROEX/PROCULT | US18, US19, US20, US34, US35, US36, US37 |

### 5.1 Mapa de Empatia — Síntese

O mapa de empatia foi construído por persona com os seis quadrantes VEJA · OUÇA · PENSE & SINTA · FALE & FAÇA · DORES · GANHOS, baseado exclusivamente em dados das entrevistas E1–E4. A análise comparativa revela:

- **Naruto e Sakura** (perfis operacionais): emoções dominantes são ansiedade com prazos e frustração com feedback parcial
- **Kakashi e Iruka** (perfis de gestão): emoções dominantes são frustração com retrabalho manual e sensação de impotência diante de ferramentas institucionais inadequadas
- **Ganho universal:** feedback automático do sistema substituindo comunicação informal

---

## 6. Mapa de Jornada

O mapa de jornada foi elaborado para a persona **Sakura Haruno** no cenário de entrega do relatório mensal de atividades — cenário eleito por representar o fluxo de maior frequência e maior impacto emocional negativo documentado nas entrevistas.

A jornada mapeou 10 etapas: desde a lembrança do prazo (comunicada informalmente por WhatsApp) até a confirmação do pagamento sem pendências. Para cada etapa foram documentados: ação, pensamento, emoção, ponto de dor com referência à entrevista de origem, oportunidade de melhoria e canal utilizado.

**Momentos críticos de intervenção:**

| Etapa | Problema atual | Solução proposta | US |
|---|---|---|---|
| Lembrança do prazo | Descoberta reativa via WhatsApp | Alerta automático 3 dias antes | US30 |
| Consulta do prazo | SIGAA sem prazo em destaque | Badge no dashboard com dias restantes | US31 |
| Lançamento de horas | SIGAA bloqueia retroatividade | Seletor com retroatividade total no vínculo | US07 |
| Preenchimento | Campo de horas esquecido | Validação obrigatória antes do envio | US39 |
| Aguarda aprovação | WhatsApp como canal oficial | Canal formal com notificação por e-mail | US08, US38 |

A curva emocional da jornada revela dois vales acentuados: nas etapas 1–2 (descoberta tardia do prazo) e nas etapas 6–7 (espera por resposta sem visibilidade de status). Esses dois pontos concentraram as maiores oportunidades de intervenção do sistema.

---

## 7. Análise Hierárquica de Tarefas

Foram conduzidas duas HTAs com as tarefas de maior recorrência nas entrevistas:

**HTA 1 — Entrega de relatório mensal (Sakura · E2):** análise revelou 11 subtarefas manuais no fluxo atual — reunir horas de planilha, copiar para SIGAA, notificar orientador por WhatsApp, aguardar aprovação sem status. Com o UFCA Connect, 9 dessas 11 subtarefas são automatizadas ou eliminadas.

**HTA 2 — Inscrição em evento (Naruto · E1):** fluxo atual exige descoberta em canal externo (Instagram), acesso a link de inscrição fora do sistema institucional, guarda manual de comprovante e comparecimento sem QR Code integrado. O sistema proposto unifica todos os passos em uma única interface.

### 7.1 Storyboard

O storyboard de 9 quadros narra a transição do estado atual para o estado ideal, protagonizado por Sakura Haruno e Kakashi Hatake. Os quadros 1–4 documentam as dores reais identificadas nas entrevistas: o labirinto burocrático, a comunicação informal nos corredores, a sobrecarga de orientação e o caos de WhatsApp. Os quadros 5–9 demonstram o estado futuro: Kakashi criando tarefas por linguagem natural, Sakura lançando horas pelo celular na biblioteca, kanban atualizado automaticamente, zero pendências.

---

## 8. Requisitos

### 8.1 User Stories — 40 US

As User Stories foram especificadas com priorização MoSCoW e critérios de aceitação em formato Gherkin em português brasileiro. A distribuição por prioridade:

| Prioridade | Qtd | Módulos principais |
|---|---|---|
| Must Have | 24 | Assistente IA · relatório · check-in · feed de editais · notificações |
| Should Have | 14 | Canal de mensagens · painel estratégico · lista de espera · publicação no feed |
| Could Have | 2 | Inscrição em evento pelo card do feed (US25) · prorrogação de relatório (US40) |
| Won't Have | 0 | — |

Todas as 24 Must Have foram rastreadas a pelo menos duas fontes independentes na matriz de rastreabilidade.

### 8.2 BPMN — 4 Processos Modelados

Os processos foram modelados em notação BPMN 2.0 com 4 raias por diagrama, cobrindo os fluxos críticos identificados nas entrevistas:

| Processo | Atores | US cobertas |
|---|---|---|
| P1 — Registro e Aprovação de Relatório | Bolsista · Orientador · PROCULT · Sistema | US07–US15 |
| P2 — Interação com Assistente com IA | Usuário · Assistente · Base de Conhecimento | US01–US04, US29 |
| P3 — Inscrição em Evento | Participante · Organizador · Sistema | US16–US20 |
| P4 — Criação e Publicação de Evento | Organizador · Aprovador · Sistema | US34–US37 |

O processo P1 inclui dois caminhos: o caminho feliz (`rascunho → enviado → aprovado`) e o caminho de exceção (`enviado → devolvido → corrigido → reenviado → aprovado`), com regra de negócio RNI-02 exigindo motivo mínimo de 20 caracteres na devolução.

### 8.3 Regras de Negócio — 21 Regras

As regras foram organizadas em 4 módulos funcionais:

| Módulo | Sigla | Qtd | Exemplo |
|---|---|---|---|
| Assistente com IA | RNI | 5 | RNI-01: domínio restrito ao contexto UFCA |
| Gestão de Vínculos | RNA | 6 | RNA-03: horas validadas antes do envio |
| Gestão de Eventos | RNE | 5 | RNE-01: QR Code único e intransferível por inscrição |
| Noticiário | RNN | 5 | RNN-02: banner URGENTE para prazo < 7 dias |

### 8.4 Requisitos Não-Funcionais — 25 RNFs

Os RNFs foram especificados em 6 categorias, com mapeamento direto às User Stories que os ativam:

| Categoria | Sigla | Qtd | Exemplos-chave |
|---|---|---|---|
| Segurança | RNF-SEG | 7 | TLS 1.2+ · RBAC por perfil · conformidade LGPD · log de auditoria |
| Desempenho | RNF-DES | 6 | SLA 99,5% · resposta geral ≤ 2 s · assistente ≤ 5 s · 500 usuários simultâneos |
| Confiabilidade | RNF-CON | 3 | Recuperação em ≤ 4 h · backup diário (RPO ≤ 24 h) · isolamento de módulos |
| Usabilidade | RNF-USA | 3 | Tarefa principal em ≤ 15 min sem treinamento · feedback visual ≤ 1 s |
| Acessibilidade | RNF-ACE | 3 | WCAG 2.1 nível AA · ARIA em elementos interativos · contraste mínimo 4,5:1 |
| Portabilidade | RNF-POR | 3 | Responsivo em mobile/tablet/desktop · acesso exclusivo via navegador |

### 8.5 Matriz de Rastreabilidade

A matriz de rastreabilidade relaciona as 40 User Stories com 9 fontes de evidência: E1, E2, E3, E4, SV (stakeholders), BM (benchmarking), HTA, SB (storyboard) e BP (BPMN). O resultado: **100% das 24 Must Have** apresentam rastreabilidade a pelo menos 2 fontes independentes, garantindo que nenhum requisito inegociável existe sem evidência empírica.

---

## 9. Protótipos de Baixa Fidelidade

### 9.1 Critérios de Priorização

Os 4 fluxos priorizados foram selecionados por três critérios convergentes: (1) cobertura das User Stories Must Have, (2) resolução das dores centrais das quatro personas com entrevista e (3) cobertura dos 4 processos BPMN modelados. Juntos, cobrem 37 das 40 User Stories especificadas.

### 9.2 Design System — Blueprint Functionalist

Os wireframes adotaram o design system **Blueprint Functionalist**, definido pelos seguintes princípios:

| Característica | Aplicação |
|---|---|
| Paleta | Preto (#333333) · cinza claro (#CCCCCC) · branco (#FFFFFF) exclusivamente |
| Fundo | Cinza neutro (#F0F0F0) — efeito planta baixa |
| Bordas | 1 px sólido para superfícies · 2–4 px para hierarquia |
| Imagens | Retângulos com X de canto a canto (placeholder padrão) |
| Tipografia | Inter — hierarquia por peso e tamanho, sem cor |
| Sombras | Ausentes — profundidade por espessura de borda |
| Cantos | 0 px — sem arredondamento |

A ausência de elementos estéticos é intencional: o wireframe de baixa fidelidade deve comunicar estrutura e hierarquia sem influenciar decisões de estilo visual que pertencem à etapa de alta fidelidade.

### 9.3 Wireflow — 7 Telas

O wireflow documenta o fluxo de navegação entre as 7 telas com dois tipos de seta: sólida (navegação direta) e tracejada (navegação condicional por perfil ou ação contextual).

![Wireflow de Navegação — UFCA Connect](uploads/wireflow.png)

| Tela | Persona | Fluxo |
|---|---|---|
| T1 — Login | — | Entrada única com e-mail @ufca.edu.br |
| T2 — Dashboard Geral | Naruto Uzumaki | Hub de módulos com banner de alerta |
| T3 — Assistente com IA | Sakura Haruno | Chat com card de resposta e fonte rastreável |
| T4 — Dashboard do Bolsista | Sakura Haruno | 42h/80h · kanban 3 colunas · badge de prazo |
| T5 — Dashboard do Orientador | Kakashi Hatake | Lista de orientandos com badge de status |
| T6 — Gestão de Eventos | Naruto Uzumaki | Grid de cards + inscrição direta |
| T7 — Noticiário e Oportunidades | Naruto Uzumaki | Feed com badge URGENTE e filtros por perfil |

A tela T5 utiliza navegação condicional (seta tracejada no wireflow) — só é acessada por usuários com perfil de orientador ativo. A navegação T3 → T4 (Criar tarefa via IA) também é condicional, ativada por contexto de comando no assistente.

### 9.4 Decisões de Design Rastreadas

Todas as decisões de composição das telas foram rastreadas a evidências concretas:

| Decisão | Evidência |
|---|---|
| Alerta de prazo persistente no topo do dashboard | E1: perda de período letivo por prazo não comunicado |
| Notificação automática no painel do servidor | E3: cobranças manuais por WhatsApp toda segunda-feira |
| Canal formal de mensagens orientador–bolsista | E2: comunicação via WhatsApp sem histórico rastreável |
| Resposta do assistente com fonte citada | E2: toda ação precisa de comprovante legível |
| Badge verde/amarelo/vermelho por orientando | E4: sem visibilidade consolidada dos orientandos |
| Validação obrigatória de horas antes do envio | E4: campo esquecido com frequência no SIGAA (US39) |

---

## 10. Conclusão

O trabalho demonstrou que os problemas de comunicação e rastreabilidade na UFCA não são falhas de comportamento dos usuários, mas consequências diretas de um ecossistema institucional não integrado. Os 4 perfis entrevistados desenvolveram as mesmas estratégias de adaptação — WhatsApp, planilhas, Trello — porque as ferramentas oficiais não entregam o que precisam: visibilidade de status, alertas automáticos e rastreabilidade das ações.

O UFCA Connect foi especificado para resolver esse problema de forma sistêmica, não como uma camada adicional de complexidade, mas como substituição dos workarounds informais por um único ponto de entrada institucional. As 40 User Stories, 21 regras de negócio, 25 RNFs e 7 wireframes produzidos neste Marco 01 constituem a base de especificação para a etapa de prototipagem de alta fidelidade e, futuramente, implementação.

A metodologia DCU adotada demonstrou valor concreto: cada decisão de design documentada nas seções anteriores tem rastreabilidade direta a uma evidência de entrevista. Essa rastreabilidade é a principal garantia de que o sistema sendo construído responde a problemas reais, não a suposições.

### 10.1 Limitações

- As entrevistas foram conduzidas com 4 participantes, o que limita a generalização dos achados para outros cursos e campi da UFCA
- O protótipo de baixa fidelidade não foi submetido a teste de usabilidade com os participantes originais
- A integração com SIGAA e sistemas legados não foi especificada em nível técnico neste Marco

### 10.2 Trabalhos Futuros

- Prototipagem de alta fidelidade no Figma com design system visual completo
- Sessões de teste de usabilidade com E1–E4 sobre o protótipo interativo
- Especificação da integração técnica com o SIGAA
- Implementação do MVP (módulo Assistente com IA + Gestão de Vínculo)

---

## Referências

- FERREIRA, B. et al. **PATHY 4.1 — Persona Analysis Template with Hierarchical Yield**. In: Proceedings of the Brazilian Symposium on Human Factors in Computing Systems, 2022.
- FERREIRA, B. et al. **CHATY 2.0 — Channel Analysis Template for Yield**. Anais do IHC, 2023.
- NIELSEN, J.; BUDIU, R. **Mobile Usability**. New Riders, 2013.
- COURAGE, C.; BAXTER, K. **Understanding Your Users: A Practical Guide to User Research Methods**. 2. ed. Morgan Kaufmann, 2015.
- W3C. **Web Content Accessibility Guidelines (WCAG) 2.1**. W3C Recommendation, 2018. Disponível em: https://www.w3.org/TR/WCAG21/
- OMG. **Business Process Model and Notation (BPMN) Version 2.0**. Object Management Group, 2011.
- SHARP, H.; ROGERS, Y.; PREECE, J. **Interaction Design: Beyond Human-Computer Interaction**. 5. ed. Wiley, 2019.

---

## Apêndices

### Apêndice A — Artefatos Produzidos

| Artefato | Arquivo | Promessa |
|---|---|---|
| Análise de entrevistas + benchmarking | `pesquisa/analise-entrevistas.md` | 01 |
| Roteiros de entrevista (E1–E4) | `pesquisa/roteiros-entrevista.md` | 01 |
| Onion Model + stakeholders | `pesquisa/stakeholders.md` | 01 |
| User Stories (US01–US40) | `pesquisa/user-stories.md` | 02 |
| BPMN + rastreabilidade 40×9 | `pesquisa/bpmn-rastreabilidade.md` | 02 |
| HTA + Storyboard | `pesquisa/hta-storytelling.md` | 02 |
| Perfis de usuário | `pesquisa/perfis-usuario.md` | 02 |
| Personas PATHY 4.1 + CHATY 2.0 | `pesquisa/personas-empatia.md` | 03 |
| Mapa de empatia | `pesquisa/mapa-empatia.md` | 03 |
| Mapa de jornada | `pesquisa/jornada-usuario.md` | 03 |
| Regras de negócio + RNF | `pesquisa/regras-rnf.md` | 03 |
| Protótipos + wireflow | `pesquisa/prototipos.md` | 03 |
| Wireflow (fonte draw.io) | `uploads/wireflow.drawio` | 03 |

### Apêndice B — Equipe e Divisão de Trabalho

| Integrante | Papel | Contribuições principais |
|---|---|---|
| Vinicius Ramon | Product Owner · Moderador | Entrevistas E1–E3 · User Stories · BPMN · Personas · Wireflow · Relatório |
| Antônio Lô | Desenvolvedor · Pesquisador | Entrevista E4 · Benchmarking · HTA · Storyboard · Regras de negócio · RNF |
