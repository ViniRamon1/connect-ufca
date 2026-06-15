# Modelagem do Processo (BPMN) e Rastreabilidade

> Promessa 02 — Entregáveis 5 e 7  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026

---

## Modelagem do Processo — BPMN

### Processo 1: Registro e Aprovação de Relatório de Atividades

**Atores:** Bolsista · Sistema UFCA Connect · Orientador

| Bolsista | Sistema | Orientador |
|---|---|---|
| Acessa módulo de relatório | — | — |
| Preenche lançamento: data (retroativa), horas, categoria, descrição | Valida campos obrigatórios | — |
| **[Decisão]** Campos válidos? | — | — |
| Sim: confirma envio | Registra atividade; atualiza dashboard do orientador | — |
| Não: corrige campos | — | — |
| [Fim do mês] Envia para aprovação | Notifica orientador por e-mail | — |
| — | — | Recebe notificação e acessa relatório |
| — | — | **[Decisão]** Aprovar ou devolver? |
| — | — | Devolver: registra observação; sistema notifica bolsista |
| Corrige e reenvia | — | — |
| — | — | Aprovar: confirma aprovação |
| — | Gera PDF do relatório automaticamente | — |
| Acessa e baixa o PDF | — | — |

---

### Processo 2: Dúvida Institucional via Assistente com IA

**Atores:** Usuário · Assistente com IA · Secretário de Setor

| Usuário | Assistente com IA | Secretário de Setor |
|---|---|---|
| Digita dúvida em linguagem natural | — | — |
| — | Identifica domínio e consulta base institucional | — |
| — | **[Decisão]** Resposta encontrada? | — |
| — | Sim: apresenta resposta com fonte | — |
| Lê a resposta / Fim do atendimento | — | — |
| — | Não: encaminha ao setor com resumo automático | — |
| — | — | Recebe chamado e responde ao usuário |

---

### Processo 3: Inscrição e Certificação em Evento

**Atores:** Participante · Sistema · Organizador

| Participante | Sistema | Organizador |
|---|---|---|
| Acessa agenda e escolhe evento | — | — |
| Clica em "Inscrever-se" | **[Decisão]** Há vagas? | — |
| — | Não: adiciona à lista de espera | — |
| — | Sim: confirma inscrição e gera QR Code individual | — |
| Apresenta QR Code na entrada | — | — |
| — | — | Lê QR Code do participante |
| — | Registra presença em tempo real | — |
| — | Gera certificados PDF para todos os presentes | — |
| Acessa certificado no painel | — | — |

---

## Matriz de Rastreabilidade — Requisitos × Técnicas

> Legenda: E1 = Entrevista 1 (Estudante) · E2 = Entrevista 2 (Bolsista) · E3 = Entrevista 3 (Servidor PROCULT) · BM = Benchmarking · HTA = Modelo Hierárquico de Tarefas · SB = Storyboard · BP = BPMN

| ID | Descrição resumida | E1 | E2 | E3 | BM | HTA | SB | BP |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| US01 | Assistente responde dúvidas institucionais | ✓ | | ✓ | ✓ | ✓ | | ✓ |
| US02 | Assistente cria tasks por comando | | ✓ | | ✓ | ✓ | ✓ | |
| US03 | Assistente lista pendências de bolsistas | | | ✓ | | ✓ | ✓ | |
| US04 | Escalonamento para secretário de setor | ✓ | ✓ | ✓ | | ✓ | | ✓ |
| US05 | Registro retroativo de atividades | | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| US06 | Alerta automático de inatividade | | ✓ | ✓ | | ✓ | ✓ | ✓ |
| US07 | Relatório final automático dos semanais | | ✓ | ✓ | | ✓ | | ✓ |
| US08 | Dashboard de bolsistas por servidor | | | ✓ | ✓ | ✓ | ✓ | ✓ |
| US09 | Criar tarefas no kanban | | ✓ | ✓ | ✓ | ✓ | ✓ | |
| US10 | Certificado automático pós-check-in | ✓ | | | ✓ | ✓ | ✓ | ✓ |
| US11 | Controle automático de vagas | ✓ | | | ✓ | ✓ | | ✓ |
| US12 | Check-in por QR Code | ✓ | | | ✓ | ✓ | | ✓ |
| US13 | Notificação de edital compatível | ✓ | ✓ | | ✓ | | ✓ | |
| US14 | Orientação passo a passo para calouro | ✓ | | | | ✓ | ✓ | |
| US15 | Publicação de editais no feed | ✓ | ✓ | ✓ | ✓ | | | ✓ |
