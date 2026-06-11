---
title: Visão Geral do Projeto
---
# Visão Geral do Projeto

## Problema

A vida acadêmica na UFCA é fragmentada. Cada pró-reitoria opera de forma independente, com seus próprios canais, formulários e processos. O resultado prático:

- Estudantes não sabem qual setor procurar para dúvidas básicas
- Bolsistas gerenciam horas e tarefas em planilhas enviadas por e-mail
- Certificados de eventos chegam dias depois, por solicitação individual
- Startups e projetos de inovação nascidos na universidade não têm visibilidade
- Cada edital abre em um site diferente, sem notificação centralizada

> **"A informação existe. O problema é que ninguém sabe onde ela está."**

---

## Proposta

O UFCA Connect é uma plataforma digital integrada composta por quatro módulos principais:

| Módulo | Função |
|---|---|
| **Assistente com IA** | Responde dúvidas em linguagem natural e executa ações dentro do sistema |
| **Gestão de Vínculos** | Kanban + relatório de atividades para bolsistas, estagiários e extensionistas |
| **Gestão de Eventos** | Inscrição, check-in por QR Code e certificados automáticos |
| **Hub de Inovação** | Vitrine de startups, incubação, radar de editais e rede de mentores |

Todos os módulos compartilham uma camada de **noticiário e oportunidades** com feed personalizado por perfil.

---

## Questão de Pesquisa

> Como uma solução interativa centrada no usuário e apoiada por um agente conversacional baseado em texto pode ajudar estudantes, professores e servidores da UFCA a navegar pela vida acadêmica, gerenciar vínculos institucionais e desenvolver projetos de inovação?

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
| Assistente Conversacional | ✅ Escopo do TPI — pesquisa, requisitos e protótipo |
| Noticiário e Oportunidades | ✅ Escopo do TPI |
| Gestão de Projetos e Vínculos | 🔵 Visão de produto — documentado, fora do protótipo |
| Gestão de Eventos | 🔵 Visão de produto — documentado, fora do protótipo |
| Hub de Inovação | 🔵 Visão de produto — documentado, fora do protótipo |

---

## Stack tecnológica sugerida (visão de produto)

> Ainda não definida formalmente. Referência para discussão futura.

- **Frontend:** React + TypeScript (web) / PWA (mobile)
- **Backend:** Java Spring Boot ou Node.js
- **IA:** integração via API (OpenAI, Anthropic ou similar)
- **Banco de dados:** PostgreSQL
- **Infra:** AWS (S3, EC2, Cognito) ou equivalente
- **Autenticação:** e-mail institucional @ufca.edu.br
