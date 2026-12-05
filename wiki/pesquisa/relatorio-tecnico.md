# Relatório Técnico — UFCA Connect

> Trabalho Prático I — Marco 02 · Relatório Técnico Complementar (v3.0.0)  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos e IHC · UFCA · 2026
> Complementa o Relatório do Marco 01 (v2.0.0) com os artefatos das Promessas 04, 05 e 06: Mapa de Jornada expandido, Service Blueprint, Casos de Uso UML, Diagramas de Atividades e de Fluxo de Interação, Protótipo de Alta Fidelidade navegável (v1.1 → v1.6, cobertura completa das 40 US) e Avaliação de Usabilidade completa (inspeção + teste com 10 usuários reais).

---

## 1. Introdução

A Universidade Federal do Cariri (UFCA) concentra uma comunidade acadêmica heterogênea: estudantes de graduação em diferentes estágios, bolsistas vinculados a projetos de pesquisa e extensão, professores orientadores responsáveis por múltiplas equipes simultâneas e servidores técnico-administrativos que gerenciam os processos entre essas partes. Essa comunidade precisa colaborar continuamente, mas opera sobre um ecossistema institucional não integrado: cada pró-reitoria — PRPI, PRAE, PROEX, PROCULT, PROGRAD — mantém seus próprios canais, formulários, prazos e fluxos, sem interoperabilidade entre si ou com o SIGAA, sistema acadêmico oficial.

O presente relatório documenta o processo de investigação, modelagem e prototipagem do **UFCA Connect**, uma plataforma digital integrada concebida para centralizar a gestão de vínculos acadêmicos, a descoberta de oportunidades institucionais e a comunicação entre os diferentes perfis da UFCA. O trabalho foi conduzido no âmbito da disciplina de Engenharia de Requisitos e Interação Humano-Computador, aplicando sistematicamente o framework de **Design Centrado no Usuário** (DCU) ao longo de três promessas de entrega.

O DCU adotado segue os princípios descritos por Barbosa e Silva (2010): o sistema é projetado a partir das necessidades reais dos usuários, não de suposições técnicas ou conveniências organizacionais. Cada decisão de design documentada neste relatório tem rastreabilidade explícita a uma evidência coletada em campo.

### 1.1 Questão de Pesquisa

> Como uma solução interativa centrada no usuário e apoiada por um agente conversacional baseado em texto pode ajudar estudantes, professores e servidores da UFCA a navegar pela vida acadêmica, gerenciar vínculos institucionais e descobrir oportunidades acadêmicas de forma centralizada?

### 1.2 Justificativa da Relevância

A comunidade acadêmica da UFCA enfrenta perdas concretas e mensuráveis decorrentes da fragmentação do ecossistema institucional: perda de períodos letivos por prazos não comunicados, suspensão de bolsas por pendências invisíveis e retrabalho sistemático de servidores que substituem manualmente o que deveria ser automatizado. Essas consequências não são percepções subjetivas — são episódios documentados nas entrevistas com evidências diretas dos afetados.

Do ponto de vista acadêmico, o problema é relevante porque revela uma lacuna entre o que o SIGAA promete como sistema institucional e o que efetivamente entrega como experiência de uso: os usuários migram para ferramentas genéricas de terceiros (WhatsApp, Trello, planilhas Excel) para compensar o que o sistema oficial deveria oferecer nativamente. Esse fenômeno de workaround institucional é documentado na literatura de IHC como evidência de desalinhamento entre a necessidade do usuário e a proposta de valor do sistema (Barbosa; Silva, 2010).

Do ponto de vista prático, a UFCA não possui atualmente nenhum canal centralizado que integre informações de múltiplas pró-reitorias com os perfis e vínculos dos usuários. O UFCA Connect preenche essa lacuna com uma abordagem de Design Centrado no Usuário que garante que cada decisão de design esteja ancorada em evidência empírica de campo.

### 1.3 Objetivos

**Objetivo geral:** Investigar e especificar os requisitos de uma plataforma digital integrada para a comunidade acadêmica da UFCA, com foco nos perfis de maior fricção identificados em pesquisa de campo.

**Objetivos específicos:**

- Identificar e documentar as dores dos diferentes perfis de usuário por meio de entrevistas qualitativas semiestruturadas com representantes de 4 perfis distintos
- Modelar os processos críticos em notação BPMN 2.0 com raias por ator
- Especificar 40 User Stories com priorização MoSCoW e critérios de aceitação em formato Gherkin em português brasileiro
- Construir 6 personas com as metodologias PATHY 4.1 e CHATY 2.0
- Produzir mapa de empatia, mapa de jornada e análise hierárquica de tarefas como instrumentos intermediários de síntese
- Entregar protótipos de baixa fidelidade com wireflow de navegação rastreável às User Stories

**Objetivos específicos do Marco 02 (acrescentados neste relatório):**

- Expandir o mapa de jornada para duas personas (Sakura Haruno e Kakashi Hatake) e complementá-lo com um Service Blueprint que exponha a maquinaria organizacional por trás da experiência
- Modelar os casos de uso do sistema em notação UML (diagrama de casos de uso + especificação descritiva) e os quatro fluxos críticos em diagramas de atividades
- Implementar um protótipo de alta fidelidade navegável (SPA HTML/JS, 23 telas), publicado em ambiente real (GitLab Pages), cobrindo as 40 User Stories especificadas
- Avaliar o protótipo por inspeção especialista (CAEQ + Avaliação Heurística) e por teste de usabilidade com usuários reais, medindo efetividade, eficiência e satisfação (SUS) conforme ISO 9241-11:2018
- Aplicar as correções identificadas em ciclos iterativos rastreáveis (v1.1 → v1.6), documentando cada problema, sua origem e sua evidência de correção

---

## 2. Caracterização do Problema

### 2.1 Ecossistema Não Integrado

A vida acadêmica na UFCA é operada sobre um ecossistema fragmentado. Cada pró-reitoria mantém seus canais independentes, sem interoperabilidade entre si ou com o SIGAA. Na prática, o resultado identificado nas entrevistas é:

| Situação observada | Perfil afetado | Impacto documentado |
|---|---|---|
| Bolsistas gerenciam atividades em planilhas Excel + SIGAA sem rastreabilidade entre os dois | Bolsista (E2) | Bloqueio de pagamento por pendência não registrada |
| Orientadores acompanham orientandos por WhatsApp sem visibilidade consolidada | Orientador (E4) | Delegação frágil a estudante líder informal |
| Servidores realizam cobranças manuais individuais por falta de dashboard centralizado | Servidor (E3) | Retrabalho semanal sistemático |
| Estudantes descobrem editais por Instagram e WhatsApp com frequente perda de prazo | Calouro (E1) | Perda de período letivo por matrícula fora do prazo |
| Canal Informe UFCA por e-mail sobrecarregado sem filtro por área | Orientador (E4) | Editais críticos perdidos no volume geral |

> *"A informação existe. O problema é que ninguém sabe onde ela está."*  
> — síntese do problema identificada na análise cruzada das quatro entrevistas

### 2.2 Consequências Concretas

A fragmentação não é percebida como um problema tecnológico pelos usuários, mas como uma falha de organização institucional. Em dois casos documentados nas entrevistas, as consequências foram objetivas:

- **E1:** perda de um período letivo inteiro por prazo de matrícula não comunicado em nenhum canal oficial
- **E2:** suspensão do pagamento da bolsa por pendência não registrada pela PRPI, sem notificação prévia ao bolsista

Esses dois episódios revelam que o problema não é de usabilidade superficial — é de ausência de feedback automático do sistema para eventos com consequências financeiras e acadêmicas graves.

### 2.3 Resposta Adaptativa dos Usuários

Em todos os perfis entrevistados, a estratégia de adaptação foi idêntica: adoção de ferramentas genéricas de terceiros como workaround institucional. Trello, planilhas Excel, WhatsApp e bloco de notas substituem funções que deveriam ser nativas do sistema institucional. Essa adaptação resolve o problema imediato mas introduz novos: ausência de histórico formal, desconexão com os processos oficiais e risco de perda de informação.

### 2.4 Público-Alvo

O UFCA Connect é dirigido a quatro perfis primários identificados nas entrevistas, com dois perfis secundários derivados de papéis institucionais:

| Perfil | Vínculo institucional | Tamanho estimado |
|---|---|---|
| Estudantes de graduação | Todos os cursos e campi da UFCA | Principal |
| Bolsistas (PIBIC · PIBIC-AF · FUNCAP · extensão) | PRPI · PROEX · PROCULT | Principal |
| Professores orientadores | Todos os departamentos | Principal |
| Servidores técnico-administrativos | Secretarias e pró-reitorias | Principal |
| Secretários de atendimento | PRPI · PRAE · PROEX · PROCULT | Secundário |
| Organizadores de eventos | PROEX · PROCULT | Secundário |

### 2.5 Contexto de Uso

O sistema será acessado predominantemente via dispositivos móveis (celular como dispositivo principal — evidenciado em E1 e E2), mas deve funcionar integralmente em desktop para perfis de gestão (E3 e E4). Os contextos de uso variam por perfil:

- **Estudantes e bolsistas:** uso em movimento — biblioteca, sala de aula, transporte — com necessidade de respostas rápidas e ações em poucos toques
- **Servidores e gestores:** uso em estação de trabalho fixa, contexto de análise e tomada de decisão, necessidade de dashboards consolidados
- **Organizadores de eventos:** uso intenso no dia do evento com exigência de resposta em tempo real (check-in, painel de presença)
- **Todos os perfis:** acesso em horário comercial e acadêmico (07h–22h), conforme SLA definido no RNF-DES-03

### 2.6 Motivação para Escolha do Problema

O problema foi identificado pela convergência de três fatores: (1) impacto documentado e mensurável — perda de período letivo e suspensão de bolsa são consequências objetivas já vivenciadas pelos entrevistados; (2) escala institucional — todos os 4 perfis entrevistados, independentemente do cargo ou curso, relataram o mesmo padrão de fragmentação; (3) ausência de solução existente — o benchmarking confirmou que nenhum sistema atualmente disponível cobre o ciclo completo de vínculo acadêmico com contexto institucional nativo da UFCA.

---

## 3. Metodologia de Investigação

A pesquisa seguiu o framework de Design Centrado no Usuário (DCU), estruturado em cinco etapas sequenciais com artefatos intermediários rastreáveis:

| Etapa | Atividade | Artefatos produzidos |
|---|---|---|
| 1 | Pesquisa de campo — entrevistas semiestruturadas com 4 perfis | Análise de entrevistas · Perfis de usuário · Onion Model · Benchmarking |
| 2 | Modelagem de tarefas e narrativas | HTA (2 análises · 4 subtarefas) · Storyboard (9 quadros) |
| 3 | Especificação de requisitos | 40 User Stories · 4 BPMNs · Matriz de rastreabilidade 40×9 |
| 4 | Modelagem de personas e empatia | 6 personas PATHY 4.1 + CHATY 2.0 · Mapa de empatia · Mapa de jornada |
| 5 | Prototipagem de baixa fidelidade | Wireflow (7 telas) · Decisões de design rastreadas às entrevistas |
| 6 *(Marco 02)* | Modelagem UML e prototipagem de alta fidelidade | Mapa de jornada expandido (2 personas) · Service Blueprint · UCD + Casos de Uso descritivos (28 UCs) · Diagramas de Atividades (F1–F4) e de Fluxo de Interação (D1–D5) · Protótipo Hi-Fi navegável (23 telas, cobertura completa das 40 US) |
| 7 *(Marco 02)* | Validação e avaliação de usabilidade | Inspeção heurística pré-protótipo · Cognitive Walkthrough · Inspeção CAEQ + AH pós-protótipo (18 problemas) · Registro de inconsistências (13) · Teste de usabilidade com 10 usuários (SUS 91,25) · 4 ciclos de correção rastreados (v1.1 → v1.5) |

### 3.1 Coleta de Dados — Entrevistas Semiestruturadas

**Justificativa da técnica:** A entrevista semiestruturada foi escolhida em detrimento de questionários fechados e grupos focais pelos seguintes motivos: (1) o problema investigado era inicialmente mal definido — não havia hipóteses prévias suficientemente sólidas para estruturar um questionário fechado; (2) o objetivo era explorar o contexto real de uso, não confirmar hipóteses — o que exige abertura para respostas não previstas; (3) os perfis entrevistados são heterogêneos (calouro · bolsista · servidor · orientador), e um instrumento único estruturado perderia a especificidade de cada papel; (4) grupos focais foram descartados por exigirem presença simultânea de perfis com relação hierárquica (orientador e bolsista no mesmo grupo) — o que poderia inibir respostas honestas sobre dores institucionais. A abordagem semiestruturada permitiu manter dimensões temáticas comuns para comparação cruzada, ao mesmo tempo em que abriu espaço para os episódios específicos que geraram as evidências mais ricas (Vazquez; Simões, 2016; Reinehr, 2020).

Foram conduzidas quatro entrevistas com roteiros organizados em quatro dimensões temáticas: (1) fluxo atual de trabalho e ferramentas utilizadas, (2) pontos de dor e fricção com impacto na rotina, (3) canais de comunicação utilizados e suas limitações, e (4) visão do sistema ideal. Os roteiros foram adaptados por perfil para garantir relevância das perguntas ao contexto específico de cada entrevistado.

| Entrevista | Perfil | Conduzida por | Data |
|---|---|---|---|
| E1 | Estudante de Graduação — Geral / Calouro · Engenharia de Software | Vinicius Ramon | Jun/2026 |
| E2 | Aluno Bolsista — PIBIC-AF/FUNCAP (PRPI) | Vinicius Ramon | Jun/2026 |
| E3 | Servidor PROCULT — Gestor de Bolsistas | Vinicius Ramon | Jun/2026 |
| E4 | Professor / Orientador Acadêmico — 3 projetos de extensão simultâneos | Antônio Lô | 17/Jun/2026 |

Cada entrevistado também respondeu a um survey quantitativo curto com 4 indicadores: dificuldade de localização de informações institucionais (escala 1–5), número de ferramentas utilizadas, situações problemáticas vivenciadas e avaliação do impacto potencial de um assistente com IA.

**Procedimento de aplicação:** As entrevistas foram conduzidas individualmente, uma por perfil, com formato e registro variando por participante: E1 (calouro) e E2 (bolsista) por ligação via WhatsApp sem gravação, com anotações textuais durante a chamada; E3 (servidor PROCULT) de forma assíncrona via mensagem de texto no WhatsApp; E4 (professor orientador) de forma presencial com gravação de áudio. Duração estimada de 20 a 30 minutos para os formatos síncronos. O roteiro completo de cada entrevista está disponível no Apêndice B. Em nenhum momento foram coletados dados de identificação pessoal além do perfil acadêmico; os participantes foram informados sobre os objetivos do projeto e a natureza voluntária da participação antes do início da entrevista.

### 3.2 Análise dos Dados

Os dados coletados foram tratados por análise temática: identificação de padrões recorrentes entre os 4 perfis, extração de citações diretas como evidências qualitativas e classificação por dimensão de dor — rastreabilidade, visibilidade, comunicação e descoberta. Cada padrão foi posteriormente mapeado às User Stories correspondentes, garantindo rastreabilidade direta entre evidência empírica e requisito especificado.

### 3.3 Benchmarking

Cinco sistemas de referência foram avaliados por funcionalidade: SIGAA, Notion, Trello, Linear e Sympla. Nenhum cobriu o ciclo completo do vínculo bolsista com contexto acadêmico nativo.

| Funcionalidade | Referência | Padrão identificado | Diferencial UFCA Connect |
|---|---|---|---|
| Assistente com IA | Intercom · Notion AI | Contexto + execução de ações | Domínio acadêmico nativo (pró-reitorias, editais, vínculos) |
| Gestão de tarefas | Linear · Asana | Criação por linguagem natural | Aprovação hierárquica orientador com alerta automático |
| Relatório de atividades | Clockify · Harvest | Retroativo + aprovação em fluxo | Descrição livre, geração automática do relatório final |
| Gestão de eventos | Sympla · Eventbrite | Inscrição + check-in integrado | Certificado automático pós-QR Code sem custo institucional |
| Feed institucional | LinkedIn · Slack | Feed filtrado por interesse | Personalizado por vínculo ativo e pró-reitoria |

---

## 4. Resultados das Entrevistas

### 4.1 E1 — Estudante Calouro

O estudante do primeiro semestre relatou ausência total de orientação sequencial para processos acadêmicos. A coordenação fornecia feedback parcial — corrigindo um erro por vez nos formulários de aproveitamento de disciplina — o que gerou múltiplas idas presenciais sem resolução. O evento de maior impacto foi a perda de um período letivo por prazo de matrícula não comunicado em nenhum canal oficial. Para descobrir eventos e oportunidades, o único canal era o Instagram da UFCA ou divulgação informal em sala de aula.

> *"A coordenação não me ajudou em nada, pelo contrário, todas as vezes que eu ia entregar o formulário eles explicavam apenas um dos erros."* (E1)

**Validação quantitativa:** 3–4 ferramentas simultâneas · dificuldade de localização de informações: grau 3/5 · impacto percebido do assistente com IA: moderado.

**Padrões identificados:** dependência de canais informais para descoberta de prazos · ausência de orientação estruturada com etapas sequenciais · eventos descobertos exclusivamente por Instagram.

### 4.2 E2 — Bolsista Ativa (PIBIC-AF/FUNCAP)

A bolsista com vínculo vigente descreveu um ecossistema paralelo de ferramentas (Trello pessoal, bloco de notas digital, WhatsApp e SIGAA) operado simultaneamente sem integração. O episódio mais crítico foi o bloqueio de pagamento por pendência não registrada corretamente pela PRPI, sem notificação prévia. A comunicação com a orientadora ocorria inteiramente via WhatsApp, sem histórico rastreável ou formato formal.

> *"O estresse burocrático é só para quando tem um BO na PRPI, porque você só recebe bolsa se não tiver nenhuma pendência. Só que às vezes essas pendências ocorrem porque eles não registram no sistema."* (E2)

**Validação quantitativa:** 5+ ferramentas simultâneas · impacto percebido do assistente com IA: altíssimo · situação mais vivenciada: descoberta tardia de editais.

**Padrões identificados:** comunicação com orientadora via WhatsApp sem rastreabilidade · pendências institucionais invisíveis com impacto financeiro direto · editais descobertos fora do prazo por ausência de notificação personalizada.

### 4.3 E3 — Servidor PROCULT (Gestor de Bolsistas)

O servidor responsável pelo acompanhamento de bolsistas demonstrou o problema de rastreabilidade pelo lado institucional. Sem sistema centralizado, a única forma de saber o status dos relatórios era contato individual por WhatsApp com cada bolsista — toda segunda-feira. A impossibilidade de reconstruir o histórico quando o relatório final divergia dos mensais representava risco institucional concreto. A checagem de matrícula ativa e pendências no SIGAA era feita manualmente, bolsista por bolsista.

> *"Se o sistema me avisasse automaticamente quando um bolsista não entregou o relatório semanal, eu já conseguiria agir antes de virar um problema maior."* (E3)

**Validação quantitativa:** 3–4 ferramentas · impacto percebido do assistente com IA: altíssimo.

**Padrões identificados:** cobranças manuais semanais como substituto de automação · ausência de dashboard consolidado de bolsistas · risco de inconsistência histórica entre relatórios mensais e relatório final.

### 4.4 E4 — Professor Orientador (3 Projetos de Extensão)

O professor com 3 projetos de extensão simultâneos e mais de 20 voluntários relatou dependência de um estudante-líder informal para executar o trabalho de acompanhamento que o sistema deveria realizar. A entrada de dados no SIGAA era reativa — somente quando lembrado pelo aluno — e o canal Informe UFCA por e-mail havia se tornado tão sobrecarregado que editais críticos passavam despercebidos. Um problema específico: o campo de horas esquecido pelos alunos antes do envio do relatório gerava devoluções evitáveis.

> *"Seria ótimo, porque a grande dificuldade que a gente tem hoje é filtrar a informação. Você tem uma base distribuída, cheia de informação, com vários locais, mas não é nada integrado."* (E4)

**Validação quantitativa:** 3–4 ferramentas · dificuldade de localização: grau 1/5 (máximo de dificuldade) · impacto percebido do assistente com IA: moderado.

**Padrões identificados:** informação dispersa forçando verificação em múltiplos sites · campo de horas sem validação automática antes do envio · ausência de visibilidade consolidada dos orientandos.

### 4.5 Padrão Transversal — Tabela de Recorrência

| Padrão identificado | E1 | E2 | E3 | E4 | Impacto |
|---|:---:|:---:|:---:|:---:|---|
| Fragmentação de ferramentas (3+ canais paralelos) | ✓ | ✓ | ✓ | ✓ | Alto |
| Descoberta tardia de editais e prazos críticos | ✓ | ✓ | — | ✓ | Alto |
| Comunicação informal sem rastreamento (WhatsApp) | — | ✓ | ✓ | — | Alto |
| Ausência de histórico organizado de atividades | — | ✓ | ✓ | ✓ | Alto |
| Processos burocráticos sem orientação passo a passo | ✓ | — | — | — | Médio |
| Pendências institucionais não registradas gerando bloqueios | — | ✓ | ✓ | ✓ | Alto |
| Sobrecarga do canal institucional sem filtro por área | — | — | — | ✓ | Alto |

A análise cruzada revela um padrão independente de perfil: **ausência de feedback automático do sistema**. Em todos os casos, a estratégia adaptativa foi idêntica — adoção de ferramentas genéricas de terceiros como workaround institucional.

### 4.6 Necessidades Identificadas

A síntese das entrevistas produziu cinco necessidades centrais, presentes em múltiplos perfis:

1. **Visibilidade de status em tempo real** — saber sem busca manual se um relatório foi aprovado, uma pendência existe ou um prazo está próximo (E2 · E3 · E4)
2. **Notificação proativa e personalizada** — receber alertas de editais e prazos compatíveis com o perfil e vínculo ativo, sem depender de canais informais (E1 · E2 · E4)
3. **Canal formal de comunicação rastreável** — substituto do WhatsApp para comunicação orientador–bolsista com histórico formal (E2 · E3)
4. **Centralização de acesso** — um único ponto de entrada para processos de múltiplas pró-reitorias, sem navegar por cinco sites diferentes (E1 · E3 · E4)
5. **Automação de tarefas repetitivas** — relatórios, cobranças de pendências e certificados gerados automaticamente, eliminando retrabalho manual (E3 · E4)

### 4.7 Expectativas dos Usuários

| Perfil | Expectativa principal | US correspondente |
|---|---|---|
| Calouro | Orientação sequencial com próximo passo sempre visível | US01 · US28 |
| Bolsista | Não ser pego de surpresa por pendências ou prazos | US30 · US31 · US39 |
| Gestor de bolsistas | Dashboard único com alertas automáticos, sem cobranças manuais | US10 · US14 · US15 |
| Orientador | Feed filtrado por área e visão consolidada de orientandos | US21 · US24 · US32 |
| Secretária | Bot que resolve perguntas repetitivas antes de chegar ao balcão | US05 · US06 |
| Organizador | Automação de check-in e certificado no dia do evento | US19 · US20 · US35 |

---

## 5. Personas

### 5.1 Metodologia

As personas foram construídas com a metodologia **PATHY 4.1** (Ferreira et al., 2022), que organiza o perfil em seções narrativas: Perfil (Quem), Ambiente/Contexto, Tarefas e ferramentas atuais, Habilidades e preferências, Yearnings (objetivos) e Pain points (barreiras e frustrações). Para cada persona foi aplicada também a análise **CHATY 2.0** (Ferreira et al., 2023), que mapeia o comportamento de comunicação por canal — identificando o canal preferido, o canal necessário e os gaps entre ambos no contexto de uso do assistente conversacional.

Foram produzidas 6 personas: 4 baseadas diretamente nas entrevistas (E1–E4) e 2 criadas por papel no sistema (Shizune — servidora de atendimento, Tenten — organizadora de eventos), validadas pelos processos BPMN P3 e P4.

### 5.2 Fichas Resumidas

| Persona | Base | Perfil | Idade | Ferramentas atuais | US-chave |
|---|---|---|---|---|---|
| Naruto Uzumaki | E1 | Calouro · Engenharia de Software | 18 | SIGAA · site UFCA · Instagram · amigos | US01, US16, US17, US21, US23, US25, US28 |
| Sakura Haruno | E2 | Bolsista PIBIC-AF ativa | 21 | Trello · WhatsApp · bloco de notas · SIGAA | US02, US03, US07, US08, US09, US21, US22, US29, US30, US31, US38, US39 |
| Iruka Umino | E3 | Servidor PROCULT — Gestor de Bolsistas | 38 | WhatsApp · planilha Excel · SIGAA | US04, US10, US12, US14, US15 |
| Kakashi Hatake | E4 | Professor orientador — 3 projetos / 20+ voluntários | 45 | Informe UFCA · SIGAA · sites das pró-reitorias | US01, US04, US10, US11, US21, US22, US24, US32, US40 |
| Shizune | Papel | Servidora de Atendimento — Secretaria Acadêmica | 32 | SIGAA · e-mail institucional · protocolos físicos | US05, US06, US26 |
| Tenten | Papel | Organizadora de Eventos — PROEX/PROCULT | 25 | Google Forms · planilha · WhatsApp · Sympla | US18, US19, US20, US34, US35, US36, US37 |

### 5.3 PATHY — Síntese Narrativa por Persona

#### Naruto Uzumaki — Calouro

**Quem:** Curioso e autossuficiente — tenta resolver tudo sozinho antes de pedir ajuda. Vai ao site, pergunta a amigos e só então vai presencialmente. Prefere textos curtos e etapas claras; fica frustrado com respostas parciais que obrigam novas visitas.

**Contexto:** Acessa SIGAA para matrícula e histórico. Consulta o site da UFCA para processos. Usa Instagram para descobrir eventos. Recorre ao WhatsApp com amigos para dúvidas informais. Celular como dispositivo principal.

**Pontos de dor:** Prazos críticos não comunicados — já perdeu um período letivo. Processos sem orientação sequencial — formulários recusados por erros parciais. Eventos descobertos tarde, apenas por canais informais.

**Objetivos:** Assistente que responde dúvidas com próximas etapas e prazos vigentes. Aba centralizada com formulários. Feed de eventos com notificação antecipada. Tutorial contextual no primeiro acesso.

**CHATY:** Usa mensagens curtas e diretas. Prefere botões de resposta rápida e etapas numeradas. Abandona o bot se a resposta não chegar clara na primeira tentativa — muda para Instagram ou pergunta ao colega.

#### Sakura Haruno — Bolsista

**Quem:** Organizada e eficiente — usa múltiplas ferramentas simultaneamente para compensar a falta de integração institucional. Proativa e comprometida, mas sobrecarregada pela burocracia paralela ao trabalho acadêmico.

**Contexto:** Usa Trello para kanban do projeto. Registra horas em bloco de notas sem integração com SIGAA. Comunica-se com a orientadora via WhatsApp. Celular como dispositivo principal; desktop para relatórios no SIGAA.

**Pontos de dor:** Pendências na PRPI bloqueiam bolsa sem notificação. Comunicação com orientadora sem histórico formal. Editais descobertos fora do prazo. Campo de horas em bloco de notas sem integração.

**Objetivos:** Canal formal de comunicação integrado ao sistema. Dashboard com status do relatório em destaque. Alertas de prazo com antecedência mínima de 3 dias. Lançamento de horas por texto ou comando direto.

**CHATY:** Comandos diretos e objetivos — *"registrar horas"*, *"verificar prazo"*. Quer confirmação com ✓ e dado de contexto. Experiência positiva com ChatGPT e negativa com bots bancários de menu infinito.

#### Iruka Umino — Servidor PROCULT

**Quem:** Responsável e metódico — garante que todos os bolsistas estejam em dia mesmo que isso exija cobranças manuais diárias. Sente que carrega o peso da conformidade sozinho por falta de sistema adequado.

**Contexto:** WhatsApp para cobranças de relatórios atrasados. Planilha Excel com status de todos os bolsistas. SIGAA para checar matrícula ativa e pendências individualmente. Desktop como dispositivo principal.

**Pontos de dor:** Sem sistema centralizado para relatórios e histórico. Cobranças manuais por WhatsApp consomem tempo. Impossível reconstruir histórico quando relatório final diverge dos mensais.

**Objetivos:** Dashboard centralizado com status de cada bolsista. Alerta automático quando bolsista não registra atividades por mais de 7 dias. Geração automática do relatório final a partir dos aprovados.

**CHATY:** Mensagens formais e descritivas. Nunca usou chatbot — aberto a mudar se funcionar nas primeiras tentativas. Necessita de dados consolidados por bolsista, não checagem individual. Tolerância zero a erros de dado oficial.

#### Kakashi Hatake — Orientador

**Quem:** Comprometido com extensão — gerencia equipes grandes com workarounds informais. Valoriza informação consolidada. Frustra-se com a quantidade de canais que exigem atenção manual constante.

**Contexto:** Informe UFCA para editais por e-mail. SIGAA para aprovar relatórios. Sites das pró-reitorias para editais específicos. Celular para verificação rápida fora do trabalho.

**Pontos de dor:** Canal de e-mail sobrecarregado sem filtro por área. 20+ voluntários sem sistema de acompanhamento. SIGAA manual sem alertas proativos. Campo de horas sem validação automática.

**Objetivos:** Feed unificado de editais com filtro por área. Dashboard de orientandos com alertas automáticos. Notificações para prazos críticos. Consulta consolidada por orientando via assistente.

**CHATY:** Perguntas objetivas e específicas. Nunca usou chatbot — quer texto estruturado por tópicos. Prefere resumo por orientando com todos os indicadores sem navegar entre sistemas.

#### Shizune — Secretária de Atendimento

**Objetivos:** Que o bot resolva perguntas repetitivas antes de chegarem ao balcão. Base de conhecimento atualizada centralmente. Fluxo de escalonamento claro com botão *"Falar com secretaria"* sempre visível.

**CHATY:** Usa o bot como ferramenta de triagem. Mensagens formais e precisas. Tolerância muito baixa a prazo errado — um dado incorreto pode prejudicar o estudante e gerar retrabalho na secretaria.

#### Tenten — Organizadora de Eventos

**Objetivos:** Automatizar check-in e emissão de certificados no dia do evento. Gerenciar lista de espera sem intervenção manual. Painel de controle por trilha em tempo real.

**CHATY:** Comandos operacionais no dia do evento — sem tempo para diálogos longos. Experiência positiva com Sympla. Tolerância muito baixa no dia do evento; média no planejamento.

### 5.4 Mapa de Empatia — Comparativo

| Dimensão | Naruto (Calouro) | Sakura (Bolsista) | Iruka (Gestor) | Kakashi (Orientador) |
|---|---|---|---|---|
| **Pensa e sente** | Perdido nos processos; sente que a instituição não o orienta proativamente | Sob pressão de manter vínculo sem pendências; múltiplas ferramentas sem integração | Responsável por todos sem visibilidade automática; cobrança manual é desgastante | Sobrecarregado de informação dispersa; controle de 20+ orientandos depende dele próprio |
| **Vê** | Formulários recusados por erros parciais; Instagram como único canal de eventos | Trello e WhatsApp como substitutos de um sistema que deveria existir | Planilha desatualizada, WhatsApp cheio de cobranças, SIGAA em múltiplas abas | Informe UFCA com dezenas de e-mails misturados com editais críticos |
| **Ouve** | Amigos com dicas inconsistentes; coordenação explicando um erro por vez | Orientadora pedindo atualização pelo WhatsApp; aviso de prazo só quando alguém lembra | Bolsistas avisando que esqueceram o relatório; sem alerta automático do sistema | Orientandos lembrando que relatório aguarda aprovação no SIGAA |
| **Diz e faz** | Vai ao site, não acha, pergunta a amigos, vai presencialmente, imprime formulário várias vezes | Cria cards no Trello, anota horas no bloco, manda WhatsApp para confirmar prazos | Manda WhatsApp para cobrar; entra no SIGAA por bolsista individualmente | Acessa sites da PRPI e PROEX, lê informe UFCA; delega ao estudante líder |
| **Pontos de dor** | Prazo não comunicado; respostas parciais; fragmentação de canais | Pendências bloqueiam bolsa; comunicação sem histórico; editais tardios | Cobranças manuais sem rastreamento; histórico impossível de reconstruir | Canal sobrecarregado; campo de horas sem validação; delegação frágil |
| **Ganhos esperados** | Orientação passo a passo; não perder prazos; saber onde encontrar tudo | Status de relatório visível; alertas antecipados; editais compatíveis na hora certa | Alertas automáticos; dashboard único; relatório final gerado automaticamente | Feed filtrado por área; dashboard de orientandos; validação automática de horas |

### 5.5 Relação entre Dados Coletados e Personas

Cada persona foi construída a partir de evidências concretas das entrevistas. A tabela abaixo explicita como achados específicos de cada entrevista moldaram os atributos definitivos de cada persona, garantindo que nenhuma característica seja especulativa.

| Persona | Evidência de origem | Como o dado moldou a persona |
|---|---|---|
| **Naruto Uzumaki** (E1) | Relatou ter perdido um período letivo por prazo não comunicado em nenhum canal oficial | Pain point central: *"prazos críticos invisíveis"* → gerou US01 (assistente informa prazo vigente) e US21 (notificação de edital compatível com perfil) |
| **Naruto Uzumaki** (E1) | Usa Instagram como canal primário de descoberta de eventos e oportunidades | Contexto CHATY: canal informal vs. canal necessário → gap que originou o módulo Noticiário |
| **Sakura Haruno** (E2) | Bolsa bloqueada sem notificação prévia por pendência PRPI invisível | Pain point *"pendências bloqueiam bolsa sem aviso"* → US31 e US38 Must Have |
| **Sakura Haruno** (E2) | Usava Trello + bloco de notas para compensar ausência de kanban integrado | Ferramentas atuais e contexto → módulo Gestão de Vínculos com kanban + lançamento de horas |
| **Iruka Umino** (E3) | Relatou cobrar relatórios atrasados por WhatsApp individual diariamente | Pain point *"cobranças manuais sem rastreamento"* → dashboard + alerta automático por 7 dias sem atividade (US14) |
| **Iruka Umino** (E3) | Histórico de atividades impossível de reconstruir quando relatório final divergia | Objetivo: *"relatório final gerado automaticamente dos aprovados"* → RNA06 |
| **Kakashi Hatake** (E4) | Gerencia 20+ voluntários em 3 projetos simultâneos sem sistema unificado | Contexto *"sem visibilidade consolidada"* → dashboard de orientandos (US10 + US32) |
| **Kakashi Hatake** (E4) | Canal de e-mail sobrecarregado; não distingue editais críticos de informes gerais | Pain point *"canal sobrecarregado"* → feed filtrado por área (US21 + US24) |
| **Shizune** (papel no sistema) | Processos BPMN P2 revelaram ponto de escalonamento sem canal formal | Definição do papel: triagem → escalonamento → bot com *"Falar com secretaria"* visível |
| **Tenten** (papel no sistema) | BPMN P3–P4 revelaram gargalo manual no check-in e emissão de certificados | Objetivos: automação de check-in + certificado automático pós-presença confirmada |

A análise temática cruzada das quatro entrevistas revelou três padrões que aparecem em mais de uma persona: (1) **ausência de notificações proativas** — presente em Naruto, Sakura e Kakashi; (2) **WhatsApp como substituto de canal formal** — recorrente em E1, E2, E3 e E4; (3) **SIGAA percebido como ponto de dor, não de apoio** — em todos os perfis entrevistados. Esses padrões transversais fundamentaram os requisitos Must Have dos módulos Assistente com IA e Noticiário.

---

## 6. Mapa de Jornada e Service Blueprint

> **Atualização Marco 02:** esta seção substitui e expande a versão do Marco 01 (mapa único de Sakura, 6 momentos críticos). A versão v2.2.0 cobre duas personas com 8 e 9 etapas detalhadas, respectivamente, e é complementada por um Service Blueprint que expõe a maquinaria organizacional por trás da experiência. Artefato completo: [`pesquisa/jornada-usuario.md`](pesquisa/jornada-usuario) e [`pesquisa/service-blueprint.md`](pesquisa/service-blueprint).

### 6.1 Mapa 1 — Sakura Haruno (Bolsista)

Cenário: ciclo completo do relatório mensal de atividades, da descoberta do prazo à confirmação do pagamento. Todos os pontos de dor rastreados à entrevista E2. A jornada foi consolidada de 10 para **8 etapas** (recomendação NNGroup de 5–7 etapas para mapas de jornada; as etapas 1–2 e 7–8 originais foram mescladas por representarem o mesmo momento contínuo).

| Etapa | Ação | Emoção dominante | Ponto de dor | Oportunidade | US |
|---|---|---|---|---|---|
| 1. Descoberta do prazo | Recebe cobrança da orientadora no WhatsApp; confirma data no SIGAA | Ansiedade · Surpresa | Prazo comunicado informalmente; SIGAA sem destaque (E2) | Alerta automático D-3 + badge de dias restantes | US30 · US31 |
| 2. Lançamento de atividades | Tenta lançar atividades de dias anteriores | Insegurança | SIGAA bloqueia retroatividade sem mensagem clara (E2) | Seletor de data com retroatividade total no período do vínculo | US07 |
| 3. Preenchimento do relatório | Preenche horas, categorias e descrições | Concentração · Risco de erro | Campo de horas esquecido com frequência (E4) | Validação obrigatória: bloqueia envio com horas = 0 | US39 |
| 4. Envio do relatório | Clica em "Enviar relatório" | Alívio antecipado · Medo de erro | Relatório já devolvido antes por erro de preenchimento | Tela de confirmação com resumo antes do envio final | US31 |
| 5. Aguarda resposta | Verifica WhatsApp esperando retorno da orientadora | Incerteza · Ansiedade | Aprovação/devolução comunicada informalmente, sem histórico (E2) | Notificação por e-mail em ≤5 min com texto da observação | US08 |
| 6. Devolução e correção | Recebe "corrija a tarefa X" no WhatsApp; corrige e reenvia | Frustração · Urgência · Alívio parcial | Sem link direto nem confirmação de reenvio (E2) | Canal formal com histórico + link direto + confirmação de reenvio | US08 · US38 · US31 |
| 7. Aprovação | Recebe confirmação de aprovação | Alívio · Satisfação | Sem notificação automática — precisava perguntar (E2) | Notificação automática de aprovação com status atualizado | US08 |
| 8. Confirmação do pagamento | Verifica se a bolsa será creditada sem pendências | Incerteza residual | Pendências aparecem após aprovação sem aviso (E2) | Status de pagamento visível no dashboard | US31 |

**Momento da Verdade — Etapa 7:** primeira notificação de aprovação recebida pelo próprio sistema, sem precisar perguntar à orientadora. Se o UFCA Connect falhar nesse ponto, o bolsista retorna ao WhatsApp como canal "oficial" — e a proposta de valor do produto colapsa exatamente aí.

A curva emocional (ver diagrama visual) revela dois vales: etapas 1–2 (descoberta tardia do prazo) e etapas 5–6 (espera sem visibilidade + devolução). Esses dois vales concentram as oportunidades que geraram US30, US31 e US38 como Must Have.

![Mapas de Jornada — UFCA Connect](../uploads/journey-map-v2.2.svg)

### 6.2 Mapa 2 — Kakashi Hatake (Orientador)

Cenário: ciclo de aprovação do relatório de Sakura, do recebimento da notificação até a aprovação final com geração de PDF. Todos os pontos de dor rastreados à entrevista E4. Mapa com **9 etapas** — desvio documentado da recomendação NNGroup de 5–7, pois a etapa 9 (visão geral do painel de todos os orientandos, US13) cobre um comportamento distinto que não pode ser mesclado sem perda de informação relevante para os requisitos.

| Etapa | Ação | Emoção dominante | Ponto de dor | Oportunidade | US |
|---|---|---|---|---|---|
| 1. Notificação de envio | Sabe do envio pelo WhatsApp da Sakura | Neutro · Desconforto | Sistema não notifica o orientador (E4) | Notificação automática ao orientador com link direto | US11 |
| 2. Localização do relatório | Navega pelo SIGAA para achar o relatório pendente | Frustração · Perda de tempo | SIGAA sem fila centralizada de aprovações (E4) | Dashboard com fila de pendentes ordenada por prazo | US11 |
| 3. Leitura do relatório | Abre o PDF em aba separada, tenta lembrar o contexto | Concentração · Incerteza | Sem histórico integrado de horas e tarefas (E4) | Painel de aprovação com relatório + histórico lado a lado | US11 |
| 4. Verificação de horas | Compara horas declaradas com sua memória das reuniões | Dúvida · Cuidado | Sem registro formal semanal; depende da memória (E4) | Linha do tempo de tarefas concluídas do período | US09 |
| 5. Decisão: aprovar ou devolver | Decide devolver por descrição incompleta | Responsabilidade · Cuidado | Devolução via WhatsApp sem registro formal (E4, E2) | Formulário de devolução com observação obrigatória vinculada à tarefa | US11 · US38 |
| 6. Registro da devolução | Seleciona tarefa, escreve observação, devolve | Organização · Alívio | Sem rastreabilidade se o motivo for questionado depois (E2, E4) | Histórico de devoluções com timestamp visível a ambos | US38 |
| 7. Aguarda correção | Verifica no WhatsApp se já foi corrigido | Impaciência · Sobrecarga | Sem notificação de reenvio (E4) | Notificação automática quando o relatório é reenviado | US11 |
| 8. Aprovação final | Aprova com um clique | Satisfação · Eficiência | PDF gerado manualmente em outra ferramenta (E4) | PDF automático + notificação à bolsista em ≤5 min | US11 · US12 |
| 9. Visão geral do painel | Verifica outros orientandos pendentes | Controle · Gestão | 20+ orientandos sem rastreio sem planilha manual (E4) | Dashboard com badge de status por orientando | US13 |

**Momento da Verdade — Etapa 6:** primeiro registro formal de devolução com observação vinculada à tarefa. Se Kakashi ainda precisar do WhatsApp para comunicar a devolução, o canal formal não substitui o informal — e a dor raiz de E4 permanece sem solução.

### 6.3 Visão Comparativa: Sakura × Kakashi

| Momento do ciclo | Dor de Sakura | Dor de Kakashi |
|---|---|---|
| Comunicação de prazo | Descobre pelo WhatsApp | Não é notificado pelo sistema |
| Localização do processo | SIGAA sem destaque | SIGAA sem fila de aprovações |
| Registro de atividades | Campo de horas esquecido | Sem visibilidade das atividades semanais |
| Devolução | Recebe por WhatsApp sem histórico | Envia por WhatsApp sem rastreabilidade |
| Confirmação final | Não sabe se foi aprovado | Não sabe se foi reenviado |
| **Causa raiz compartilhada** | **Ausência de feedback automático do sistema** | **Ausência de feedback automático do sistema** |

A causa raiz idêntica nas duas personas — apesar de papéis institucionais opostos (quem envia × quem aprova) — reforça que o problema é sistêmico, não um atrito isolado de um perfil específico.

### 6.4 Service Blueprint

O Service Blueprint complementa o mapa de jornada: enquanto a jornada mostra a perspectiva emocional do usuário, o blueprint expõe a maquinaria organizacional (frontstage/backstage) por trás de cada etapa da experiência, seguindo o modelo de 5 camadas de Bitner, Ostrom e Morgan — evidências físicas, ações do usuário, frontstage (visível), backstage (invisível) e processos de suporte — separadas por 3 linhas estruturais (interação, visibilidade, interação interna).

O blueprint cobre as **8 etapas** do ciclo de relatório mensal, unificando as jornadas de Sakura e Kakashi em um único fluxo organizacional ponta a ponta:

![Service Blueprint — UFCA Connect](../uploads/service-blueprint-visual.svg)

**Resumo dos pontos de falha críticos identificados:**

| Etapa | Ponto de falha atual | Solução UFCA Connect | US |
|---|---|---|---|
| 1. Alerta de prazo | Bolsista descobre prazo por WhatsApp | Alerta automático D-3 | US30 |
| 2. Registro de atividades | SIGAA bloqueia retroatividade sem mensagem clara | Formulário com retroatividade explícita | US07 |
| 3. Envio do relatório | Campo de horas não validado → devoluções | Validação obrigatória antes do envio | US39 |
| 4. Notificação ao orientador | Orientador não é notificado do envio | Notificação automática ao evento de envio | US11 |
| 5. Análise do relatório | Orientador sem contexto histórico | Painel integrado com histórico de atividades | US11 · US09 |
| 6. Decisão (devolução) | Devolução por WhatsApp sem rastreabilidade | Canal formal com registro e link direto | US11 · US38 |
| 7. Correção e reenvio | Orientador não sabe do reenvio | Notificação automática de reenvio | US11 |
| 8. Aprovação final | Bolsista não é notificada; PDF gerado manualmente | Aprovação → PDF → notificação automática em ≤5 min | US11 · US12 |

Cada etapa do blueprint foi verificada contra o processo BPMN P1 (Registro e Aprovação de Relatório), confirmando que as *pools* e *gateways* do BPMN correspondem exatamente às transições de frontstage/backstage documentadas — nenhuma etapa do blueprint ficou sem correspondente no processo formal, e vice-versa.

---

## 7. Análise Hierárquica de Tarefas

### 7.1 HTA 1 — Rotina de Bolsas e Eventos

**HTA 1A — Rotina completa de bolsas acadêmicas** (Sakura Haruno · E2 / Kakashi Hatake · E4):

```
0. Rotina completa de bolsas e eventos acadêmicos
   Plano 0: executar 1 (semanal) · 2 e 3 (diário) · 4 (mensal)
   │
   ├─[semanal]── 1. Visualizar pendências e prazos vigentes
   │             ├── 1.1  Dashboard do vínculo ativo
   │             ├── 1.2  Tarefas com prazo próximo no kanban
   │             └── 1.3  Status do relatório mensal (pendente / aprovado / devolvido)
   │
   ├─[diário]─── 2. Atualizar progresso no dia a dia
   │             ├── 2.1  Mover card → status atual (manual ou via assistente)
   │             └── 2.2  Adicionar observação na tarefa atualizada
   │
   ├─[diário]─── 3. Registrar dedicação
   │             ├── 3.1  Abrir formulário de nova atividade
   │             └── 3.2  Preencher: data (c/ retroatividade) · horas · categoria · descrição
   │
   └─[mensal]─── 4. Validar entregas mensais
                 ├── 4.1  Orientador acessa relatórios pendentes de aprovação
                 ├── 4.2  Aprova ou devolve com observação (mín. 20 chars)
                 └── 4.3  Sistema gera PDF automaticamente após aprovação
```

**HTA 1B — Ciclo completo de gestão de eventos** (Tenten · papel no sistema / Naruto · E1):

```
0. Ciclo completo de gestão de eventos institucionais
   Plano 0: 1 (antes) > 2 (inscrição) > 3 (no dia) > 4 (pós)
   │
   ├─[antes]──── 1. Disponibilizar e divulgar o evento
   │             ├── 1.1  Criar evento: nome · data · local · capacidade · trilhas
   │             └── 1.2  Publicar na agenda e no feed do Noticiário
   │
   ├─[antes]──── 2. Inscrição e controle prévio
   │             ├── 2.1  Participante se inscreve → QR Code individual gerado
   │             └── 2.2  Sistema controla vagas; ativa lista de espera ao atingir capacidade
   │
   ├─[no dia]─── 3. Controlar frequência no local
   │             ├── 3.1  Voluntário lê QR Code do participante na entrada
   │             └── 3.2  Sistema registra presença e atualiza painel do organizador
   │
   └─[pós]────── 4. Disponibilizar certificação
                 ├── 4.1  Certificado PDF gerado automaticamente após confirmação de presença
                 └── 4.2  Participante acessa certificado no painel sem solicitação manual
```

### 7.2 HTA 2 — Assistente com IA e Noticiário

**HTA 2A — Interação com o assistente institucional:**

```
0. Interação completa com o assistente institucional
   Plano 0: Capturar (1) > Processar (2) > Agir (3)
   │
   ├── 1. Capturar entrada do usuário
   │   ├── 1.1  Usuário digita dúvida ou comando em linguagem natural
   │   └── 1.2  [alternativa] Entrada por voz com transcrição automática
   │
   ├── 2. Processar intenção e responder
   │   ├── 2.1  Sistema identifica domínio (PRAE · PRPI · evento · vínculo)
   │   └── 2.2  Consulta base de conhecimento → resposta com fonte identificada
   │
   └── 3. Executar ação ou escalar
       ├── 3.1  Ação identificada → executa (criar tarefa · mover card · registrar horas)
       └── 3.2  [não resolvido] Escala para secretário com resumo automático do atendimento
```

**HTA 2B — Ciclo de consumo do feed institucional:**

```
0. Ciclo de consumo do feed institucional
   Plano 0: Configurar (1) > Receber (2) > Agir (3)
   │
   ├── 1. Configurar preferências
   │   ├── 1.1  Selecionar categorias (pesquisa · extensão · eventos · bolsas)
   │   └── 1.2  Ativar alertas por e-mail para prazos críticos (< 7 dias)
   │
   ├── 2. Consumir o feed
   │   ├── 2.1  Acessar feed unificado filtrado por perfil e vínculo ativo
   │   └── 2.2  Aplicar filtros adicionais: categoria · pró-reitoria · prazo
   │
   └── 3. Agir a partir do feed
       ├── 3.1  Inscrever-se em evento pelo card sem sair da tela (US25)
       └── 3.2  Orientador recebe alertas segmentados de pesquisa/extensão (E4)
```

**Rastreabilidade HTA × Personas × Entrevistas:**

| HTA | Subtarefa | Persona principal | Evidência |
|---|---|---|---|
| HTA 1A | Visualizar pendências (1.x) | Sakura Haruno | E2 |
| HTA 1A | Atualizar kanban (2.x) | Sakura Haruno | E2 |
| HTA 1A | Registrar atividade (3.x) | Sakura Haruno | E2 |
| HTA 1A | Validar relatório mensal (4.x) | Kakashi Hatake | E4 |
| HTA 1B | Criar e divulgar evento (1.x) | Tenten | Papel no sistema |
| HTA 1B | Inscrição e lista de espera (2.x) | Naruto Uzumaki | E1 |
| HTA 1B | Check-in com QR Code (3.x) | Tenten | Papel no sistema |
| HTA 1B | Certificado automático (4.x) | Naruto Uzumaki | E1 |
| HTA 2A | Capturar e processar entrada (1–2) | Sakura · Kakashi | E2 · E4 |
| HTA 2A | Executar ação / escalar (3.x) | Iruka Umino | E3 |
| HTA 2B | Configurar preferências (1.x) | Naruto Uzumaki | E1 |
| HTA 2B | Alertas segmentados (3.2) | Kakashi Hatake | E4 |

### 7.3 Storyboard — 9 Quadros

O storyboard narra a transição do estado atual para o estado ideal, protagonizado por **Sakura Haruno** (persona E2 — bolsista) e **Kakashi Hatake** (persona E4 — orientador). A escolha dessas personas para a narrativa é direta: são os dois perfis com maior densidade de dores documentadas nas entrevistas e protagonizam os dois vales emocionais identificados no mapa de jornada (ansiedade nas etapas 1–2 e frustração nas etapas 5–6). Os quadros 6–9 do storyboard representam exatamente as intervenções propostas no mapa de jornada: alerta de prazo (US30), lançamento de horas (US07), atualização de kanban (US09) e aprovação sem WhatsApp (US11).

| Quadro | Símbolo | Título | Evidência |
|---|---|---|---|
| 1 | 📋 | O Labirinto Burocrático — Sakura rodeada de planilhas, assinaturas e prazos simultâneos | E2 — múltiplas ferramentas |
| 2 | 🚪 | A Busca pelo Professor — Sakura intercepta Kakashi no corredor; resposta: *"Mande por e-mail"* | E2 + E4 — comunicação informal |
| 3 | 👨‍🏫 | Kakashi e seus Orientandos — 20+ voluntários, 3 projetos; sem visibilidade consolidada | E4 — sobrecarga de orientação |
| 4 | 💬 | A Comunicação era um Caos — WhatsApp sem rastreamento, e-mail da PRPI mudado, anexo não visualizado | E1 · E2 · E3 · E4 — padrão recorrente |
| 5 | ✨ | O Futuro Chegou — ponto de virada: descoberta do UFCA Connect | — |
| 6 | 🤖 | Segunda-feira Sem Estresse — Kakashi: *"Cria tarefa Revisão Bibliográfica para a Sakura, prazo sexta"* | US01 · US04 |
| 7 | 📱 | Na Biblioteca UFCA — Sakura registra atividades pelo celular sem papel | US07 · US08 |
| 8 | ✅ | Kanban Atualizado — card move para Concluído; sem Excel, sem e-mail | US09 |
| 9 | 🎯 | O Controle Absoluto — Kakashi consulta pendências; resposta: **0**. Zero estresse, zero papelada | US11 · US32 |

**Nota sobre representação visual:** Os quadros do storyboard existem na forma de descrições narrativas neste relatório. As ilustrações visuais foram produzidas na apresentação de slides do projeto (disponível na wiki em `uploads/`), que renderiza cada quadro como um frame ilustrado. A ausência de imagens embutidas neste documento decorre da limitação do formato Markdown para arquivos de imagem desenhados à mão — as descrições acima contêm o mesmo nível de detalhe narrativo exigido para a análise de design.

---

## 8. Requisitos

### 8.1 User Stories — 40 US

Distribuição por prioridade MoSCoW:

| Prioridade | Qtd | Módulos principais |
|---|---|---|
| Must Have | 24 | Assistente IA · relatório · check-in · feed de editais · notificações · dashboards |
| Should Have | 14 | Canal de mensagens · painel estratégico · lista de espera · publicação no feed · comentários kanban |
| Could Have | 2 | Inscrição em evento pelo card do feed (US25) · prorrogação de relatório expirado (US40) |
| Won't Have | 0 | — |

Todas as 24 Must Have foram rastreadas a pelo menos duas fontes independentes na matriz de rastreabilidade.

**US por módulo:**

| Módulo | US | MoSCoW | Persona principal |
|---|---|---|---|
| Assistente com IA | US01 · US02 · US03 · US04 · US05 · US06 · US28 · US29 | M·M·M·M·S·S·S·M | Naruto · Sakura · Kakashi |
| Gestão de Vínculos | US07 · US08 · US09 · US10 · US11 · US12 · US13 · US14 · US15 · US30 · US31 · US32 · US33 · US38 · US39 · US40 | M·M·M·M·M·S·M·M·S·M·M·M·S·S·M·C | Sakura · Kakashi · Iruka |
| Gestão de Eventos | US16 · US17 · US18 · US19 · US20 · US34 · US35 · US36 · US37 | M·M·M·M·S·S·M·M·S | Naruto · Tenten |
| Noticiário | US21 · US22 · US23 · US24 · US25 | M·S·M·S·C | Naruto · Sakura · Kakashi |
| Perfil e Auth. | US26 · US27 | S·S | Shizune |

**Critérios de aceitação selecionados (formato Gherkin):**

**US01 — Consulta institucional em linguagem natural (Must Have)**
```
DADO QUE o estudante está logado e abre o assistente
QUANDO digita "Quais documentos preciso para solicitar auxílio moradia da PRAE?"
ENTÃO o assistente retorna lista de documentos, prazo do edital vigente e link para a PRAE
E a resposta é exibida em até 3 segundos

CENÁRIO DE ERRO: DADO QUE a base de conhecimento não foi atualizada nos últimos 90 dias
QUANDO o estudante pergunta sobre edital vigente
ENTÃO o assistente informa limitação e registra a dúvida no painel do secretário do setor
```

**US10 — Alerta de inatividade de bolsista (Must Have)**
```
DADO QUE bolsista com vínculo ativo não realiza nenhum lançamento por 7 dias corridos
QUANDO o sistema executa verificação diária às 07h
ENTÃO envia e-mail ao orientador com: nome do bolsista, vínculo e data do último registro
E repete o alerta a cada 7 dias enquanto a inatividade persistir
E cessa ao novo lançamento
```

**US39 — Validação de horas antes do envio (Must Have)**
```
DADO QUE o bolsista tenta enviar relatório com campo de horas vazio
QUANDO confirma o envio
ENTÃO o sistema bloqueia, destaca o campo em vermelho e exibe "Preencha o total de horas antes de enviar"

CENÁRIO ALTERNATIVO: campo preenchido com zero
ENTÃO exibe "O total de horas não pode ser zero. Verifique os lançamentos do período"
```

### 8.2 Requisitos de Interação

Os requisitos de interação especificam como o usuário se comunica com o sistema e os padrões de resposta esperados da interface:

| ID | Requisito | Descrição | US |
|---|---|---|---|
| RI01 | Entrada por linguagem natural | O assistente aceita digitação em português informal; sem necessidade de comandos estruturados | US01–US06 |
| RI02 | Interação por toque em cards | Módulos acessados por toque único em card na tela de dashboard; sem menus profundos | US16–US25 |
| RI03 | Feedback visual imediato | Toda ação do usuário (toque, envio, movimentação de card) gera resposta visual em ≤ 1 s | RNF-USA-03 |
| RI04 | Navegação hierárquica com retorno | Breadcrumb ou botão de retorno sempre visível; usuário nunca fica preso em uma tela | RNF-USA-01 |
| RI05 | Kanban por arrastar ou via assistente | Card de tarefa movido por drag-and-drop (desktop) ou por comando ao assistente ("mover para Concluído") | US09 · US03 |
| RI06 | Leitura de QR Code pela câmera | Check-in de evento realizado pela câmera do dispositivo; sem hardware adicional | US19 · US35 |
| RI07 | Validação inline de formulários | Erros sinalizados campo a campo antes do envio; mensagem descritiva específica por tipo de erro | US39 · RNA03 |

### 8.3 BPMN — 4 Processos Modelados

Os processos foram modelados em notação BPMN 2.0 com raias por ator, cobrindo os fluxos críticos identificados nas entrevistas:

| Processo | Raias (atores) | US cobertas | Caminho de exceção |
|---|---|---|---|
| P1 — Registro e Aprovação de Relatório | Bolsista · Orientador · PROCULT · Sistema | US07–US15, US30, US38, US39 | Relatório devolvido com observação → reenvio → nova aprovação (RNA05) |
| P2 — Interação com Assistente com IA | Usuário · Assistente · Base de Conhecimento · Secretário | US01–US06, US29 | Dúvida não resolvida → escalonamento com protocolo (RNI02) |
| P3 — Inscrição em Evento | Participante · Organizador · Sistema | US16–US20, US35, US36 | Lotação atingida → lista de espera → prazo 48h → próximo da fila (RNE02/03) |
| P4 — Criação e Publicação de Evento | Organizador · Aprovador · Sistema | US34–US37, US24 | Conflito de sala → bloqueio com mensagem de conflito (RNE01) |

O processo P1 inclui dois caminhos documentados: o caminho feliz (`rascunho → enviado → aprovado → PDF gerado`) e o caminho de exceção (`enviado → devolvido → corrigido → reenviado → aprovado`), com a regra RNA05 exigindo observação mínima de 20 caracteres na devolução.

### 8.4 Regras de Negócio — 27 Regras

> **Atualização Marco 02:** +6 regras formalizadas na Promessa 04 — RNA07–RNA09 (Gestão de Vínculos, cobrindo lacunas de UC04, UC12 e UC15) e um novo módulo RNAdm01–RNAdm03 (Administração do Sistema, cobrindo UC26–UC28 do ator Administrador Geral).

#### Módulo Assistente com IA (RNI)

| ID | Regra | Condição | Consequência | US |
|---|---|---|---|---|
| RNI01 | Domínio restrito ao contexto UFCA | Pergunta fora dos domínios PRAE · PRPI · PROEX · PROCULT · PROGRAD | Assistente informa o limite e registra a dúvida no painel do secretário | US01 · US05 |
| RNI02 | Escalonamento com protocolo automático | Assistente com confiança < 80% | Cria protocolo com histórico completo para o setor; usuário recebe número de protocolo | US05 |
| RNI03 | Resposta com fonte identificada | Toda resposta informativa | Deve citar setor, edital ou regulamento; sem fonte → escalonamento obrigatório | US01 · US04 |
| RNI04 | Ação exige vínculo ativo | Comandos de ação: criar tarefa, mover card, registrar horas | Executados somente com sessão válida e vínculo ativo | US02 · US03 · US29 |
| RNI05 | Sem notificações proativas | Qualquer evento no sistema | Assistente não envia mensagens sem solicitação; notificações são do módulo de e-mail | US05 · US06 |

#### Módulo Gestão de Vínculos (RNA)

| ID | Regra | Condição | Consequência | US |
|---|---|---|---|---|
| RNA01 | Período de vínculo obrigatório | Lançamento com data fora da vigência do vínculo | Rejeitado com mensagem "Data fora do período do vínculo" | US07 |
| RNA02 | Aprovação hierárquica obrigatória | Relatório mensal enviado pelo bolsista | Aguarda aprovação formal do orientador antes de computar horas | US11 · US13 |
| RNA03 | Horas validadas antes do envio | Campo vazio ou = 0 | Envio bloqueado com mensagem descritiva específica para cada caso | US39 |
| RNA04 | PDF gerado somente após aprovação | Aprovação formal do orientador | PDF consolidado disponibilizado em até 5 min | US13 |
| RNA05 | Devolução exige observação mínima | Orientador tenta devolver relatório | Bloqueado se observação < 20 caracteres; contagem visível no campo | US11 |
| RNA06 | Prorrogação exige protocolo | Relatório com prazo expirado | Sistema gera protocolo à ProEx; relatório bloqueado até resposta institucional | US40 |
| RNA07 *(Marco 02)* | Fallback de integração SIGAA | Integração SIGAA indisponível durante pré-preenchimento de perfil | Campos mantidos em branco para preenchimento manual; usuário informado da indisponibilidade; acesso ao sistema não bloqueado | US27 |
| RNA08 *(Marco 02)* | Campos obrigatórios de tarefa no kanban | Criação de nova tarefa pelo orientador | Tarefa exige título, responsável, prazo e categoria — envio bloqueado com destaque dos campos ausentes | US09 |
| RNA09 *(Marco 02)* | Retenção e notificação de mensagens do canal | Mensagem enviada no canal orientador–bolsista | Registrada com timestamp e remetente; retida pelo período do vínculo + 12 meses após encerramento; destinatário notificado por e-mail em até 5 min | US38 |

#### Módulo Gestão de Eventos (RNE)

| ID | Regra | Condição | Consequência | US |
|---|---|---|---|---|
| RNE01 | QR Code único por inscrição | Inscrição confirmada | QR individual e intransferível; inativado após leitura no check-in | US19 · US35 |
| RNE02 | Vagas controladas automaticamente | Capacidade máxima atingida | Inscrito vai para lista de espera com posição exibida no painel | US18 · US36 |
| RNE03 | Prazo de 48h na lista de espera | Vaga liberada por desistência | Notificação ao próximo da fila; sem confirmação em 48h → passa ao seguinte | US36 |
| RNE04 | Check-in obrigatório para certificado | Geração de certificado | Somente após confirmação de presença por QR Code | US16 · US17 |
| RNE05 | Tipo de participação reflete no certificado | Tipo selecionado na inscrição | Incluído no texto do certificado; bloqueado para alteração após check-in | US35 |

#### Módulo Noticiário e Oportunidades (RNN)

| ID | Regra | Condição | Consequência | US |
|---|---|---|---|---|
| RNN01 | Feed filtrado por perfil por padrão | Usuário acessa o feed | Publicações filtradas por perfil e vínculo ativo automaticamente | US21 · US22 |
| RNN02 | Prazo crítico em destaque | Edital com prazo < 7 dias | Banner "URGENTE" no card + notificação por e-mail aos elegíveis | US21 |
| RNN03 | Preferências salvas entre sessões | Usuário aplica filtros | Preferências persistidas e reaplicadas automaticamente na próxima sessão | US22 · US26 |
| RNN04 | Alertas segmentados por área | Orientador com área de pesquisa/extensão | Editais relevantes entregues separados do informe geral | US21 · US24 |
| RNN05 | Publicação restrita ao setor | Secretário tenta publicar no feed | Publicação permitida somente no feed do setor vinculado à sua conta | US24 |

#### Módulo Administração do Sistema (RNAdm) *(Marco 02)*

| ID | Regra | Condição | Consequência | Caso de Uso |
|---|---|---|---|---|
| RNAdm01 | Alterações de perfil e permissão rastreadas | Administrador Geral cria, edita, desativa ou remove conta ou permissão | Registro imediato no log de auditoria com timestamp, ator, usuário afetado e estado anterior/posterior | UC26 |
| RNAdm02 | Retenção de logs de auditoria | Geração de qualquer entrada no log | Log retido por no mínimo 12 meses; não editável nem excluível pelo Administrador; backup automático | UC27 |
| RNAdm03 | Confirmação obrigatória para parâmetros críticos | Edição de parâmetros globais (SMTP, endpoint SIGAA, intervalos de notificação) | Modal exibe resumo das mudanças; alteração só salva após confirmação explícita; registrada no log | UC28 |

### 8.5 Requisitos Não Funcionais — 25 RNFs

#### Segurança (RNF-SEG · 7)

| ID | Requisito | Critério de aceitação |
|---|---|---|
| RNF-SEG-01 | Autenticação obrigatória | Todos os recursos exigem sessão válida; suporte a SSO institucional |
| RNF-SEG-02 | Controle de acesso por perfil (RBAC) | 5 perfis: Estudante/Bolsista · Orientador · Servidor/Secretário · Organizador · Administrador |
| RNF-SEG-03 | Conformidade com LGPD | Lei n. 13.709/2018: finalidade, necessidade, consentimento e exclusão de dados |
| RNF-SEG-04 | Criptografia de dados | Comunicação via TLS 1.2+; dados sensíveis criptografados em repouso |
| RNF-SEG-05 | Gerenciamento de sessão | Sessões inativas > 30 min encerradas; tokens regenerados após login e ações privilegiadas |
| RNF-SEG-06 | Log de auditoria | Operações críticas registradas: aprovação, publicação, geração de certificado, alteração de vínculo |
| RNF-SEG-07 | Segurança de API | Endpoints exigem token válido; proteção contra CSRF · SQL Injection · XSS · rate limiting |

#### Desempenho (RNF-DES · 6)

| ID | Requisito | Critério de aceitação |
|---|---|---|
| RNF-DES-01 | Tempo de resposta geral | Páginas e consultas carregam em ≤ 2 s sob até 200 usuários simultâneos |
| RNF-DES-02 | Tempo de resposta do Assistente | Resposta ≤ 5 s para base de conhecimento; consultas simples ≤ 3 s (US01) |
| RNF-DES-03 | Disponibilidade | SLA 99,5% das 07h às 22h em dias úteis (≤ 2,5 h de indisponibilidade mensal) |
| RNF-DES-04 | Escalabilidade | Suportar ≥ 500 usuários simultâneos com escalonamento horizontal |
| RNF-DES-05 | Geração de PDFs | Relatórios e certificados gerados em ≤ 10 s após a solicitação |
| RNF-DES-06 | Leitura de QR Code | Fluxo completo de leitura + registro de presença em ≤ 3 s (US19) |

#### Confiabilidade (RNF-CON · 3)

| ID | Requisito | Critério de aceitação |
|---|---|---|
| RNF-CON-01 | Recuperação de falhas | Restauração em ≤ 4 h; mecanismo de failover preserva operações em andamento |
| RNF-CON-02 | Backup automático | Cópias diárias automáticas; RPO ≤ 24 h |
| RNF-CON-03 | Isolamento de módulos | Falha no Assistente com IA não impacta Gestão de Vínculos ou Eventos |

#### Usabilidade (RNF-USA · 3)

| ID | Requisito | Critério de aceitação |
|---|---|---|
| RNF-USA-01 | Curva de aprendizado reduzida | Usuário novo conclui a tarefa principal do seu perfil em ≤ 15 min sem treinamento |
| RNF-USA-02 | Consistência visual | Design system único com paleta, tipografia e componentes padronizados em todos os módulos |
| RNF-USA-03 | Feedback imediato de ações | Toda ação gera resposta visual em ≤ 1 s (confirmação, erro ou indicador de carregamento) |

#### Acessibilidade (RNF-ACE · 3)

| ID | Requisito | Critério de aceitação |
|---|---|---|
| RNF-ACE-01 | Conformidade WCAG 2.1 Nível AA | Interface atende WCAG 2.1 AA para deficiências visuais, motoras e cognitivas |
| RNF-ACE-02 | Compatibilidade com leitores de tela | Elementos interativos com atributos ARIA (roles · labels · descriptions) |
| RNF-ACE-03 | Contraste mínimo de cores | Texto regular: 4,5:1 mínimo; texto grande (≥ 18 pt): 3:1 mínimo |

#### Portabilidade (RNF-POR · 3)

| ID | Requisito | Critério de aceitação |
|---|---|---|
| RNF-POR-01 | Compatibilidade com navegadores | Duas versões mais recentes de Chrome · Firefox · Safari · Edge sem extensões adicionais |
| RNF-POR-02 | Design responsivo | Funcional em smartphones, tablets e desktops sem perda de funcionalidade |
| RNF-POR-03 | Acesso exclusivo via navegador | Sem instalação de software, plugin ou aplicativo nativo |

### 8.6 Matriz de Rastreabilidade — Evidências (Marco 01) e Artefatos de Software (Marco 02)

A matriz do Marco 01 relaciona as 40 User Stories com 9 fontes de **evidência empírica**:

| Fonte | Descrição |
|---|---|
| E1–E4 | Evidências das quatro entrevistas qualitativas |
| SV | Análise de stakeholders (Onion Model) |
| BM | Benchmarking de sistemas de referência |
| HTA | Análise Hierárquica de Tarefas |
| SB | Storyboard (9 quadros) |
| BP | Processos BPMN (P1–P4) |

**Resultado:** 100% das 24 Must Have apresentam rastreabilidade a pelo menos 2 fontes independentes. Nenhum requisito Must Have existe sem evidência empírica de campo.

**Amostras de rastreabilidade (evidência):**

| US | Título | Fontes |
|---|---|---|
| US01 | Consulta institucional via assistente | E1 · E2 · E3 · E4 · HTA2A · BM |
| US10 | Alerta de inatividade de bolsista | E3 · E4 · BP-P1 · SB |
| US11 | Aprovação/devolução de relatório | E2 · E3 · BP-P1 · SB · HTA1A |
| US16 | Certificado automático pós-presença | E1 · BM · BP-P3 · SB |
| US21 | Notificação de edital compatível | E1 · E2 · E4 · SV · RNN02 |
| US39 | Validação de horas antes do envio | E4 · RNA03 · HTA1A · BP-P1 |

> **Atualização Marco 02:** uma segunda matriz — independente e complementar — relaciona as 40 US e as 25 RNFs a **6 artefatos de software** produzidos nas Promessas 03–06 (protótipo, caso de uso, BPMN, jornada, service blueprint, diagrama de interação). Artefato completo: [`pesquisa/matriz-rastreabilidade.md`](pesquisa/matriz-rastreabilidade).

**Cobertura de requisitos funcionais por artefato de software:**

| Artefato | US cobertas | % do total (40 US) |
|---|---|---|
| Protótipo (T1–T23) | 40 | 100% |
| Caso de Uso (UC01–UC25) | 40 | 100% |
| BPMN (P1–P4) | 19 | 48% |
| Mapa de Jornada | 10 | 25% |
| Service Blueprint | 8 | 20% |
| Diagrama de Fluxo de Interação (D1–D5) | 18 | 45% |

Os RNFs de infraestrutura, conformidade legal e arquitetura (`RNF-SEG-03/06/07`, `RNF-DES-03/04`, `RNF-CON-01/02/03`, `RNF-POR-01/03` — 10 dos 25) não têm representação em nenhum artefato de modelagem: são requisitos não funcionais que demandarão artefatos de arquitetura próprios em fase de implementação, e essa lacuna é registrada deliberadamente — não é uma falha de rastreabilidade, mas o limite esperado do que um protótipo e seus modelos de interação conseguem representar antes da implementação real.

**Amostras de rastreabilidade (software):**

| US | Protótipo | Caso de Uso | BPMN | Jornada | Blueprint | Diagrama |
|---|---|---|---|---|---|---|
| US01 | T3 | UC05 | P2 | — | — | D2 |
| US07 | T4 | UC09 | P1 | Sakura Et.2 | Et.2 | D3 |
| US11 | T5 | UC10 | P1 | Kakashi Et.1–8 | Et.4–8 | D3 |
| US16 | T6 | UC20 | P3 | — | — | D4b |
| US39 | T4 | UC09 | P1 | Sakura Et.3 | Et.3 | D3 |

### 8.7 Casos de Uso — UCD e Especificação Descritiva

> Artefato completo: [`pesquisa/diagrama-casos-de-uso.md`](pesquisa/diagrama-casos-de-uso) e [`pesquisa/casos-de-uso-descritivos.md`](pesquisa/casos-de-uso-descritivos).

Os requisitos funcionais foram remodelados em notação UML 2.5.1 de casos de uso, no estilo visual **Blueprint Functionalist** do projeto. A modelagem cobre **9 atores** (7 primários + 2 sistemas externos — SIGAA e Sistema de E-mail) generalizados a partir de um ator abstrato **Usuário Autenticado**, organizados em **6 pacotes** e **28 casos de uso** (UC01–UC28):

| Pacote | Casos de Uso | Foco |
|---|---|---|
| A — Autenticação e Perfil | UC01–UC04 | Login, recuperação de senha, sessão, pré-preenchimento via SIGAA |
| B — Assistente com IA | UC05–UC08 | Interação em linguagem natural, escalonamento, relatório de dúvidas, tutorial |
| C — Gestão de Vínculos | UC09–UC16 | Ciclo completo de relatório mensal, kanban, dashboard, canal formal, prorrogação |
| D — Gestão de Eventos | UC17–UC21 | Criação, inscrição, check-in por QR Code, certificado, painel estratégico |
| E — Noticiário e Oportunidades | UC22–UC25 | Feed personalizado, publicação por setor, inscrição pelo card, preferências |
| F — Administração do Sistema *(Marco 02)* | UC26–UC28 | Gestão de usuários e permissões, logs de auditoria, parâmetros globais |

![Diagrama UCD — Visão Geral](../uploads/ucd-visao-geral.png)

*Diagrama 1 do UCD completo — atores, sistemas externos e associação com os 6 pacotes. Os diagramas por pacote (2–7) e as legendas de notação estão em `pesquisa/diagrama-casos-de-uso.md`.*

A notação segue a convenção UML padrão de `«include»` (o caso base sempre invoca o incluído) e `«extend»` (a extensão insere comportamento opcional sob condição específica). Exemplos centrais: UC05 `«include»` UC06 (toda interação com o assistente pode escalar automaticamente ao secretário); UC09 `«include»` UC10 (todo relatório enviado entra no fluxo de aprovação); UC18 `«include»` UC19 (toda inscrição habilita o check-in); UC24 `«include»` UC18 (inscrição pelo card do feed reaproveita a lógica de inscrição do Pacote D, evitando duplicação).

**Nota de produto:** por definição, o Pacote B (Assistente com IA) nunca se associa diretamente ao Sistema de E-mail — o assistente não dispara notificações proativas (RNI05); todo alerta automático parte de outro pacote, reforçando a separação de responsabilidades entre "responder sob demanda" e "notificar proativamente".

### 8.8 Diagrama de Atividades — 4 Fluxos Modelados

> Artefato completo: [`pesquisa/diagrama-atividades.md`](pesquisa/diagrama-atividades).

Os 4 fluxos priorizados foram modelados em notação UML 2.5 de diagrama de atividades, detalhando decisões, ações e fluxos alternativos do ponto de vista do usuário — nível de detalhe abaixo do BPMN (que modela o processo institucional entre atores) e acima do wireframe (que modela apenas a tela).

| Fluxo | Processo BPMN | Personas | US cobertas | Fluxos alternativos |
|---|---|---|---|---|
| F1 — Assistente com IA | P2 | Sakura · Kakashi | US01–US05, US29 | FA1 ambiguidade (clarificação) · FA2 timeout (RNF-DES-02) |
| F2 — Registro e Aprovação de Relatório | P1 | Sakura · Kakashi · Iruka | US07–US11, US13, US30, US31, US38, US39 | FA1 prazo vencido (US40/UC16/RNA06) · FA2 rascunho salvo |
| F3 — Inscrição e Check-in em Evento | P3 · P4 | Naruto · Tenten | US16–US20, US34–US37 | FA1 criação de evento (Tenten) · FA2 painel estratégico (US37) |
| F4 — Feed de Notícias e Oportunidades | — (fluxo novo) | Naruto · Sakura · Kakashi | US21–US25 | FA1 notificação proativa (US21) · FA2 busca por palavras-chave (US24) |

O Fluxo 2 é o mais complexo dos quatro: modela o ciclo completo de estado do relatório (`rascunho → enviado → aprovado`, com o caminho de exceção `enviado → devolvido → corrigido → reenviado → aprovado`), incluindo a validação de horas (decisão "Horas maior que 0?") e a validação de observação mínima na devolução (decisão "Mínimo 20 caracteres?") — ambas regras de negócio (RNA03, RNA05) tornadas explícitas como pontos de decisão no diagrama, não apenas como texto de regra.

### 8.9 Diagrama de Fluxo de Interação — 5 Diagramas

> Artefato completo: [`pesquisa/diagrama-fluxo-interacao.md`](pesquisa/diagrama-fluxo-interacao).

Complementar ao wireflow (Seção 9.4), o diagrama de fluxo de interação detalha a navegação entre telas com o mesmo rigor visual do design system Blueprint Functionalist, cobrindo 18 das 40 US (45%):

| Diagrama | Escopo | Processo/UC relacionado |
|---|---|---|
| D1 | Visão geral de navegação entre todas as telas | RNF-SEG-01, RNF-SEG-05 |
| D2 | Assistente com IA | P2 · UC05–UC08 |
| D3 | Gestão de Vínculos — Relatório de Atividades | P1 · UC09–UC16 |
| D4a | Criação e Publicação de Evento | P4 · UC17 |
| D4b | Inscrição, Check-in e Certificação | P3 · UC18–UC20 |
| D5 | Noticiário e Oportunidades | UC22–UC25 |

![Diagrama de Fluxo de Interação — D1 Visão Geral](../uploads/dfi-d1-visao-geral.png)

*D1 — visão geral de navegação. Os diagramas D2–D5 e a legenda de notação estão em `pesquisa/diagrama-fluxo-interacao.md`.*

---

## 9. Protótipos — Baixa e Alta Fidelidade

### 9.1 Critérios de Priorização das Telas

Os 4 fluxos priorizados foram selecionados por três critérios convergentes: (1) cobertura das User Stories Must Have, (2) resolução das dores centrais das quatro personas com entrevista e (3) cobertura dos 4 processos BPMN modelados. As 7 telas produzidas cobrem 37 das 40 User Stories especificadas.

### 9.2 Design System — Blueprint Functionalist

Os wireframes adotaram o design system **Blueprint Functionalist**, com os seguintes princípios formais:

| Característica | Aplicação |
|---|---|
| Paleta de cores | Preto (#333333) · cinza claro (#CCCCCC) · cinza fundo (#F0F0F0) · branco (#FFFFFF) exclusivamente |
| Superfícies | Bordas 1 px sólido para containers · 2–4 px para hierarquia |
| Imagens | Retângulos com X de canto a canto (placeholder padronizado) |
| Tipografia | Hierarquia por peso e tamanho, sem uso de cor para distinção |
| Sombras | Ausentes — profundidade por espessura de borda |
| Cantos | 0 px — sem arredondamento em nenhum elemento |
| Fundo | Cinza neutro (#F0F0F0) — referência estética de planta baixa técnica |

A ausência de elementos estéticos é intencional: o wireframe de baixa fidelidade deve comunicar estrutura e hierarquia sem influenciar decisões de estilo visual que pertencem à etapa de alta fidelidade.

### 9.3 Ferramenta Utilizada

Os protótipos foram produzidos com a ferramenta **draw.io** (diagrams.net), versão web, exportados em formato PNG para incorporação no relatório e mantidos em formato `.drawio` (XML mxGraph) no repositório da wiki para edição futura. A ferramenta foi escolhida por ser gratuita, acessível via navegador sem instalação e por suportar exportação em múltiplos formatos. O protótipo entregue neste Marco 01 é de **baixa fidelidade** — sem cores, fontes ou imagens reais — e não possui versão navegável interativa. *(Atualização Marco 02: a versão navegável de alta fidelidade foi implementada — ver Seção 9.6 — substituindo a previsão original de prototipagem no Figma por uma implementação web direta.)*

### 9.4 Wireflow — 7 Telas

O wireflow documenta o fluxo de navegação entre as 7 telas. As setas partem de elementos de interface específicos (botões e cards) identificados nas telas de origem, seguindo a convenção de wireflow orientado a elementos (Barbosa; Silva, 2010). Setas sólidas indicam navegação direta; setas tracejadas indicam navegação condicional por perfil ou ação contextual.

![Wireflow de Navegação — UFCA Connect](../uploads/wireflow.png)

| Tela | Elemento de origem | Destino | Tipo |
|---|---|---|---|
| T1 — Login | Botão **ENTRAR** | T2 — Dashboard | Direta |
| T2 — Dashboard | Card **Assistente** | T3 — Assistente com IA | Direta |
| T2 — Dashboard | Card **Vínculo** | T4 — Dashboard Bolsista | Direta |
| T2 — Dashboard | Card **Eventos** | T6 — Gestão de Eventos | Direta |
| T2 — Dashboard | Card **Noticiário** | T7 — Noticiário | Direta |
| T2 — Dashboard | *(perfil Orientador)* | T5 — Dashboard Orientador | Condicional |
| T3 — Assistente | Botão **Falar com secretário da PRPI** | T4 — Dashboard Bolsista | Condicional |
| T4 — Dashboard Bolsista | Botão **Canal do Orientador** | T5 — Dashboard Orientador | Condicional |

**Descrição das telas:**

| Tela | Persona | Conteúdo principal |
|---|---|---|
| T1 — Login | — | Entrada única com e-mail @ufca.edu.br · senha · botão ENTRAR · link de recuperação |
| T2 — Dashboard Geral | Naruto Uzumaki | Saudação personalizada · banner de alerta de prazo · 4 cards de módulo |
| T3 — Assistente com IA | Sakura Haruno | Input de linguagem natural · resposta com fonte citada · botão de escalonamento |
| T4 — Dashboard do Bolsista | Sakura Haruno | 42h/80h com barra de progresso · próximo prazo · kanban 3 colunas · canal do orientador |
| T5 — Dashboard do Orientador | Kakashi Hatake | Contadores (orientandos/pendentes) · lista com badge verde/vermelho por orientando |
| T6 — Gestão de Eventos | Naruto Uzumaki | Filtros de categoria e período · cards de evento com botão Inscrever-se integrado |
| T7 — Noticiário e Oportunidades | Naruto Uzumaki | Filtros pró-reitoria/categoria · card URGENTE com badge destacado · comunicados |

### 9.5 Decisões de Design Rastreadas

| Decisão | Evidência |
|---|---|
| Alerta de prazo persistente no topo do dashboard (T2) | E1: perda de período letivo por prazo não comunicado oficialmente |
| Progresso de horas com barra visual na tela do bolsista (T4) | E2: falta de visibilidade do total acumulado no mês |
| Botão de canal formal orientador–bolsista na tela T4 | E2: comunicação via WhatsApp sem histórico rastreável |
| Resposta do assistente com fonte citada (T3) | E2: toda ação precisa de comprovante legível |
| Badge verde/vermelho por orientando na tela T5 | E4: sem visibilidade consolidada dos orientandos por status |
| Validação obrigatória de horas com feedback descritivo | E4: campo esquecido com frequência no SIGAA (US39) |
| Notificação automática no painel do servidor | E3: cobranças manuais por WhatsApp toda segunda-feira |
| Banner URGENTE em destaque no feed (T7) | RNN02 + E1 · E2 · E4: editais com prazo < 7 dias frequentemente perdidos |

### 9.6 Protótipo de Alta Fidelidade (Hi-Fi) — v1.1 → v1.6 (backlog de usabilidade zerado · cobertura completa das 40 US)

> Artefato completo: [`pesquisa/prototipos.md`](pesquisa/prototipos.md) § Seção 6. Protótipo navegável: [`https://viniramon1.github.io/ufca-connect/prototipo/`](https://viniramon1.github.io/ufca-connect/prototipo/).

**Ferramenta e implementação:** o protótipo foi implementado como SPA (Single-Page Application) em HTML + JavaScript vanilla, publicado em GitLab Pages — decisão que substituiu o plano original de prototipagem em Figma (Seção 9.3), priorizando um protótipo genuinamente navegável e testável com usuários reais, incluindo persistência de estado em `localStorage` e dados de mock realistas (não Lorem Ipsum): projeto PIBIC-AF de Sakura, orientandos de Kakashi, eventos e notícias da UFCA.

**Cobertura:** 23 telas (T1–T23) — as 7 do wireflow original mais 16 novas (dashboards de administração, notificações, ajuda, perfil, formulários de evento e edital, relatório de dúvidas frequentes e painel estratégico de evento) — cobrindo **as 40 User Stories especificadas (100%)**, UC01–UC25 e a regra RNA06/US40 de prorrogação.

**Design system (tokens):**

| Token | Valor | Uso |
|---|---|---|
| `--primary` | `#1555A0` → `#4A2415` (v1.3) | Cor de destaque institucional |
| `--ink` | `#0F2745` | Texto principal |
| `--ground` | `#EFF3FA` → `#F5EDE0` (v1.3) | Fundo da aplicação |
| `--success` / `--warn` / `--danger` | Verde / laranja / vermelho | Estados semânticos |
| Tipografia | Georgia (títulos) · system-ui (corpo) | Hierarquia visual |
| Tema | Duplo (`prefers-color-scheme` + toggle) → modo claro fixo (v1.3) | Ver correção PAL abaixo |

**4 fluxos interativos implementados:** F1 — Assistente (chat com indicador de digitação de 1,2–1,8s); F2 — Kanban + Relatório (drag-and-drop com horas incrementando/decrementando automaticamente); F3 — Eventos (listagem → detalhe → inscrição → QR Code); F4 — Noticiário (feed → detalhe → candidatura a edital).

**Evolução por versão — rastreabilidade de correções:**

| Versão | Gatilho | Correções | Destaque |
|---|---|---|---|
| v1.1 | Code review interno | 10 correções funcionais | T4b inacessível, kanban inflando horas, dados hardcoded entre personas |
| v1.2 | Inspeção CAEQ + AH (Seção 10.2) | 4 correções Sev. 3 | Validação de horas, badge com tooltip, destaque de campo devolvido, busca de orientandos |
| v1.3 | Teste de usabilidade P06 (Seção 10.4) | 6 correções Sev. 2 | Handle visual no kanban, campo de tipo de participação, banner de confirmação, **paleta de cores redesenhada para identidade UFCA** |
| v1.4 | Backlog de inspeção (Seção 10.2) | 11 correções Sev. 2 | Legendas de progresso, ordenação por prioridade, glossário de termos institucionais, modal de confirmação no kanban, indicadores de carregamento e sincronização |
| v1.5 | Revisão do relatório técnico do Marco 02 | 2 correções finais — **backlog de usabilidade zerado** | Hierarquia visual no dashboard do bolsista (prazo e status isolados no topo, kanban rotulado como contexto secundário — C02); filtro por categoria + marcação de "lida" no noticiário (C08) |
| v1.6 | Revisão de cobertura de requisitos do relatório técnico do Marco 02 | 3 telas novas — **cobertura de requisitos completada (40/40 US)** | T17b — Relatório de Dúvidas Frequentes (US06/UC07); T18b — Painel Estratégico do Evento com contador operacional por trilha (US20) e taxa de presença + exportação CSV real (US37) |

A mudança de paleta em v1.3 (de azul/cinza genérico para marrom/laranja/creme) é o exemplo mais direto de rastreabilidade entre avaliação e design neste projeto: 3 dos 10 participantes do teste de usabilidade mencionaram **espontaneamente** — sem que a pergunta fosse feita diretamente — que a identidade visual não parecia alinhada à UFCA. A recorrência do comentário não solicitado motivou a mudança de paleta e a inclusão da pergunta sobre identidade visual no roteiro revisado (Seção 10.4).

**Cobertura de requisitos (v1.6):** a matriz de rastreabilidade (Seção 8.6) e a validação de artefatos (`pesquisa/validacao-artefatos.md`) já registravam as 40 US como cobertas pelo protótipo, mas essa checagem cruzada tomava como evidência os UCs correspondentes (UC07, UC19, UC21), não uma tela funcional verificada em código. Ao revisar o código-fonte diretamente (`/c/Users/vinic/Documents/g11/public/index.html`), confirmou-se que 3 User Stories não tinham implementação real: **US06** (relatório de dúvidas frequentes) existia apenas como um botão com `toast()` sem conteúdo; **US20** e **US37** (contador por trilha e painel estratégico) não tinham nenhum código correspondente — o conceito de "trilha" nem existia no modelo de dados de eventos. As três foram implementadas em v1.6, elevando a cobertura real do protótipo de 38/40 para **40/40 User Stories**, verificada em navegador sem erros de console.

---

## 10. Validação e Avaliação de Usabilidade

> Seção integralmente nova no Marco 02. Aplica ISO 9241-11:2018 (efetividade, eficiência e satisfação em contexto de uso) em dois momentos: antes de existir o protótipo hi-fi (Seção 10.1, pré-prototipagem) e depois dele, por inspeção especialista (Seção 10.2) e por teste com usuários reais (Seções 10.3–10.4).

### 10.1 Validação Pré-Protótipo — Inspeção Heurística Individual e Cognitive Walkthrough

> Artefato completo: [`pesquisa/validacao-artefatos.md`](pesquisa/validacao-artefatos.md).

Antes de implementar o protótipo hi-fi, os wireframes de baixa fidelidade (Seção 9.5) foram avaliados por dois métodos complementares — Avaliação Heurística (Nielsen, 1994), que encontra maior volume de problemas, e Cognitive Walkthrough (Wharton et al., 1994), que encontra problemas de aprendizabilidade com severidade média maior. A literatura confirma que os dois métodos usados juntos maximizam a cobertura de tipos de problema (PMC9206256 — *BMC Medical Informatics*, 2022).

**Inspeção heurística individual sobre os wireframes** (nota metodológica: 1 avaliador tem cobertura esperada de ~35%, não substitui uma HE formal de 3–5 avaliadores com ~75% de cobertura — Nielsen, 1992; serve como guia de prioridades para o hi-fi):

| Severidade | Qtd. | Exemplos |
|:---:|:---:|---|
| 4 — Catastrófico | 1 | HE-P01: campo de horas sem validação (E4) |
| 3 — Maior | 4 | HE-P02 status sem destaque · HE-P03 sem histórico na aprovação · HE-P04 erro do assistente sem tela · HE-P05 devolução sem confirmação |
| 2 — Menor | 4 | HE-P06 sem confirmação de inscrição · HE-P07 sem padrão de botões · HE-P08 sem filtro no dashboard · HE-P09 feed sem hierarquia |
| 1 — Cosmético | 1 | HE-P10 termos do SIGAA sem tradução |

**Resultado ao final do hi-fi v1.1:** 7 dos 10 problemas corrigidos, 3 parcialmente corrigidos (HE-P05, HE-P08, HE-P09 — cada um reaparece como problema específico na inspeção pós-protótipo: H06/C07, H08, e ausência de banner URGENTE, respectivamente), 0 não corrigidos.

**Cognitive Walkthrough** — aplicado a dois fluxos críticos com a persona Sakura como usuária novata (nunca usou o sistema), respondendo às 4 perguntas de Wharton et al. a cada passo:

| Fluxo | Passos avaliados | Problemas encontrados |
|---|:---:|---|
| F2 — Envio do Relatório Mensal | 8 | CW-01 (retroatividade não óbvia, Sev. 2) · CW-02 (CTA de envio pode não ser visível, Sev. 3) · **CW-03 (sem tela de confirmação — usuário não distingue "salvo" de "enviado", Sev. 4)** |
| F1 — Primeira Interação com o Assistente | 7 | CW-04 (botão pular tutorial pouco visível, Sev. 2) · CW-05 (placeholder sem exemplo real, Sev. 2) · CW-06 (sem indicador de carregamento durante 3–5s, Sev. 3) |

CW-03 (severidade 4) e HE-P01 (severidade 4) foram os dois problemas de prioridade máxima antes da prototipagem hi-fi — ambos corrigidos com validação obrigatória e tela de confirmação, hoje presentes em T9b.

### 10.2 Inspeção de Usabilidade Pós-Protótipo — CAEQ + Avaliação Heurística

> Artefato completo: [`pesquisa/inspecao-usabilidade.md`](pesquisa/inspecao-usabilidade.md) · Norma: ISO 9241-11:2018.

Com o protótipo hi-fi v1.1 publicado, uma nova rodada de inspeção (1 avaliador — mesma limitação metodológica documentada) aplicou dois métodos: **CAEQ** — 8 Critérios Ergonômicos de Bastien & Scapin (1993): Condução, Carga de trabalho, Controle explícito, Adaptabilidade, Gestão de erros, Consistência, Significado dos códigos, Compatibilidade — e **Avaliação Heurística** com as 10 heurísticas de Nielsen (1994).

**18 problemas identificados** (0 catastróficos):

```mermaid
pie title Distribuição por severidade (18 problemas — v1.1)
    "Sev. 3 — Maior (4)" : 4
    "Sev. 2 — Menor (13)" : 13
    "Sev. 1 — Cosmético (1)" : 1
```

Os 4 problemas de Severidade 3 foram corrigidos imediatamente na v1.2: **C03** (mensagem de validação de horas genérica), **H02** (badge de pendentes sem tooltip), **H04** (campo de correção não destacado) e **H08** (dashboard do orientador sem busca). Os 13 problemas de Severidade 2 e 1 de Severidade 1 formaram o backlog que foi integralmente resolvido ao longo das versões v1.3, v1.4 e v1.5 (Seção 10.5).

### 10.3 Registro de Inconsistências entre Artefatos

> Artefato completo: [`pesquisa/registro-inconsistencias.md`](pesquisa/registro-inconsistencias.md).

Verificação cruzada em três níveis — interna por artefato, entre artefatos interdependentes (US × UC × Protótipo × Blueprint) e protótipo × documentação — identificou **13 inconsistências (I01–I13)**: 2 de acessibilidade WCAG (contraste insuficiente, `aria-label` ausente), 3 de itens especificados na validação pré-protótipo mas implementados apenas parcialmente no hi-fi, 1 de documentação metodológica imprecisa, 3 de divergência entre artefatos (ex.: Service Blueprint sem referência ao canal de mensagens implementado no protótipo) e 4 de mensagem/feedback insuficiente no protótipo (posteriormente formalizadas como C03/H02/H04/H08 na inspeção da Seção 10.2). Das 13, **12 foram corrigidas** entre as versões v1.0→v1.1→v1.2 do protótipo; **1 permanece pendente** (I08 — swim lanes do wireflow D3/D4b, sob responsabilidade de Antônio Lô).

### 10.4 Teste de Usabilidade com Usuários Reais

> Artefatos completos: [`pesquisa/roteiro-teste-usabilidade.md`](pesquisa/roteiro-teste-usabilidade) (instrumento) e [`pesquisa/resultados-teste-usabilidade.md`](pesquisa/resultados-teste-usabilidade) (resultados).

**Instrumento:** roteiro com 11 seções cobrindo objetivo, público-alvo (5 perfis: Bolsista, Orientador, Estudante, Organizador de Eventos, Secretário de Setor), técnicas (observação direta, think aloud, SEQ pós-tarefa, SUS pós-teste, entrevista semiestruturada), métricas de efetividade/eficiência/satisfação, 10 tarefas distribuídas por perfil, cronograma de sessão, roteiro do moderador passo a passo e TCLE.

**1ª rodada aplicada em 11–12/08/2026** — 10 participantes, 10 sessões, **0 incidentes técnicos**:

| Indicador | Resultado |
|---|---|
| Escore SUS médio | **91,25 — Excelente (Grade A, escala Sauro & Lewis: ≥ 90,9)** |
| Perfis cobertos | Orientador (1) · Bolsista (3) · Aluno de Graduação (6) |
| Perfis não cobertos como primários | Organizador de Eventos · Secretário de Setor |
| SUS por perfil | Bolsista 97,5 (A+) · Orientador 95,0 (A+) · Aluno de Graduação 87,5 (B) |
| Único problema de efetividade | T3 — Kanban drag-and-drop: 3/3 bolsistas concluíram apenas com ajuda do moderador (SEQ 6,0) |

**Achados qualitativos espontâneos** (não induzidos pelo roteiro original):
- **Identidade visual** (3/10 participantes): "paleta de cores mais alinhada com as cores da universidade" (P1) · "o design mais claro" (P3) · "a questão das cores" (P6) — motivou a mudança de paleta em v1.3 (Seção 9.6)
- **Assistente com IA** como maior surpresa positiva da sessão (P2, P3) — nenhum participante relatou dificuldade
- **Integração com o SIGAA** questionada por P1 (Orientador) — preocupação de infraestrutura fora do escopo do protótipo, mas relevante para a percepção de valor real

**Deficiência de protocolo identificada:** o tempo de execução foi registrado como faixa-meta ("até 30s") em vez de valor cronometrado real em todas as fichas da 1ª rodada — limitação que impede análise de eficiência baseada em tempo; corrigida no roteiro revisado para a 2ª rodada.

### 10.5 Ciclo de Correções — Rastreabilidade de Achado a Correção

A tabela consolida a evolução do backlog de usabilidade ao longo de todo o processo de avaliação — da inspeção pré-protótipo ao teste com usuários reais:

| Versão | Gatilho da correção | Sev. 3 abertos | Sev. 2 abertos | Sev. 1 abertos | Total aberto |
|---|---|:---:|:---:|:---:|:---:|
| v1.1 (pós-inspeção CAEQ+AH) | Inspeção Seção 10.2 | 4 | 13 | 1 | 18 |
| v1.2 (correções P05) | 4 correções Sev. 3 | **0** | 13 | 1 | 14 |
| v1.3 (pós-teste de usabilidade) | 6 correções — 2 do backlog de inspeção + 4 novas do teste P06 | 0 | 12 | 1 | 13 |
| v1.4 (backlog de inspeção) | 11 correções Sev. 2 | 0 | **1** | 1 | **2** |
| v1.5 (revisão do relatório — Marco 02) | 2 correções finais (C02, C08) | 0 | **0** | **0** | **0** |

O backlog de Severidade 3 foi **zerado** já na v1.2. Ao final da v1.4 restavam 2 itens — **C02** (densidade informacional do dashboard, Sev. 2) e **C08** (feed sem marcação de lido/filtro por perfil, Sev. 1) — uma divergência que a checagem cruzada exigida por este próprio trabalho expôs: o Changelog do projeto resumia a v1.4 como "backlog zerado" citando apenas C02, enquanto a tabela detalhada de `registro-problemas-usabilidade.md` mostrava os dois itens ainda abertos. Em vez de escolher qual registro estava certo, ambos os problemas foram corrigidos diretamente no protótipo durante a revisão deste relatório (v1.5): hierarquia visual explícita no dashboard do bolsista (C02) e filtro por categoria + marcação de "lida" no noticiário (C08). **O backlog de usabilidade está, agora, genuinamente zerado — 0 problemas abertos de qualquer severidade.**

**Recomendações para a 2ª rodada de teste** (registradas em `resultados-teste-usabilidade.md` § 6): recrutar 1 Organizador de Eventos e 1 Secretário de Setor como perfis primários; cronometrar o tempo real de cada tarefa em segundos; preencher a ficha de observação durante a execução, não ao final da sessão.

> **Nota de escopo:** a tabela acima rastreia exclusivamente o backlog de *usabilidade* (problemas de interação, CAEQ/AH). A v1.6 do protótipo (Seção 9.6) não aparece nela porque resolve uma lacuna diferente — *cobertura de requisitos* (3 User Stories sem tela funcional) — identificada por verificação direta de código, não por inspeção ou teste de usabilidade.

---

## 11. Conclusão

### 11.1 Síntese dos Resultados

O trabalho demonstrou que os problemas de comunicação e rastreabilidade na UFCA não são falhas de comportamento dos usuários, mas consequências diretas de um ecossistema institucional não integrado. Os 4 perfis entrevistados desenvolveram as mesmas estratégias de adaptação — WhatsApp, planilhas, Trello — porque as ferramentas oficiais não entregam o que precisam: visibilidade de status, alertas automáticos e rastreabilidade das ações.

O UFCA Connect foi especificado para resolver esse problema de forma sistêmica, não como uma camada adicional de complexidade, mas como substituição dos workarounds informais por um único ponto de entrada institucional. A plataforma integra quatro módulos funcionais — Assistente com IA, Gestão de Vínculos, Gestão de Eventos e Noticiário — que juntos eliminam os padrões de fricção identificados em todos os quatro perfis.

**O Marco 02 fechou o ciclo que o Marco 01 deixou em aberto:** a especificação deixou de ser apenas teórica — o protótipo de alta fidelidade navegável foi construído, publicado, testado com 10 usuários reais e corrigido em seis versões rastreáveis (v1.1 → v1.6), atingindo dois marcos de qualidade independentes: o backlog de usabilidade **zerado** em todas as severidades (v1.5) e a cobertura de requisitos **completada em 40/40 User Stories** (v1.6). O escore SUS de 91,25 (Grade A — Excelente) é a primeira evidência quantitativa de que a solução especificada no Marco 01 de fato resolve os problemas para os quais foi desenhada, na percepção dos próprios usuários-alvo.

Artefatos produzidos ao longo do trabalho:

| Categoria | Marco 01 | Acrescentado no Marco 02 |
|---|---|---|
| Requisitos | 40 User Stories · 21 regras de negócio · 25 RNFs | +6 regras de negócio (27 total: RNA07–09, RNAdm01–03) |
| Modelagem funcional | 4 BPMNs · matriz de rastreabilidade 40×9 (evidência) | UCD + 28 Casos de Uso descritivos · 4 Diagramas de Atividades · 5 Diagramas de Fluxo de Interação · matriz de rastreabilidade 40 US + 25 RNF × 6 artefatos de software |
| Usuário e experiência | 6 personas PATHY 4.1 + CHATY 2.0 · mapa de jornada (1 persona, 10 etapas) | Mapa de jornada expandido (2 personas, 8+9 etapas) · Service Blueprint (5 camadas · 8 etapas) |
| Prototipagem | 7 wireframes de baixa fidelidade com wireflow | Protótipo Hi-Fi navegável — 23 telas, 6 versões (v1.1→v1.6), cobertura de 40/40 US, publicado em produção |
| Avaliação | — (nenhuma avaliação formal) | Inspeção heurística pré-protótipo (10 problemas) · Cognitive Walkthrough (6 problemas) · Inspeção CAEQ+AH pós-protótipo (18 problemas) · Registro de 13 inconsistências · Teste de usabilidade com 10 usuários reais (SUS 91,25) |

### 11.2 Contribuições Esperadas para os Usuários

| Perfil | Problema eliminado | Ganho concreto | Validado no teste de usabilidade? |
|---|---|---|---|
| Calouro | Prazo não comunicado e orientação parcial | Alertas automáticos antecipados + assistente com próximo passo sempre disponível | Sim — T6/T7/T8, SEQ 7,0 |
| Bolsista | Bolsa bloqueada por pendência invisível | Status do vínculo em destaque + notificação antes do prazo | Sim — T4, SEQ 7,0; SUS 97,5 |
| Gestor de bolsistas | Cobranças manuais semanais por WhatsApp | Dashboard único com alertas automáticos de inatividade | Perfil não testado na 1ª rodada |
| Orientador | 20+ orientandos sem visibilidade consolidada | Painel com badge de status por orientando + feed filtrado por área | Sim — T5, SEQ 7,0; SUS 95,0 |
| Secretária | Perguntas repetitivas no balcão | Bot institucional com base de conhecimento atualizada centralmente | Perfil não testado na 1ª rodada |
| Organizador | Check-in manual e certificados em papel | QR Code + certificado automático pós-presença, sem custo adicional | Parcial — T9 testado em bloco secundário (P1), sem perfil primário |

### 11.3 Limitações

- As entrevistas originais foram conduzidas com 4 participantes, limitando a generalização dos achados para outros cursos e campi da UFCA
- Todas as inspeções de usabilidade (pré e pós-protótipo) foram conduzidas por 1 avaliador — cobertura esperada de ~35%, não uma Avaliação Heurística formal (que exigiria 3–5 avaliadores independentes para ~75% de cobertura)
- O teste de usabilidade (1ª rodada) não recrutou participantes primários dos perfis Organizador de Eventos e Secretário de Setor — 2 dos 6 perfis do sistema permanecem sem validação direta
- O tempo de execução das tarefas foi registrado como faixa-meta, não como valor cronometrado real — impede análise formal de eficiência por tempo nesta rodada
- A integração técnica com o SIGAA não foi especificada em nível de API; permanece como a principal dúvida técnica levantada por um participante do teste (orientador, P1)
- 1 inconsistência entre artefatos (I08 — swim lanes do wireflow D3/D4b) permanece em aberto, sob responsabilidade de Antônio Lô — o backlog de problemas de usabilidade (C02, C08) foi zerado na v1.5 durante a revisão deste relatório (Seção 10.5)

### 11.4 Trabalhos Futuros

- **2ª rodada de teste de usabilidade** recrutando ao menos 1 Organizador de Eventos e 1 Secretário de Setor como perfis primários, com cronometragem real de tempo por tarefa
- Especificação técnica da integração com o SIGAA (SSO institucional — RNF-SEG-01, perfil pré-preenchido — US27), tratando a dúvida levantada no teste de usabilidade como requisito de próxima etapa
- Resolução do único item de rastreabilidade remanescente: I08 (swim lanes D3/D4b, sob responsabilidade de Antônio Lô)
- Ampliação da inspeção especialista para 3–5 avaliadores independentes, elevando a cobertura esperada de ~35% para ~75%
- Implementação do MVP em produção: módulo Assistente com IA (US01–US06) + Gestão de Vínculo (US07–US15, US30–US32, US39), com a arquitetura de dados e a integração real substituindo o mock atual do protótipo

---

## Referências

- BARBOSA, S. D. J.; SILVA, B. S. **Interação Humano-Computador**. Rio de Janeiro: Elsevier, 2010.
- BRASIL. **Lei n. 13.709, de 14 de agosto de 2018 — Lei Geral de Proteção de Dados Pessoais (LGPD)**. Diário Oficial da União, 2018. Disponível em: http://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
- FERREIRA, B. et al. **PATHY 4.1 — Modelo de Análise de Personas com Hierarquia de Rendimento**. Anais do XXII Simpósio Brasileiro de Fatores Humanos em Sistemas Computacionais (IHC), 2022.
- FERREIRA, B. et al. **CHATY 2.0 — Modelo de Análise de Canal para Rendimento**. Anais do XXIII Simpósio Brasileiro de Fatores Humanos em Sistemas Computacionais (IHC), 2023.
- PRESSMAN, R. S.; MAXIM, B. **Engenharia de Software: Uma Abordagem Profissional**. 8. ed. Porto Alegre: AMGH, 2016.
- REINEHR, Sheila. **Engenharia de requisitos**. Porto Alegre, RS: Grupo A, 2020. E-book. ISBN 9786556900674.
- SOMMERVILLE, Ian; QUEIROZ, Luiz Claudio. **Engenharia de software**. 10. ed. São Paulo: Pearson Education do Brasil, 2018. ISBN 9788543024974.
- VAZQUEZ, Carlos Eduardo; SIMÕES, Guilherme Siqueira. **Engenharia de requisitos: software orientado ao negócio**. 1. ed. Rio de Janeiro: Brasport, 2016.
- WAZLAWICK, R. S. **Análise e Projeto de Sistemas de Informação Orientados a Objetos**. 2. ed. Rio de Janeiro: Elsevier, 2011.
- W3C. **Diretrizes de Acessibilidade para Conteúdo Web (WCAG) 2.1** — Tradução autorizada para o português brasileiro. 2020. Disponível em: https://www.w3.org/Translations/WCAG21-pt-BR/
- OMG. **Business Process Model and Notation (BPMN) Versão 2.0**. Object Management Group, 2011.

**Referências acrescentadas no Marco 02 (validação, usabilidade e modelagem UML):**

- BASTIEN, J. M. Christian; SCAPIN, Dominique L. **Ergonomic Criteria for the Evaluation of Human-Computer Interfaces**. Rocquencourt: INRIA, 1993.
- BITNER, Mary Jo; OSTROM, Amy L.; MORGAN, Felicia N. **Service Blueprinting: A Practical Technique for Service Innovation**. California Management Review, v. 50, n. 3, p. 66–94, 2008.
- BROOKE, John. **SUS: A Quick and Dirty Usability Scale**. In: JORDAN, P. W. et al. (Ed.). **Usability Evaluation in Industry**. Londres: Taylor & Francis, 1996.
- ISO — INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. **ISO 9241-11:2018 — Ergonomics of human-system interaction — Part 11: Usability: Definitions and concepts**. Genebra: ISO, 2018.
- NIELSEN, Jakob. **Usability Engineering**. San Francisco: Morgan Kaufmann, 1994.
- NIELSEN, Jakob. **Finding Usability Problems Through Heuristic Evaluation**. Proceedings of ACM CHI'92, p. 373–380, 1992.
- OMG. **Unified Modeling Language (UML) Versão 2.5.1**. Object Management Group, 2017.
- SAURO, Jeff; LEWIS, James R. **Quantifying the User Experience: Practical Statistics for User Research**. 2. ed. Cambridge, MA: Morgan Kaufmann, 2016.
- WHARTON, Cathleen et al. **The Cognitive Walkthrough Method: A Practitioner's Guide**. In: NIELSEN, J.; MACK, R. L. (Ed.). **Usability Inspection Methods**. Nova York: John Wiley & Sons, 1994.
- ZHANG, Ye et al. **Comparing the Value of Heuristic Evaluation and Cognitive Walkthrough for Improving the Usability of a Mobile Health App**. BMC Medical Informatics and Decision Making, v. 22, art. 260, 2022. Disponível em: https://pmc.ncbi.nlm.nih.gov/articles/PMC9206256/

---

## Apêndices

### Apêndice A — Artefatos Produzidos

| Artefato | Arquivo wiki | Promessa |
|---|---|---|
| Análise de entrevistas | `pesquisa/analise-entrevistas.md` | 01 |
| Benchmarking por funcionalidade | `pesquisa/benchmarking.md` | 01 |
| Roteiros de entrevista (E1–E4) | `pesquisa/roteiros-entrevista.md` | 01 |
| Onion Model + stakeholders | `pesquisa/stakeholders.md` | 01 |
| Perfis de usuário | `pesquisa/perfis-usuario.md` | 01 |
| User Stories (US01–US40) | `pesquisa/user-stories.md` | 02 |
| BPMN + matriz de rastreabilidade 40×9 | `pesquisa/bpmn-rastreabilidade.md` | 02 |
| HTA + Storyboard | `pesquisa/hta-storytelling.md` | 02 |
| Personas PATHY 4.1 + CHATY 2.0 | `pesquisa/personas-empatia.md` | 03 |
| Mapa de empatia | `pesquisa/mapa-empatia.md` | 03 |
| Mapa de jornada (Sakura) | `pesquisa/jornada-usuario.md` | 03 |
| Regras de negócio + RNF | `pesquisa/regras-rnf.md` | 03 |
| Protótipos + wireflow | `pesquisa/prototipos.md` | 03 |
| Wireflow — arquivo-fonte (draw.io) | `uploads/wireflow.drawio` | 03 |
| Wireflow — exportação (PNG) | `uploads/wireflow.png` | 03 |
| Diagrama de Casos de Uso (UCD) | `pesquisa/diagrama-casos-de-uso.md` | 03 |
| Casos de Uso Descritivos (UC01–UC28) | `pesquisa/casos-de-uso-descritivos.md` | 03 |
| Diagrama de Fluxo de Interação (D1–D5) | `pesquisa/diagrama-fluxo-interacao.md` | 03/04 |
| Matriz de Rastreabilidade (US/RNF × 6 artefatos) | `pesquisa/matriz-rastreabilidade.md` | 03 |
| Mapa de Jornada expandido (Sakura + Kakashi, v2.2) | `pesquisa/jornada-usuario.md` | 04 |
| Service Blueprint | `pesquisa/service-blueprint.md` | 04 |
| Validação de Artefatos (HE pré-protótipo + Cognitive Walkthrough) | `pesquisa/validacao-artefatos.md` | 04 |
| Protótipo Hi-Fi v1.1 (21 telas, publicado) | `pesquisa/prototipos.md` § 6 · `https://viniramon1.github.io/ufca-connect/prototipo/` | 04 |
| Declaração de uso de IA (atualizada com o uso ampliado do Marco 02) | `projeto/declaracao-ia.md` | 04 / Revisão Marco 02 |
| Diagramas de Atividades (F1–F4) | `pesquisa/diagrama-atividades.md` | 05 |
| Inspeção de Usabilidade (CAEQ + AH pós-protótipo) | `pesquisa/inspecao-usabilidade.md` | 05 |
| Registro de Inconsistências (I01–I13) | `pesquisa/registro-inconsistencias.md` | 05 |
| Registro de Problemas de Usabilidade e Correções (v1.1→v1.5, backlog zerado) | `pesquisa/registro-problemas-usabilidade.md` | 05/06 |
| Protótipo Hi-Fi v1.2 (4 correções Sev. 3) | `uploads/ufca-connect-prototipo-v1.2.html` | 05 |
| Roteiro de Teste de Usabilidade | `pesquisa/roteiro-teste-usabilidade.md` | 06 |
| Resultados do Teste de Usabilidade (SUS 91,25) | `pesquisa/resultados-teste-usabilidade.md` | 06 |
| Protótipo Hi-Fi v1.3/v1.4/v1.5 (backlog de usabilidade zerado) | `https://viniramon1.github.io/ufca-connect/prototipo/` | 06 |
| Protótipo Hi-Fi v1.6 (US06/US20/US37 implementadas — cobertura 40/40 US) | `https://viniramon1.github.io/ufca-connect/prototipo/` | Revisão Marco 02 |
| Atas de Reunião do Marco 02 (Reuniões 10–13) | `projeto/atas-reuniao.md` | 04–06 |

### Apêndice B — Instrumentos de Pesquisa

Os instrumentos utilizados na investigação com usuários estão disponíveis integralmente na wiki do projeto:

| Instrumento | Localização | Descrição |
|---|---|---|
| Roteiros de entrevista (E1–E4) | `pesquisa/roteiros-entrevista.md` | Roteiros semiestruturados adaptados por perfil — 4 dimensões temáticas por entrevista |
| Survey quantitativo | Aplicado ao final de cada entrevista | 4 indicadores: dificuldade de localização (1–5) · ferramentas utilizadas · situações problemáticas · impacto percebido do assistente com IA |
| Análise temática | `pesquisa/analise-entrevistas.md` | Transcrição, padrões recorrentes e tabela de recorrência por entrevista |
| Roteiro de teste de usabilidade *(Marco 02)* | `pesquisa/roteiro-teste-usabilidade.md` | 11 seções: objetivo, público-alvo, técnicas (observação, think aloud, SEQ, SUS, entrevista), 10 tarefas por perfil, roteiro do moderador |
| Questionário SUS *(Marco 02)* | `pesquisa/roteiro-teste-usabilidade.md` § 10 | System Usability Scale (Brooke, 1996) — 10 itens, escala Likert 1–5 |
| Termo de Consentimento Livre e Esclarecido *(Marco 02)* | `pesquisa/roteiro-teste-usabilidade.md` § 11 | Modelo resumido aplicado antes de cada sessão de teste |
| Fichas de observação e resultados *(Marco 02)* | `pesquisa/resultados-teste-usabilidade.md` | 10 participantes · SEQ por tarefa · escores SUS individuais · entrevistas pós-teste |

### Apêndice C — Equipe e Divisão de Trabalho

| Integrante | Papel | Contribuições principais (Marco 01) | Contribuições principais (Marco 02) |
|---|---|---|---|
| Vinicius Ramon | Product Owner · Moderador | User Stories · BPMN · Rastreabilidade · Wireflow · Protótipos · Stakeholders · Perfis de usuário · Issue Boards · Gestão da Wiki · Relatório Técnico | Inspeção de Usabilidade (CAEQ+AH) · Registro de Inconsistências · Validação de Artefatos · Matriz de Rastreabilidade (software) · Protótipo Hi-Fi (implementação e correções v1.1–v1.6) · Gestão da Wiki · Relatório Técnico |
| Antônio Lô | Pesquisador | Benchmarking · HTA · Storyboard · Regras de negócio · RNF · Atas de Reunião · Slides | Diagrama de Casos de Uso (UCD) · Casos de Uso Descritivos · Diagrama de Fluxo de Interação · Diagramas de Atividades · RNA07–09 / RNAdm01–03 · Atas de Reunião · Slides |
| Ambos | — | Entrevistas E1–E4 · Roteiros de entrevista · Personas · Análise de entrevistas · Mapa de empatia · Mapa de jornada (contribuição conjunta) | Mapa de Jornada expandido · Service Blueprint · Roteiro de Teste de Usabilidade · Moderação e aplicação do teste (10 sessões) · Resultados do Teste de Usabilidade |

> As atas de reunião referentes ao Marco 02 (Reuniões 10–13) foram entregues por Antônio Lô e formam um documento próprio, separado das Reuniões 01–09 do Marco 01 (já entregues em 27/06/2026) para facilitar a análise pelo professor. Artefato completo: [`projeto/atas-reuniao.md`](projeto/atas-reuniao) (wiki) e `ES_ER_IHC_TrabalhoPratico1_Equipe11_Atas_Marco02.pdf`/`.docx` (entregável). Na consolidação, o nome de um integrante ("Vinicius Silva") foi corrigido para "Vinicius Ramon" e um ponto da divisão de responsabilidades da Reunião 11 foi ajustado para refletir o registro efetivo dos artefatos na wiki — ambos sinalizados como notas de conciliação no próprio documento de atas.
