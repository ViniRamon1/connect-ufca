---
title: Arquitetura
---
# Arquitetura dos Módulos

## Visão Geral

```mermaid
flowchart TB
  subgraph UFCA["UFCA Connect"]
    direction TB
    Assistente["Assistente com IA\n(FAQ + Ações)"]
    Vinculos["Gestão de Vínculos\n(Kanban + Relatórios)"]
    Eventos["Gestão de Eventos\n(QR Code + Cert. auto)"]
    Noticiario["Camada compartilhada\nNoticiário · Oportunidades · Notificações por e-mail"]
    Assistente --> Noticiario
    Vinculos --> Noticiario
    Eventos --> Noticiario
  end
```

---

## Módulo 1 — Assistente Conversacional com IA

**Responsabilidade:** ponto de entrada único para dúvidas e ações dentro da plataforma.

**Três funções distintas:**

```mermaid
flowchart TB
  subgraph A["Assistente com IA"]
    FAQ["1. FAQ Institucional\nPRAE · PRPI · PROEX · PROCULT · PROGRAD\nEditais · Prazos · Regulamentos · Eventos"]
    Copiloto["2. Copiloto do Sistema\nCria tasks · Move cards · Gera relatórios\nRegistra horas · Abre formulários"]
    Analytics["3. Analytics para Setores\nDúvidas mais frequentes · Picos de demanda · Padrões de uso"]
  end
  FAQ -.-> Copiloto -.-> Analytics
```

**Base de conhecimento:** alimentada pelos secretários de cada setor. O assistente consulta dados em tempo real — nunca responde com informação desatualizada.

**Escalamento humano:** quando não resolve, encaminha para o setor correto com resumo automático do atendimento já preenchido.

---

## Módulo 2 — Gestão de Projetos e Vínculos

**Responsabilidade:** ciclo de vida completo de bolsas, estágios e extensão.

```mermaid
flowchart LR
  V["Vínculo criado"] --> K["Kanban\nde tarefas"] --> R["Relatório de atividades\n(retroativo)"] --> AP["Aprovação\norientador"] --> PDF["PDF automático\npara entrega institucional"]
```

**Perfis cobertos:** PIBIC · PIBITI · PIBIC-AF · PIVIC · PIBEX · Estagiário

**Envio retroativo:** o bolsista pode registrar atividades de dias anteriores dentro do período de vigência do vínculo — diferente de timesheet de ponto.

---

## Módulo 3 — Gestão de Eventos

**Responsabilidade:** ciclo completo de eventos sem ferramentas externas.

```mermaid
flowchart LR
  Cr["Criação"] --> In["Inscrições"] --> CK["Check-in QR"] --> Cert["Certificado\nautomático"]
  In --> CV["Controle de vagas\n+ lista de espera"]
  CK --> LP["Lista de presença\nem tempo real"]
```

**Tipos de evento:** Semana de Computação · Semana de Engenharia · Hackathons · Colóquios de pós-graduação · Palestras · Workshops

---

## Camada Compartilhada — Noticiário

**Responsabilidade:** manter toda a comunidade acadêmica informada.

| Componente | Descrição |
|---|---|
| Feed de notícias | Publicações dos setores filtráveis por curso e categoria |
| Agenda de eventos | Calendário com inscrição direta e lembrete automático |
| Central de oportunidades | IC · Monitoria · Estágio · Extensão · Bolsas culturais |
| Notificações por e-mail | Alertas automáticos por vínculo ativo e prazo |

---

## Canal de Notificações

> O assistente **não notifica**. Notificações são responsabilidade do sistema de e-mail.

| Evento | Canal | Quem recebe |
|---|---|---|
| Relatório vencendo em 3 dias | E-mail | Bolsista |
| Orientador devolveu relatório | E-mail + alerta no painel | Bolsista |
| Edital abrindo amanhã | E-mail | Estudantes elegíveis |
| Bolsista sem atividade há 2 semanas | E-mail | Orientador |
| Certificado disponível | E-mail | Participante do evento |
