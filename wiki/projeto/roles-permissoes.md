---
title: Roles-e-Permissoes
---
# Roles e Permissões

## Princípio de Design

O UFCA Connect distribui responsabilidades por papel, evitando sobrecarga em um único administrador. Cada pró-reitoria tem um **secretário de setor** responsável pelo conteúdo e atendimentos do seu domínio.

---

## Hierarquia de Roles

```mermaid
graph TD
  Admin["Admin Geral"]
  Admin --> SecPRAE["Secretário PRAE"]
  Admin --> SecPRPI["Secretário PRPI"]
  Admin --> SecPROEX["Secretário PROEX"]
  Admin --> SecPROCULT["Secretário PROCULT"]
  Admin --> Orientador["Orientador / Supervisor"]
  Admin --> OrgEv["Organizador de Eventos"]
  Admin --> Estudante["Estudante"]
  Admin --> PosGrad["Estudante de Pós-Graduação"]
  Orientador --> Vinculo["(por vínculo)"]
  Estudante --> Bolsista["Bolsista"]
  Estudante --> Estagiario["Estagiário"]
  Estudante --> Extensionista["Extensionista"]
```

---

## Descrição dos Roles

### Admin Geral
**Responsabilidades:**
- Configuração global da plataforma
- Criação e gerenciamento de roles
- Integrações com sistemas externos
- Monitoramento técnico e de uso

**Acesso:** total a todos os módulos

---

### Secretário de Setor
Um por pró-reitoria: PRAE · PRPI · PROEX · PROCULT

**Responsabilidades:**
- Manter a base de conhecimento do assistente atualizada para o seu setor
- Gerenciar atendimentos escalados pelo assistente
- Publicar editais, notícias e oportunidades
- Validar vínculos e documentação de bolsistas do setor
- Gerar relatórios de atendimentos e demandas

**Acesso:**
- ✅ Base de conhecimento do seu setor
- ✅ Atendimentos escalados do seu setor
- ✅ Publicação de conteúdo institucional
- ✅ Dashboard do setor
- ❌ Dados de outros setores
- ❌ Configurações globais

---

### Orientador / Supervisor
Professor ou servidor que orienta bolsistas, estagiários ou extensionistas.

**Responsabilidades:**
- Aprovar ou solicitar correção de relatórios de atividades
- Criar e atribuir tarefas no Kanban do projeto
- Acompanhar progresso dos orientandos
- Receber alertas de inatividade ou atraso

**Acesso:**
- ✅ Kanban dos projetos que orienta
- ✅ Relatórios dos seus orientandos
- ✅ Dashboard de orientação
- ❌ Dados de outros orientadores
- ❌ Vínculos fora do seu escopo

---

### Organizador de Eventos
Servidor, professor ou estudante autorizado a criar eventos.

**Responsabilidades:**
- Criar e configurar eventos com programação e trilhas
- Gerenciar inscrições e controle de vagas
- Realizar check-in por QR Code
- Acompanhar emissão de certificados

**Acesso:**
- ✅ Módulo de gestão de eventos completo
- ✅ Lista de inscritos e presença
- ✅ Configuração de certificados
- ❌ Dados de vínculos ou projetos

---

### Estudante (geral)
Todo estudante matriculado na UFCA.

**Responsabilidades:**
- Usar o assistente para dúvidas acadêmicas
- Inscrever-se em eventos
- Acessar feed de notícias e oportunidades

**Acesso:**
- ✅ Assistente conversacional
- ✅ Feed de notícias
- ✅ Agenda de eventos
- ✅ Central de oportunidades
- ❌ Módulo de vínculos (sem vínculo ativo)

---

### Bolsista / Estagiário / Extensionista
Estudante com vínculo ativo em bolsa, estágio ou extensão.

**Responsabilidades:**
- Registrar atividades no relatório semanal/mensal
- Atualizar tarefas no Kanban do projeto
- Visualizar dashboard pessoal com pendências

**Acesso:**
- ✅ Kanban do seu projeto
- ✅ Relatório de atividades (com envio retroativo)
- ✅ Dashboard pessoal
- ❌ Dados de outros bolsistas
- ❌ Aprovação de relatórios

---

## Matriz de Permissões Resumida

| Funcionalidade | Admin | Secretário | Orientador | Organizador | Estudante | Bolsista |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Assistente (usar) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Base de conhecimento (editar) | ✅ | ✅* | ❌ | ❌ | ❌ | ❌ |
| Kanban (criar tarefas) | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| Kanban (atualizar status) | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ |
| Relatório (enviar) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Relatório (aprovar) | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| Evento (criar) | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |
| Evento (inscrever-se) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Publicar no feed | ✅ | ✅* | ❌ | ❌ | ❌ | ❌ |
| Dashboard agregado | ✅ | ✅* | ❌ | ❌ | ❌ | ❌ |

> `*` restrito ao escopo do próprio setor ou projeto
