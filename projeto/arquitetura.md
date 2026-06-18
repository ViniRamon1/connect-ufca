---
title: Arquitetura
---
# Arquitetura dos Módulos

## Visão Geral

```
┌─────────────────────────────────────────────────────────────┐
│                      UFCA Connect                           │
│                                                             │
│  ┌───────────────┐  ┌─────────────────┐  ┌──────────────┐  │
│  │  Assistente   │  │ Gestão de       │  │  Gestão de   │  │
│  │  com IA       │  │ Vínculos        │  │  Eventos     │  │
│  │               │  │ (Kanban +       │  │  (QR Code +  │  │
│  │  FAQ + Ações  │  │  Relatórios)    │  │  Cert. auto) │  │
│  └───────┬───────┘  └────────┬────────┘  └──────┬───────┘  │
│          │                   │                  │           │
│  ┌───────▼───────────────────▼──────────────────▼───────┐   │
│  │           Camada compartilhada                        │   │
│  │   Noticiário · Oportunidades · Notificações por e-mail│   │
│  └───────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Hub de Inovação                          │   │
│  │   Startups · Incubação · Editais · Mentores           │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## Módulo 1 — Assistente Conversacional com IA

**Responsabilidade:** ponto de entrada único para dúvidas e ações dentro da plataforma.

**Três funções distintas:**

```
┌─────────────────────────────────────────────────────────┐
│                   Assistente com IA                      │
│                                                          │
│  1. FAQ Institucional                                    │
│     └─ Responde em linguagem natural sobre:             │
│        PRAE · PRPI · PROEX · PROCULT · PROGRAD          │
│        Editais · Prazos · Regulamentos · Eventos        │
│                                                          │
│  2. Copiloto do Sistema                                  │
│     └─ Executa ações dentro da plataforma:              │
│        Cria tasks · Move cards · Gera relatórios        │
│        Registra horas · Abre formulários                │
│                                                          │
│  3. Analytics para Setores                               │
│     └─ Dúvidas mais frequentes por setor               │
│        Picos de demanda · Padrões de uso                │
└─────────────────────────────────────────────────────────┘
```

**Base de conhecimento:** alimentada pelos secretários de cada setor. O assistente consulta dados em tempo real — nunca responde com informação desatualizada.

**Escalamento humano:** quando não resolve, encaminha para o setor correto com resumo automático do atendimento já preenchido.

---

## Módulo 2 — Gestão de Projetos e Vínculos

**Responsabilidade:** ciclo de vida completo de bolsas, estágios e extensão.

```
Vínculo criado
      │
      ▼
┌─────────────┐     ┌──────────────┐     ┌───────────────┐
│  Kanban     │────▶│  Relatório   │────▶│  Aprovação    │
│  de tarefas │     │  de atividades│     │  orientador   │
│             │     │  (retroativo) │     │               │
└─────────────┘     └──────────────┘     └───────┬───────┘
                                                  │
                                                  ▼
                                         ┌────────────────┐
                                         │  PDF automático │
                                         │  para entrega  │
                                         │  institucional │
                                         └────────────────┘
```

**Perfis cobertos:** PIBIC · PIBITI · PIBIC-AF · PIVIC · PIBEX · Estagiário

**Envio retroativo:** o bolsista pode registrar atividades de dias anteriores dentro do período de vigência do vínculo — diferente de timesheet de ponto.

---

## Módulo 3 — Gestão de Eventos

**Responsabilidade:** ciclo completo de eventos sem ferramentas externas.

```
Criação ──▶ Inscrições ──▶ Check-in (QR) ──▶ Certificado automático
              │                  │
              ▼                  ▼
         Controle            Lista de
         de vagas            presença
         + espera            em tempo real
```

**Tipos de evento:** Semana de Computação · Semana de Engenharia · Hackathons · Colóquios de pós-graduação · Palestras · Workshops

---

## Módulo 4 — Hub de Inovação

**Responsabilidade:** ecossistema empreendedor da UFCA.

```
Ideia ──▶ Candidatura ──▶ Incubação ──▶ Startup ativa
              │               │
              ▼               ▼
         Canvas +         Kanban de
         Pitch            milestones
```

**Componentes:**
- Vitrine pública de startups e projetos
- Radar de editais (FINEP, SEBRAE, CNPq, FUNCAP)
- Rede de mentores com agendamento
- Registro de propriedade intelectual

---

## Camada Compartilhada — Noticiário

**Responsabilidade:** manter toda a comunidade acadêmica informada.

| Componente | Descrição |
|---|---|
| Feed de notícias | Publicações dos setores filtráveis por curso e categoria |
| Agenda de eventos | Calendário com inscrição direta e lembrete automático |
| Central de oportunidades | IC · Monitoria · Estágio · Extensão · Incubação |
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
