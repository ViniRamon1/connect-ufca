# Relatório Técnico — UFCA Connect

> Trabalho Prático I — Marco 01 · Relatório Técnico Final (v2.0.0)  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos e IHC · UFCA · 2026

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

## 6. Mapa de Jornada

O mapa de jornada foi elaborado para a persona **Sakura Haruno** no cenário de entrega do relatório mensal de atividades — cenário eleito por representar o fluxo de maior frequência (mensal, obrigatório para manutenção da bolsa) e maior impacto emocional negativo documentado nas entrevistas.

A jornada mapeou 10 etapas com os seguintes atributos por etapa: ação do usuário, pensamento, emoção dominante, ponto de dor com referência à entrevista de origem, canal utilizado e oportunidade de melhoria com rastreabilidade à US.

**Momentos críticos de intervenção:**

| Etapa | Problema atual | Canal hoje | Solução proposta | US |
|---|---|---|---|---|
| Lembrança do prazo | Descoberta reativa via WhatsApp da orientadora | WhatsApp | Alerta automático 3 dias antes do prazo | US30 |
| Consulta do prazo | SIGAA sem prazo em destaque; busca manual | SIGAA | Badge no dashboard com dias restantes | US31 |
| Lançamento de horas | SIGAA bloqueia retroatividade; bloco de notas externo | SIGAA + bloco | Lançamento retroativo dentro do período do vínculo | US07 |
| Preenchimento do relatório | Campo de horas esquecido com frequência | SIGAA | Validação obrigatória antes do envio com mensagem descritiva | US39 |
| Aguarda aprovação do orientador | WhatsApp como canal de comunicação "oficial" | WhatsApp | Canal formal integrado com notificação por e-mail | US08, US38 |
| Confirmação de pagamento | Pendências invisíveis detectadas apenas no bloqueio | SIGAA (manual) | Status do vínculo em destaque no dashboard | US31 |

A curva emocional da jornada revela dois vales acentuados: nas etapas 1–2 (descoberta tardia do prazo, ansiedade alta) e nas etapas 6–7 (espera por resposta sem visibilidade de status, frustração máxima). Esses dois pontos concentraram as maiores oportunidades de intervenção e geraram as US30, US31 e US38 como Must Have.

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

### 8.4 Regras de Negócio — 21 Regras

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

### 8.6 Matriz de Rastreabilidade

A matriz relaciona as 40 User Stories com 9 fontes de evidência:

| Fonte | Descrição |
|---|---|
| E1–E4 | Evidências das quatro entrevistas qualitativas |
| SV | Análise de stakeholders (Onion Model) |
| BM | Benchmarking de sistemas de referência |
| HTA | Análise Hierárquica de Tarefas |
| SB | Storyboard (9 quadros) |
| BP | Processos BPMN (P1–P4) |

**Resultado:** 100% das 24 Must Have apresentam rastreabilidade a pelo menos 2 fontes independentes. Nenhum requisito Must Have existe sem evidência empírica de campo.

**Amostras de rastreabilidade:**

| US | Título | Fontes |
|---|---|---|
| US01 | Consulta institucional via assistente | E1 · E2 · E3 · E4 · HTA2A · BM |
| US10 | Alerta de inatividade de bolsista | E3 · E4 · BP-P1 · SB |
| US11 | Aprovação/devolução de relatório | E2 · E3 · BP-P1 · SB · HTA1A |
| US16 | Certificado automático pós-presença | E1 · BM · BP-P3 · SB |
| US21 | Notificação de edital compatível | E1 · E2 · E4 · SV · RNN02 |
| US39 | Validação de horas antes do envio | E4 · RNA03 · HTA1A · BP-P1 |

---

## 9. Protótipos de Baixa Fidelidade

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

Os protótipos foram produzidos com a ferramenta **draw.io** (diagrams.net), versão web, exportados em formato PNG para incorporação no relatório e mantidos em formato `.drawio` (XML mxGraph) no repositório da wiki para edição futura. A ferramenta foi escolhida por ser gratuita, acessível via navegador sem instalação e por suportar exportação em múltiplos formatos. O protótipo entregue é de **baixa fidelidade** — sem cores, fontes ou imagens reais — e não possui versão navegável interativa neste Marco 01. A versão navegável está prevista para a etapa de alta fidelidade no Figma (Seção 10.3).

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

---

## 10. Conclusão

### 10.1 Síntese dos Resultados

O trabalho demonstrou que os problemas de comunicação e rastreabilidade na UFCA não são falhas de comportamento dos usuários, mas consequências diretas de um ecossistema institucional não integrado. Os 4 perfis entrevistados desenvolveram as mesmas estratégias de adaptação — WhatsApp, planilhas, Trello — porque as ferramentas oficiais não entregam o que precisam: visibilidade de status, alertas automáticos e rastreabilidade das ações.

O UFCA Connect foi especificado para resolver esse problema de forma sistêmica, não como uma camada adicional de complexidade, mas como substituição dos workarounds informais por um único ponto de entrada institucional. A plataforma integra quatro módulos funcionais — Assistente com IA, Gestão de Vínculos, Gestão de Eventos e Noticiário — que juntos eliminam os padrões de fricção identificados em todos os quatro perfis.

Os artefatos produzidos neste Marco 01 constituem a base de especificação completa para a etapa de prototipagem de alta fidelidade:

- **40 User Stories** com critérios de aceitação Gherkin e priorização MoSCoW
- **21 regras de negócio** em 4 módulos com condição e consequência formalizadas
- **25 RNFs** em 6 categorias com critérios mensuráveis
- **4 BPMNs** com caminhos felizes e de exceção
- **Matriz de rastreabilidade 40×9** com 100% de cobertura das Must Have
- **6 personas** PATHY 4.1 + CHATY 2.0 com base em 4 entrevistas
- **7 wireframes** com wireflow orientado a elementos de interface

### 10.2 Contribuições Esperadas para os Usuários

| Perfil | Problema eliminado | Ganho concreto |
|---|---|---|
| Calouro | Prazo não comunicado e orientação parcial | Alertas automáticos antecipados + assistente com próximo passo sempre disponível |
| Bolsista | Bolsa bloqueada por pendência invisível | Status do vínculo em destaque + notificação antes do prazo |
| Gestor de bolsistas | Cobranças manuais semanais por WhatsApp | Dashboard único com alertas automáticos de inatividade |
| Orientador | 20+ orientandos sem visibilidade consolidada | Painel com badge de status por orientando + feed filtrado por área |
| Secretária | Perguntas repetitivas no balcão | Bot institucional com base de conhecimento atualizada centralmente |
| Organizador | Check-in manual e certificados em papel | QR Code + certificado automático pós-presença, sem custo adicional |

### 10.3 Limitações

- As entrevistas foram conduzidas com 4 participantes, limitando a generalização dos achados para outros cursos e campi da UFCA
- O protótipo de baixa fidelidade não foi submetido a teste de usabilidade com os participantes originais das entrevistas
- A integração técnica com o SIGAA não foi especificada em nível de API neste Marco
- A tela T5 (Dashboard do Orientador) foi marcada como condicional no wireflow — protótipo pendente de geração completa

### 10.4 Trabalhos Futuros

- Prototipagem de alta fidelidade no Figma com design system visual completo (cores, tipografia, ícones)
- Sessões de teste de usabilidade com E1–E4 sobre o protótipo interativo (avaliação da curva de aprendizado — RNF-USA-01)
- Especificação técnica da integração com o SIGAA (SSO institucional — RNF-SEG-01, perfil pré-preenchido — US27)
- Implementação do MVP: módulo Assistente com IA (US01–US06) + Gestão de Vínculo (US07–US15, US30–US32, US39)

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

---

## Apêndices

### Apêndice A — Artefatos Produzidos

| Artefato | Arquivo wiki | Promessa |
|---|---|---|
| Análise de entrevistas + benchmarking | `pesquisa/analise-entrevistas.md` | 01 |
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

### Apêndice B — Instrumentos de Pesquisa

Os instrumentos utilizados na investigação com usuários estão disponíveis integralmente na wiki do projeto:

| Instrumento | Localização | Descrição |
|---|---|---|
| Roteiros de entrevista (E1–E4) | `pesquisa/roteiros-entrevista.md` | Roteiros semiestruturados adaptados por perfil — 4 dimensões temáticas por entrevista |
| Survey quantitativo | Aplicado ao final de cada entrevista | 4 indicadores: dificuldade de localização (1–5) · ferramentas utilizadas · situações problemáticas · impacto percebido do assistente com IA |
| Análise temática | `pesquisa/analise-entrevistas.md` | Transcrição, padrões recorrentes e tabela de recorrência por entrevista |

### Apêndice C — Equipe e Divisão de Trabalho

| Integrante | Papel | Contribuições principais |
|---|---|---|
| Vinicius Ramon | Product Owner · Moderador | User Stories · BPMN · Rastreabilidade · Wireflow · Protótipos · Stakeholders · Perfis de usuário · Issue Boards · Gestão da Wiki · Relatório Técnico |
| Antônio Lô | Pesquisador | Benchmarking · HTA · Storyboard · Regras de negócio · RNF · Atas de Reunião · Slides |
| Ambos | — | Entrevistas E1–E4 · Roteiros de entrevista · Personas · Análise de entrevistas · Mapa de empatia · Mapa de jornada (contribuição conjunta) |
