# Modelagem do Processo (BPMN) e Rastreabilidade

> Promessa 02 — Entregáveis 5 e 7 (revisado v1.5.0)
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026

---

## Processos Modelados

### Processo 1: Registro e Aprovação de Relatório de Atividades

**Atores:** Bolsista · Sistema · Orientador

| Bolsista | Sistema | Orientador |
|---|---|---|
| Acessa módulo de relatório | — | — |
| Preenche lançamento (data, horas, categoria, descrição) | Valida campos e período do vínculo | — |
| **[Decisão]** Campos válidos e dentro do período? | — | — |
| Não: corrige erro específico exibido | — | — |
| Sim: salva rascunho automaticamente | Confirma salvamento | — |
| [Fim do período] Envia para aprovação | Verifica se há lançamentos | — |
| **[Decisão]** Relatório tem ao menos um lançamento? | — | — |
| Não: alerta "Relatório vazio — adicione ao menos um lançamento" | — | — |
| Sim: status → "Aguardando aprovação" | Notifica orientador por e-mail | — |
| — | — | Revisa relatório e lançamentos |
| — | — | **[Decisão]** Aprovar ou devolver? |
| — | — | Devolver: campo de observação obrigatório (mín. 20 caracteres) |
| — | Sistema notifica bolsista com texto da observação e link | — |
| Corrige e reenvia | — | — |
| — | — | Aprovar: confirma |
| — | Gera PDF em até 5 min; notifica bolsista por e-mail | — |
| Acessa PDF no painel | — | — |
| **[Fim]** Relatório aprovado e PDF disponível | — | — |

---

### Processo 2: Dúvida Institucional via Assistente com IA

**Atores:** Usuário · Assistente com IA · Secretário de Setor

| Usuário | Assistente com IA | Secretário |
|---|---|---|
| Digita dúvida em linguagem natural | — | — |
| — | Interpreta intenção e identifica domínio | — |
| — | **[Decisão]** Domínio identificado com confiança ≥ 80%? | — |
| — | Não: solicita esclarecimento ao usuário | — |
| Esclarece a dúvida | — | — |
| — | Consulta base de conhecimento do setor | — |
| — | **[Decisão]** Resposta encontrada e atualizada? | — |
| — | Sim: retorna resposta com fonte, prazo e data de atualização | — |
| **[Decisão]** Resposta resolveu o problema? | — | — |
| Sim: **[Fim]** atendimento encerrado | — | — |
| Não: solicita ação ao assistente | — | — |
| — | **[Decisão]** É ação executável pelo sistema? | — |
| — | Sim: executa via API (cria task, move card, registra horas); confirma ao usuário | — |
| — | **[Fim]** ação executada com sucesso | — |
| — | Não: encaminha ao setor com histórico e gera protocolo | — |
| — | — | Recebe e-mail com histórico e protocolo |
| Recebe número de protocolo; aguarda resposta | — | — |
| — | — | Responde ao usuário via painel ou e-mail |
| **[Fim]** dúvida respondida pelo secretário | — | — |

---

### Processo 3: Inscrição e Certificação em Evento

**Atores:** Participante · Sistema · Organizador

| Participante | Sistema | Organizador |
|---|---|---|
| Seleciona evento na agenda ou feed | — | — |
| **[Decisão]** Está logado? | — | — |
| Não: redireciona para login; retorna ao evento após autenticação | — | — |
| Seleciona tipo de participação (ouvinte / apresentador / voluntário) | — | — |
| **[Decisão]** Tipo = Apresentador? | — | — |
| Sim: preenche título da apresentação (obrigatório) | — | — |
| Clica em "Inscrever-se" | **[Decisão]** Há vagas na modalidade? | — |
| — | Não: exibe posição na lista de espera; pergunta se confirma | — |
| Confirma lista de espera | Adiciona à lista com data/hora; notifica quando vaga abrir | — |
| — | **[Fim parcial]** aguardando vaga | — |
| — | Sim: registra inscrição com tipo e gera QR Code individual | — |
| Recebe QR por e-mail e no painel | — | — |
| [Dia do evento] Apresenta QR na entrada | — | — |
| — | — | Lê QR pelo dispositivo de check-in |
| — | **[Decisão]** QR válido e inscrição ativa? | — |
| — | Não: alerta "QR inválido"; organizador decide permitir ou negar acesso | — |
| — | Sim: registra presença em tempo real no painel | — |
| — | [Ao encerrar check-in] Consolida presenças e gera certificados | — |
| Recebe e-mail com link para o certificado | — | — |
| Acessa e baixa certificado no painel | — | — |
| **[Fim]** certificado disponível com QR de validação | — | — |

---

### Processo 4: Criação e Publicação de Evento

**Atores:** Organizador · Sistema · Participante

| Organizador | Sistema | Participante |
|---|---|---|
| Acessa módulo de eventos e clica em "Novo evento" | — | — |
| Preenche: título, data, local, tipo, capacidade máxima | — | — |
| **[Decisão]** Evento tem múltiplas trilhas? | — | — |
| Sim: adiciona trilhas com nome, capacidade, horário e sala próprios | Sistema valida conflito de sala/horário | — |
| **[Decisão]** Há conflito de sala entre trilhas? | — | — |
| Sim: exibe "Conflito de sala — [sala] já reservada neste horário"; aguarda correção | — | — |
| Não: continua | — | — |
| Não (evento simples): continua sem trilhas | — | — |
| Clica em "Publicar" | Valida campos obrigatórios | — |
| **[Decisão]** Campos válidos? | — | — |
| Não: aponta campo inválido com mensagem específica | — | — |
| Sim: — | Publica evento na agenda institucional e no feed | — |
| — | — | Visualiza evento no feed/agenda |
| — | — | Seleciona tipo e clica em "Inscrever-se" |
| — | **[Decisão]** Há vagas na modalidade selecionada? | — |
| — | Não: adiciona na lista de espera; exibe posição na fila | — |
| — | Sim: confirma inscrição, gera QR Code e envia por e-mail | — |
| — | — | **[Fim]** Inscrição confirmada com QR Code |

---

### Processo 5: Candidatura à Incubação no Hub de Inovação

**Atores:** Empreendedor · Sistema · Secretário PRPI

| Empreendedor | Sistema | Secretário PRPI |
|---|---|---|
| Acessa Hub de Inovação e clica em "Candidatar-se à Incubação" | — | — |
| Preenche Etapa 1: descrição da ideia e equipe | Valida preenchimento mínimo | — |
| **[Decisão]** Deseja salvar rascunho? | — | — |
| Sim: rascunho salvo com data | Confirma salvamento | — |
| Retoma preenchimento depois | — | — |
| Preenche Etapa 2: Business Model Canvas (mín. 4 dos 9 campos) | — | — |
| **[Decisão]** Canvas com mín. 4 campos preenchidos? | — | — |
| Não: sistema destaca campos obrigatórios | — | — |
| Sim: continua | — | — |
| Preenche Etapa 3: declaração de autoria e vínculo UFCA | — | — |
| Clica em "Enviar candidatura" | Valida completude dos campos | — |
| **[Decisão]** Formulário completo? | — | — |
| Não: aponta seção incompleta e bloqueia envio | — | — |
| Sim: status → "Em análise" | Notifica secretário PRPI por e-mail com link para revisão | — |
| Acompanha status no painel | — | — |
| — | — | Revisa candidatura (até 30 dias) |
| — | — | **[Decisão]** Aprovar, solicitar ajuste ou rejeitar? |
| — | — | Solicitar ajuste: campo de observação obrigatório |
| — | Sistema notifica empreendedor com observação | — |
| Corrige e reenvia | — | — |
| — | — | Aprovar: avança para etapa de pitch |
| — | Sistema notifica empreendedor; agenda pitch | — |
| Aguarda e participa do pitch | — | — |
| — | — | Rejeitar: campo de justificativa obrigatório |
| — | Sistema notifica empreendedor com justificativa | — |
| **[Fim]** candidatura encerrada (aprovada ou rejeitada) | — | — |

---

### Processo 6: Agendamento de Mentoria

**Atores:** Empreendedor · Sistema · Mentor

| Empreendedor | Sistema | Mentor |
|---|---|---|
| Acessa rede de mentores no Hub | — | — |
| Filtra mentores por área de expertise | Sistema exibe mentores com disponibilidade | — |
| Seleciona mentor e clica em "Agendar sessão" | — | — |
| — | Exibe calendário com horários livres do mentor | — |
| Seleciona data e horário disponível | — | — |
| Descreve o tema da sessão (máx. 300 caracteres) | — | — |
| Confirma agendamento | **[Decisão]** Horário ainda disponível? | — |
| — | Não: exibe "Horário ocupado — escolha outro horário" | — |
| Seleciona novo horário | — | — |
| — | Sim: registra agendamento; bloqueia horário no calendário do mentor | — |
| — | Envia confirmação por e-mail ao empreendedor | — |
| — | — | Recebe notificação de nova sessão agendada |
| — | [24 horas antes] Envia lembrete a ambos por e-mail | — |
| Participa da sessão na data agendada | — | Participa da sessão |
| — | — | Acessa "Registrar ata" no painel após a sessão |
| — | — | Preenche e salva ata da mentoria |
| — | Sistema salva ata no histórico do projeto | — |
| Acessa ata no painel do projeto | — | — |
| **[Fim]** sessão registrada com ata | — | — |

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
