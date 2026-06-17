# Modelagem do Processo (BPMN) e Rastreabilidade

> Promessa 02 — Entregáveis 5 e 7 (revisado v1.5.0)
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026

---

## Notação BPMN Utilizada

| Elemento BPMN | Representação no diagrama | Descrição |
|---|---|---|
| Evento de início | Nó oval `([Início])` | Ponto de entrada do processo |
| Evento de fim | Nó oval `([Fim — ...])` | Término do processo; pode haver múltiplos |
| Atividade / Tarefa | Nó retangular `[texto]` | Ação executada por um ator |
| Gateway exclusivo (XOR) | Losango `{condição?}` | Desvio de fluxo — apenas um caminho é seguido |
| Fluxo de sequência | Seta `-->` com rótulo | Ordem de execução entre elementos |

**Convenção de cores por ator:**

| Cor | Significado |
|---|---|
| Azul | Ator primário — bolsista, participante, empreendedor, usuário |
| Amarelo | Sistema — processamento automatizado |
| Verde | Ator de aprovação — orientador, secretário, mentor, organizador |

---

## Processos Modelados

### Processo 1: Registro e Aprovação de Relatório de Atividades

**Atores:** Bolsista · Sistema · Orientador

```mermaid
flowchart TD
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef s fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef o fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef ev fill:#f8fafc,stroke:#475569,color:#0f172a
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12

    I1([Início]):::ev --> B1[Acessa módulo de relatório]:::b
    B1 --> B2[Preenche lançamento\ndata · horas · categoria · descrição]:::b
    B2 --> G1{Campos válidos e\ndentro do período?}:::gw
    G1 -- Não --> B3[Corrige campo inválido]:::b --> B2
    G1 -- Sim --> S1[Salva rascunho automaticamente]:::s
    S1 --> B4[Envia relatório para aprovação]:::b
    B4 --> G2{Tem ao menos\num lançamento?}:::gw
    G2 -- Não --> S2[Alerta: Relatório vazio]:::s --> F2([Fim — envio bloqueado]):::ev
    G2 -- Sim --> S3[Status: Aguardando aprovação\nNotifica orientador por e-mail]:::s
    S3 --> O1[Revisa relatório e lançamentos]:::o
    O1 --> G3{Aprovar ou devolver?}:::gw
    G3 -- Devolver --> O2[Devolve com observação\nmín. 20 caracteres]:::o
    O2 --> S4[Notifica bolsista\ncom texto da observação]:::s
    S4 --> B5[Corrige e reenvia]:::b --> O1
    G3 -- Aprovar --> O3[Confirma aprovação]:::o
    O3 --> S5[Gera PDF em até 5 min\nNotifica bolsista por e-mail]:::s
    S5 --> B6[Acessa PDF no painel]:::b --> F1([Fim — relatório aprovado]):::ev
```

**Referência textual (swimlane):**

| Bolsista | Sistema | Orientador |
|---|---|---|
| ○ Acessa módulo de relatório | — | — |
| Preenche lançamento (data, horas, categoria, descrição) | Valida campos e período do vínculo | — |
| ◇ Campos válidos e dentro do período? | — | — |
| Não → corrige campo inválido | — | — |
| Sim → — | Salva rascunho automaticamente | — |
| Envia para aprovação | Verifica se há lançamentos | — |
| — | ◇ Tem ao menos um lançamento? | — |
| — | Não → alerta "Relatório vazio" | — |
| — | Sim → status "Aguardando aprovação"; notifica orientador | — |
| — | — | Revisa relatório e lançamentos |
| — | — | ◇ Aprovar ou devolver? |
| — | — | Devolver → observação obrigatória (mín. 20 caracteres) |
| — | Notifica bolsista com texto da observação | — |
| Corrige e reenvia | — | — |
| — | — | Aprovar → confirma |
| — | Gera PDF; notifica bolsista por e-mail | — |
| Acessa PDF no painel | — | — |
| ● Fim — relatório aprovado | — | — |

---

### Processo 2: Dúvida Institucional via Assistente com IA

**Atores:** Usuário · Assistente com IA · Secretário de Setor

```mermaid
flowchart TD
    classDef u fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef a fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef sec fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef ev fill:#f8fafc,stroke:#475569,color:#0f172a
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12

    I1([Início]):::ev --> U1[Digita dúvida em linguagem natural]:::u
    U1 --> A1[Interpreta intenção e\nidentifica domínio]:::a
    A1 --> G1{Domínio identificado\ncom confiança ≥ 80%?}:::gw
    G1 -- Não --> A2[Solicita esclarecimento]:::a --> U2[Esclarece a dúvida]:::u --> A1
    G1 -- Sim --> A3[Consulta base de conhecimento\ndo setor identificado]:::a
    A3 --> G2{Resposta encontrada\ne atualizada?}:::gw
    G2 -- Sim --> A4[Retorna resposta\ncom fonte, prazo e data]:::a
    A4 --> G3{Resposta resolveu\no problema?}:::gw
    G3 -- Sim --> F1([Fim — atendimento encerrado]):::ev
    G3 -- Não --> U3[Solicita ação ao assistente]:::u
    U3 --> G4{É ação executável\npelo sistema?}:::gw
    G4 -- Sim --> A5[Executa via API\ncria task · move card · registra horas]:::a --> F2([Fim — ação executada]):::ev
    G4 -- Não --> A6
    G2 -- Não --> A6[Encaminha ao setor\ncom histórico e gera protocolo]:::a
    A6 --> S1[Recebe e-mail com\nhistórico e número do protocolo]:::sec
    S1 --> S2[Responde ao usuário]:::sec
    S2 --> F3([Fim — respondido pelo secretário]):::ev
```

**Referência textual (swimlane):**

| Usuário | Assistente com IA | Secretário |
|---|---|---|
| ○ Digita dúvida em linguagem natural | — | — |
| — | Interpreta intenção e identifica domínio | — |
| — | ◇ Domínio identificado com confiança ≥ 80%? | — |
| — | Não → solicita esclarecimento | — |
| Esclarece a dúvida | — | — |
| — | Consulta base de conhecimento do setor | — |
| — | ◇ Resposta encontrada e atualizada? | — |
| — | Sim → retorna resposta com fonte e data | — |
| ◇ Resposta resolveu o problema? | — | — |
| Sim → ● Fim do atendimento | — | — |
| Não → solicita ação | — | — |
| — | ◇ É ação executável pelo sistema? | — |
| — | Sim → executa via API; confirma ao usuário | — |
| — | ● Fim — ação executada | — |
| — | Não → encaminha ao setor com histórico e protocolo | — |
| — | — | Recebe e-mail com histórico e protocolo |
| Recebe número de protocolo | — | Responde ao usuário |
| ● Fim — respondido pelo secretário | — | — |

---

### Processo 3: Inscrição e Certificação em Evento

**Atores:** Participante · Sistema · Organizador

```mermaid
flowchart TD
    classDef p fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef s fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef o fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef ev fill:#f8fafc,stroke:#475569,color:#0f172a
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12

    I1([Início]):::ev --> P1[Seleciona evento\nna agenda ou feed]:::p
    P1 --> G1{Está logado?}:::gw
    G1 -- Não --> P2[Redireciona para login;\nretorna ao evento]:::p --> G1
    G1 -- Sim --> P3[Seleciona tipo de participação\nouvinte · apresentador · voluntário]:::p
    P3 --> G2{Tipo = Apresentador?}:::gw
    G2 -- Sim --> P4[Preenche título\nda apresentação obrigatório]:::p --> P5
    G2 -- Não --> P5[Clica em Inscrever-se]:::p
    P5 --> G3{Há vagas\nna modalidade?}:::gw
    G3 -- Não --> S1[Pergunta sobre\nlista de espera]:::s
    S1 --> P6[Confirma entrada\nna lista de espera]:::p
    P6 --> S2[Adiciona à lista; exibe posição\nNotifica quando vaga abrir]:::s --> F2([Fim — aguardando vaga]):::ev
    G3 -- Sim --> S3[Confirma inscrição com tipo\nGera QR Code individual]:::s
    S3 --> S4[Envia QR por e-mail\ne exibe no painel]:::s
    S4 --> P7[Apresenta QR na entrada\ndo evento]:::p
    P7 --> O1[Lê QR pelo dispositivo\nde check-in]:::o
    O1 --> G4{QR válido e\ninscrição ativa?}:::gw
    G4 -- Não --> O2[Alerta: QR inválido\nOrganizador decide]:::o
    G4 -- Sim --> S5[Registra presença\nem tempo real no painel]:::s
    S5 --> S6[Encerra check-in\nConsolida presenças\nGera certificados em até 2 min]:::s
    S6 --> P8[Acessa e baixa certificado\ncom QR de validação]:::p
    P8 --> F1([Fim — certificado disponível]):::ev
```

**Referência textual (swimlane):**

| Participante | Sistema | Organizador |
|---|---|---|
| ○ Seleciona evento na agenda ou feed | — | — |
| ◇ Está logado? | — | — |
| Não → redireciona para login; retorna | — | — |
| Seleciona tipo (ouvinte / apresentador / voluntário) | — | — |
| ◇ Tipo = Apresentador? | — | — |
| Sim → preenche título da apresentação | — | — |
| Clica em Inscrever-se | ◇ Há vagas na modalidade? | — |
| — | Não → pergunta sobre lista de espera | — |
| Confirma lista de espera | Adiciona; exibe posição; notifica quando abrir | — |
| — | ● Fim — aguardando vaga | — |
| — | Sim → confirma inscrição; gera QR Code | — |
| Recebe QR por e-mail e no painel | — | — |
| Apresenta QR na entrada | — | — |
| — | — | Lê QR pelo dispositivo |
| — | ◇ QR válido e inscrição ativa? | — |
| — | Não → alerta "QR inválido"; organizador decide | — |
| — | Sim → registra presença em tempo real | — |
| — | Consolida presenças; gera certificados em até 2 min | — |
| Acessa certificado com QR de validação | — | — |
| ● Fim — certificado disponível | — | — |

---

### Processo 4: Criação e Publicação de Evento

**Atores:** Organizador · Sistema · Participante

```mermaid
flowchart TD
    classDef org fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef s fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef p fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef ev fill:#f8fafc,stroke:#475569,color:#0f172a
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12

    I1([Início]):::ev --> O1[Preenche dados do evento\ntítulo · data · local · tipo · capacidade]:::org
    O1 --> G1{Evento tem\nmúltiplas trilhas?}:::gw
    G1 -- Sim --> O2[Adiciona trilhas\nnome · capacidade · horário · sala]:::org
    O2 --> G2{Conflito de sala\nentre trilhas?}:::gw
    G2 -- Sim --> O3[Corrige conflito\nde sala/horário]:::org --> O2
    G2 -- Não --> O4
    G1 -- Não --> O4[Clica em Publicar]:::org
    O4 --> G3{Campos\nobrigatórios válidos?}:::gw
    G3 -- Não --> O5[Corrige campo\ninválido apontado]:::org --> O4
    G3 -- Sim --> S1[Publica evento na agenda\ninstitucional e no feed]:::s
    S1 --> P1[Visualiza evento\nno feed ou agenda]:::p
    P1 --> P2[Seleciona tipo e\nclica em Inscrever-se]:::p
    P2 --> G4{Há vagas na\nmodalidade?}:::gw
    G4 -- Não --> S2[Adiciona à lista de espera\nexibe posição na fila]:::s --> F2([Fim — na lista de espera]):::ev
    G4 -- Sim --> S3[Confirma inscrição\nGera e envia QR Code]:::s --> F1([Fim — inscrito com QR Code]):::ev
```

**Referência textual (swimlane):**

| Organizador | Sistema | Participante |
|---|---|---|
| ○ Preenche dados (título, data, local, tipo, capacidade) | — | — |
| ◇ Evento tem múltiplas trilhas? | — | — |
| Sim → adiciona trilhas com nome, capacidade, horário e sala | Valida conflito de sala/horário | — |
| ◇ Há conflito de sala entre trilhas? | — | — |
| Sim → corrige conflito | — | — |
| Clica em Publicar | Valida campos obrigatórios | — |
| ◇ Campos válidos? | — | — |
| Não → corrige campo inválido | — | — |
| — | Sim → publica evento na agenda e no feed | — |
| — | — | ○ Visualiza evento no feed |
| — | — | Seleciona tipo e clica em Inscrever-se |
| — | ◇ Há vagas na modalidade? | — |
| — | Não → adiciona à lista de espera | — |
| — | ● Fim — lista de espera | — |
| — | Sim → confirma inscrição; gera e envia QR Code | — |
| — | ● Fim — inscrito com QR Code | — |

---

### Processo 5: Candidatura à Incubação no Hub de Inovação

**Atores:** Empreendedor · Sistema · Secretário PRPI

```mermaid
flowchart TD
    classDef e fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef s fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef sec fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef ev fill:#f8fafc,stroke:#475569,color:#0f172a
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12

    I1([Início]):::ev --> E1[Preenche Etapa 1\ndescrição da ideia e equipe]:::e
    E1 --> G0{Salvar rascunho?}:::gw
    G0 -- Sim --> S0[Rascunho salvo\ncom data]:::s --> E1
    G0 -- Não --> E2[Preenche Etapa 2\nBusiness Model Canvas]:::e
    E2 --> G1{Canvas com mín.\n4 dos 9 campos?}:::gw
    G1 -- Não --> E2a[Completa campos\nnecessários]:::e --> G1
    G1 -- Sim --> E3[Preenche Etapa 3\ndeclaração de autoria e vínculo UFCA]:::e
    E3 --> G2{Formulário\ncompleto?}:::gw
    G2 -- Não --> E4[Corrige seção\nincompleta indicada]:::e --> E3
    G2 -- Sim --> S1[Status: Em análise]:::s
    S1 --> Sec1[Recebe e-mail com\nlink para revisão]:::sec
    Sec1 --> G3{Aprovar, Solicitar\nAjuste ou Rejeitar?}:::gw
    G3 -- Solicitar Ajuste --> Sec2[Registra observação\nobrigatória]:::sec
    Sec2 --> S2[Notifica empreendedor\ncom observação]:::s
    S2 --> E5[Corrige e reenvia]:::e --> Sec1
    G3 -- Aprovar --> Sec3[Avança para\netapa de pitch]:::sec
    Sec3 --> S3[Notifica empreendedor]:::s --> F1([Fim — aprovado para pitch]):::ev
    G3 -- Rejeitar --> Sec4[Registra justificativa\nobrigatória]:::sec
    Sec4 --> S4[Notifica empreendedor\ncom justificativa]:::s --> F2([Fim — candidatura rejeitada]):::ev
```

**Referência textual (swimlane):**

| Empreendedor | Sistema | Secretário PRPI |
|---|---|---|
| ○ Preenche Etapa 1: descrição da ideia e equipe | Valida preenchimento mínimo | — |
| ◇ Deseja salvar rascunho? | — | — |
| Sim → rascunho salvo | Confirma salvamento com data | — |
| Preenche Etapa 2: Business Model Canvas | — | — |
| ◇ Canvas com mín. 4 dos 9 campos? | — | — |
| Não → completa campos necessários | — | — |
| Preenche Etapa 3: declaração de autoria e vínculo UFCA | — | — |
| ◇ Formulário completo? | — | — |
| Não → corrige seção indicada | — | — |
| Sim → status "Em análise" | Notifica secretário PRPI por e-mail | — |
| Acompanha status no painel | — | — |
| — | — | Revisa candidatura |
| — | — | ◇ Aprovar, Solicitar Ajuste ou Rejeitar? |
| — | — | Ajuste → observação obrigatória |
| — | Notifica empreendedor com observação | — |
| Corrige e reenvia | — | — |
| — | — | Aprovar → avança para pitch |
| — | Notifica empreendedor | — |
| ● Fim — aprovado para pitch | — | — |
| — | — | Rejeitar → justificativa obrigatória |
| — | Notifica empreendedor com justificativa | — |
| ● Fim — candidatura rejeitada | — | — |

---

### Processo 6: Agendamento de Mentoria

**Atores:** Empreendedor · Sistema · Mentor

```mermaid
flowchart TD
    classDef e fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef s fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef m fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef ev fill:#f8fafc,stroke:#475569,color:#0f172a
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12

    I1([Início]):::ev --> E1[Filtra mentores\npor área de expertise]:::e
    E1 --> S1[Exibe mentores\ncom disponibilidade]:::s
    S1 --> E2[Seleciona mentor\ne clica em Agendar sessão]:::e
    E2 --> S2[Exibe calendário com\nhorários livres do mentor]:::s
    S2 --> E3[Seleciona data e horário\nDescreve tema — máx. 300 caracteres]:::e
    E3 --> G1{Horário ainda\ndisponível?}:::gw
    G1 -- Não --> E4[Seleciona\nnovo horário]:::e --> G1
    G1 -- Sim --> S3[Registra agendamento\nBloqueia horário no calendário]:::s
    S3 --> S4[Envia confirmação por e-mail\na empreendedor e mentor]:::s
    S4 --> M1[Recebe notificação\nde nova sessão agendada]:::m
    S4 --> S5[Envia lembrete a ambos\n24 horas antes da sessão]:::s
    S5 --> E5[Participa da sessão\nna data agendada]:::e
    S5 --> M2[Participa da sessão]:::m
    M2 --> M3[Acessa Registrar Ata\nno painel após a sessão]:::m
    M3 --> M4[Preenche e salva\nata da mentoria]:::m
    M4 --> S6[Salva ata no histórico\ndo projeto]:::s
    S6 --> E6[Acessa ata\nno painel do projeto]:::e
    E6 --> F1([Fim — sessão registrada com ata]):::ev
```

**Referência textual (swimlane):**

| Empreendedor | Sistema | Mentor |
|---|---|---|
| ○ Filtra mentores por área de expertise | Exibe mentores com disponibilidade | — |
| Seleciona mentor e clica em "Agendar sessão" | — | — |
| — | Exibe calendário com horários livres | — |
| Seleciona data e horário; descreve tema | — | — |
| ◇ Horário ainda disponível? | — | — |
| Não → seleciona novo horário | — | — |
| — | Sim → registra agendamento; bloqueia horário | — |
| — | Envia confirmação por e-mail a ambos | — |
| — | — | Recebe notificação de nova sessão |
| — | [24 h antes] Envia lembrete a ambos | — |
| Participa da sessão | — | Participa da sessão |
| — | — | Preenche e salva ata da mentoria |
| — | Salva ata no histórico do projeto | — |
| Acessa ata no painel do projeto | — | — |
| ● Fim — sessão registrada com ata | — | — |

---

## Matriz de Rastreabilidade — Requisitos × Técnicas

> Legenda: E1/E2/E3 = Entrevistas · SV = Survey · BM = Benchmarking · HTA = Modelo de Tarefas · SB = Storyboard · BP = BPMN

| ID | Descrição | E1 | E2 | E3 | SV | BM | HTA | SB | BP |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| US01 | Assistente resp. dúvidas institucionais | ✓ | | ✓ | ✓ | ✓ | ✓ | | ✓ |
| US02 | Assistente cria tasks por comando | | ✓ | | ✓ | ✓ | ✓ | ✓ | |
| US03 | Assistente move cards por comando | | ✓ | | ✓ | ✓ | ✓ | ✓ | |
| US04 | Assistente lista pendências de bolsistas | | | ✓ | ✓ | | ✓ | ✓ | |
| US05 | Escalonamento ao secretário com protocolo | ✓ | ✓ | ✓ | | | ✓ | | ✓ |
| US06 | Analytics de dúvidas para servidor | | | ✓ | | ✓ | | | ✓ |
| US07 | Registro retroativo de atividade | | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| US08 | Notif. relatório devolvido | | ✓ | ✓ | ✓ | | ✓ | ✓ | ✓ |
| US09 | Notif. nova tarefa atribuída | | ✓ | ✓ | | | ✓ | ✓ | |
| US10 | Alerta de inatividade de bolsista | | ✓ | ✓ | ✓ | | ✓ | ✓ | ✓ |
| US11 | Aprovação/devolução de relatório | | ✓ | ✓ | | ✓ | ✓ | | ✓ |
| US12 | Criar tarefas no kanban | | ✓ | ✓ | | ✓ | ✓ | ✓ | |
| US13 | Relatório final automático | | ✓ | ✓ | ✓ | | ✓ | | ✓ |
| US14 | Dashboard do servidor de setor | | | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| US15 | Filtrar bolsistas por status | | | ✓ | | ✓ | ✓ | | ✓ |
| US16 | Certificado automático pós-check-in | ✓ | | | ✓ | ✓ | ✓ | ✓ | ✓ |
| US17 | Download certificado com QR validação | ✓ | | | ✓ | ✓ | | ✓ | ✓ |
| US18 | Controle de vagas + lista de espera | ✓ | | | ✓ | ✓ | ✓ | | ✓ |
| US19 | Check-in por QR Code (online e offline) | ✓ | | | ✓ | ✓ | ✓ | | ✓ |
| US20 | Check-in em tempo real por trilha | | | | | ✓ | ✓ | | ✓ |
| US21 | Notif. edital compatível | ✓ | ✓ | | ✓ | ✓ | | ✓ | ✓ |
| US22 | Filtrar feed por categoria | ✓ | | | ✓ | ✓ | | | |
| US23 | Orientação passo a passo para calouro | ✓ | | | ✓ | | ✓ | ✓ | |
| US24 | Publicação de editais no feed | ✓ | ✓ | ✓ | ✓ | ✓ | | | ✓ |
| US25 | Inscrição em evento pelo card do feed | | | | | ✓ | | | |
| US26 | Preferências de notificação | | | | ✓ | ✓ | | | |
| US27 | Perfil pré-preenchido via SIGAA | ✓ | | | | ✓ | | | |
| US28 | Tutorial contextual no assistente | ✓ | | | ✓ | ✓ | ✓ | | |
| US29 | Registrar horas via assistente | | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| US30 | Alerta de prazo de relatório (3 dias) | | ✓ | ✓ | ✓ | | ✓ | ✓ | ✓ |
| US31 | Dashboard do bolsista | | ✓ | | ✓ | ✓ | ✓ | ✓ | |
| US32 | Dashboard do orientador | | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | |
| US33 | Comentar em card do kanban | | ✓ | ✓ | | ✓ | ✓ | | |
| US34 | Criar evento com múltiplas trilhas | ✓ | | | ✓ | ✓ | ✓ | | ✓ |
| US35 | Inscrição por tipo de participante | ✓ | | | ✓ | ✓ | ✓ | | ✓ |
| US36 | Lista de espera + notificação de vaga | ✓ | | | ✓ | ✓ | | | ✓ |
| US37 | Painel organizador em tempo real | | | | | ✓ | ✓ | | ✓ |
| US38 | Cadastro de projeto na vitrine do Hub | | ✓ | | ✓ | ✓ | ✓ | | ✓ |
| US39 | Candidatura à incubação online | | ✓ | | ✓ | ✓ | ✓ | | ✓ |
| US40 | Notif. edital compatível (Hub) | | ✓ | | ✓ | ✓ | ✓ | ✓ | |
| US41 | Agendamento de mentoria | | ✓ | | ✓ | ✓ | ✓ | | ✓ |
| US42 | Registro de propriedade intelectual | | | | | ✓ | ✓ | | |
