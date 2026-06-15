# Especificação de Requisitos — User Stories

> Promessa 02 — Entregável 6  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026

---

## Módulo: Assistente Conversacional com IA

| ID | User Story | Prioridade |
|---|---|---|
| US01 | Como **estudante**, quero fazer perguntas ao assistente sobre processos da PRAE em linguagem natural, para não precisar ir presencialmente ao setor. | Must have |
| US02 | Como **bolsista**, quero que o assistente crie tarefas no meu kanban por comando de texto, para registrar atividades rapidamente sem abrir menus. | Must have |
| US03 | Como **orientador**, quero consultar o assistente sobre quais bolsistas não enviaram relatório este mês, para agir preventivamente sem cobrar individualmente. | Must have |
| US04 | Como **usuário**, quero que o assistente encaminhe minha dúvida ao setor responsável quando não conseguir responder, para não ficar sem resposta. | Should have |

---

## Módulo: Gestão de Projetos e Vínculos

| ID | User Story | Prioridade |
|---|---|---|
| US05 | Como **bolsista**, quero registrar atividades de dias anteriores, para lançar horas de forma retroativa sem perder o histórico. | Must have |
| US06 | Como **orientador**, quero receber alerta automático por e-mail quando um bolsista não registra atividade por 7 dias, para acompanhar sem cobrar manualmente. | Must have |
| US07 | Como **bolsista**, quero que o relatório final seja gerado automaticamente a partir dos relatórios semanais aprovados, para não ter retrabalho no encerramento da bolsa. | Must have |
| US08 | Como **servidor PROCULT**, quero um dashboard com status de todos os bolsistas que acompanho, para saber quem está em dia sem precisar checar individualmente. | Must have |
| US09 | Como **orientador**, quero criar tarefas no kanban do projeto com título, prazo e responsável, para organizar o trabalho dos orientandos. | Should have |

---

## Módulo: Gestão de Eventos

| ID | User Story | Prioridade |
|---|---|---|
| US10 | Como **participante de evento**, quero receber meu certificado automaticamente após ter presença confirmada, para não precisar solicitar individualmente. | Must have |
| US11 | Como **organizador**, quero controle automático de vagas e lista de espera, para não usar Google Forms. | Must have |
| US12 | Como **organizador**, quero realizar check-in por leitura de QR Code, para substituir o controle em papel ou planilha. | Must have |

---

## Módulo: Noticiário e Oportunidades

| ID | User Story | Prioridade |
|---|---|---|
| US13 | Como **estudante**, quero receber notificação por e-mail quando um edital compatível com meu perfil for publicado, para não perder prazos importantes. | Must have |
| US14 | Como **estudante calouro**, quero encontrar orientações passo a passo sobre processos acadêmicos, para não depender da coordenação para cada etapa. | Must have |
| US15 | Como **servidor**, quero publicar editais e notícias no feed do meu setor, para centralizar a comunicação com os estudantes. | Should have |

---

## Critérios de Aceitação (principais)

### US05 — Registro retroativo
```
DADO QUE o bolsista abre o formulário de nova atividade
QUANDO seleciona uma data anterior à data atual dentro do período do vínculo
ENTÃO o sistema aceita o lançamento e o inclui no relatório do período
```

### US06 — Alerta de inatividade
```
DADO QUE um bolsista não realiza nenhum lançamento por 7 dias consecutivos
QUANDO o sistema verifica os vínculos ativos diariamente
ENTÃO envia e-mail de alerta ao orientador com nome do bolsista e data do último registro
```

### US10 — Certificado automático
```
DADO QUE o participante teve presença confirmada por QR Code
QUANDO o organizador encerra o check-in do evento
ENTÃO o sistema gera certificado em PDF e o disponibiliza no painel do participante
```

### US13 — Notificação de edital
```
DADO QUE um secretário publica um novo edital de bolsa
QUANDO o sistema verifica os perfis cadastrados
ENTÃO notifica por e-mail os estudantes elegíveis com antecedência mínima de 7 dias do prazo
```
