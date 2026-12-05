---
title: Visao-Geral
---
# Visão Geral do Projeto

## Problema

A vida acadêmica na UFCA é fragmentada. Cada pró-reitoria opera de forma independente, com seus próprios canais, formulários e processos. O resultado prático:

- Estudantes não sabem qual setor procurar para dúvidas básicas
- Bolsistas gerenciam horas e tarefas em planilhas enviadas por e-mail
- Certificados de eventos chegam dias depois, por solicitação individual
- Editais abrem em sites dispersos sem notificação centralizada ou personalizada
- Orientadores rastreiam orientandos via WhatsApp, sem visibilidade consolidada

> **"A informação existe. O problema é que ninguém sabe onde ela está."**

---

## Proposta

O UFCA Connect é uma plataforma digital integrada composta por quatro módulos principais:

| Módulo | Função |
|---|---|
| **Assistente com IA** | Responde dúvidas em linguagem natural e executa ações dentro do sistema |
| **Gestão de Vínculos** | Kanban + relatório de atividades para bolsistas, estagiários e extensionistas |
| **Gestão de Eventos** | Inscrição, check-in por QR Code e certificados automáticos |
| **Noticiário e Oportunidades** | Feed personalizado de editais, eventos e oportunidades por perfil e vínculo |

---

## Questão de Pesquisa

> Como uma solução interativa centrada no usuário e apoiada por um agente conversacional baseado em texto pode ajudar estudantes, professores e servidores da UFCA a navegar pela vida acadêmica, gerenciar vínculos institucionais e descobrir oportunidades acadêmicas de forma centralizada?

---

## Princípios do Produto

### 1. Substituição, não acúmulo
O sistema não é adicionado ao ecossistema existente — ele substitui ferramentas de terceiros que hoje fragmentam a experiência.

### 2. Contexto acadêmico nativo
Diferente de ferramentas genéricas (Trello, Notion, Google Forms), o UFCA Connect entende bolsas, defesas, relatórios mensais, orientadores e editais institucionais.

### 3. Responsabilidade distribuída
Cada pró-reitoria tem um **secretário de setor** responsável pelo conteúdo e atendimentos do seu domínio. Nenhum administrador único sobrecarregado.

### 4. Notificações separadas do assistente
O assistente atua dentro da plataforma quando o usuário está logado. Prazos e alertas críticos são comunicados por **e-mail automático**, independentemente.

### 5. IA com contexto real
O assistente não é um FAQ. Ele conhece o perfil do usuário logado, seus vínculos ativos e seus prazos — e age dentro do sistema por comandos em linguagem natural.

---

## Escopo do TPI

| Módulo | Escopo no TPI |
|---|---|
| Assistente Conversacional | ✅ Escopo do TPI — pesquisa, requisitos e protótipo hi-fi (T1–T3b) |
| Noticiário e Oportunidades | ✅ Escopo do TPI — protótipo hi-fi (T7, T14, T15) |
| Gestão de Projetos e Vínculos | ✅ Escopo do TPI — protótipo hi-fi (T4, T4b, T5, T8, T9, T9b, T10) |
| Gestão de Eventos | ✅ Escopo do TPI — protótipo hi-fi (T6, T11, T12, T13, T16) |

> **Nota (atualizado em v2.0.0 — Promessa 04):** todos os 4 módulos foram prototipados no hi-fi (SPA HTML+JS, 21 telas, publicado em [`https://viniramon1.github.io/ufca-connect/prototipo/`](https://viniramon1.github.io/ufca-connect/prototipo/)). O protótipo v1.2 incorpora 4 correções Sev. 3 da inspeção de usabilidade (Promessa 05) — ver [`ufca-connect-prototipo-v1.2.html`](https://viniramon1.github.io/ufca-connect/uploads/ufca-connect-prototipo-v1.2.html).

---

## Stack tecnológica sugerida (visão de produto)

- **Frontend:** React + TypeScript (web) / PWA (mobile)
- **Backend:** Java Spring Boot ou Node.js
- **IA:** integração via API (OpenAI, Anthropic ou similar)
- **Banco de dados:** PostgreSQL
- **Infra:** AWS (S3, EC2, Cognito) ou equivalente
- **Autenticação:** e-mail institucional @ufca.edu.br
