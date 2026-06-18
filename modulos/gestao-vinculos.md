---
title: Modulo-Gestao-Vinculos
---
# Módulo — Gestão de Projetos e Vínculos

## O que é

Gerencia o ciclo completo de bolsas, estágios e projetos de extensão. Substitui planilhas Excel, e-mails e aplicativos genéricos por um ambiente com contexto acadêmico nativo.

---

## Vínculo Acadêmico

Ao ser aceito em um programa, o estudante recebe um **vínculo** na plataforma:

```yaml
vínculo:
  tipo: PIBIC | PIBITI | PIBIC-AF | PIVIC | PIBEX | Estágio | Extensão
  estudante: nome + matrícula
  orientador: nome + e-mail
  período: data_início → data_fim
  carga_horária: horas/semana
  valor_bolsa: R$ (se aplicável)
  status: ativo | suspenso | encerrado
  documentos:
    - termo_de_compromisso.pdf
    - plano_de_trabalho.pdf
```

---

## Kanban de Projetos

Cada projeto tem um board Kanban próprio.

**Colunas padrão:**
```
[ A fazer ] → [ Em andamento ] → [ Em revisão ] → [ Concluído ]
```

**Criação de tarefas:**
- Pelo orientador: interface gráfica ou comando ao assistente
- Pelo assistente: "Cria uma tarefa de revisão bibliográfica para a Sakura com prazo sexta"

**Campos de uma tarefa:**
| Campo | Descrição |
|---|---|
| Título | Nome da atividade |
| Descrição | Detalhamento do que precisa ser feito |
| Responsável | Bolsista atribuído |
| Prazo | Data limite |
| Categoria | Pesquisa · Escrita · Reunião · Campo · Laboratório · Desenvolvimento |
| Status | A fazer / Em andamento / Em revisão / Concluído |
| Histórico | Log de todas as alterações com data e responsável |

---

## Relatório de Atividades

> **Importante:** não é timesheet de ponto. É um relatório descritivo de atividades acadêmicas.

### Por que retroativo?

A pesquisa acadêmica não tem horário fixo. Um bolsista que passou 4 horas lendo artigos no fim de semana precisa conseguir registrar isso na segunda-feira. O envio retroativo é permitido dentro do período de vigência do vínculo.

### Estrutura de um lançamento

```yaml
lançamento:
  data: 2026-06-10
  horas: 3.5
  categoria: Pesquisa bibliográfica
  descrição: "Leitura e fichamento dos artigos sobre NLP para a seção 2 do relatório parcial"
  projeto: PIBIC 2026 — Sistemas de IA para contexto acadêmico
```

### Fluxo de aprovação

```
Bolsista registra atividades
         │
         ▼
Relatório disponível para o orientador
         │
    ┌────┴─────┐
    ▼           ▼
Aprovado    Devolvido com observação
    │               │
    ▼               ▼
Computado    Bolsista corrige e resubmete
no total
    │
    ▼
PDF gerado automaticamente ao final do mês
```

### Geração automática de PDF

Ao final do mês, o sistema gera um PDF com:
- Cabeçalho com dados do vínculo (estudante, orientador, período, programa)
- Tabela com todos os lançamentos aprovados
- Total de horas do mês vs. carga horária contratual
- Assinatura do orientador (digital, registro da aprovação)

Pronto para submissão institucional, sem nenhuma ação manual.

---

## Dashboards

### Dashboard do Estudante / Bolsista
- Vínculos ativos e seus status
- Horas registradas no mês vs. meta mensal
- Tarefas pendentes no Kanban
- Próximos prazos (relatório, reunião, renovação)
- Notificações recentes

### Dashboard do Orientador
- Lista de todos os orientandos com status do vínculo
- Progresso do Kanban por projeto
- Horas a aprovar (pendentes de validação)
- Alertas: bolsistas sem atividade há mais de X dias
- Histórico de atividades por orientando

### Dashboard do Coordenador / Secretário
- Visão agregada do setor: bolsas ativas por curso
- Taxa de conclusão de relatórios mensais
- Alertas de irregularidades (horas não registradas, documentos pendentes)
- Exportação de dados para prestação de contas institucional

---

## Alertas Automáticos por E-mail

| Gatilho | Destinatário | Frequência |
|---|---|---|
| Relatório vencendo em 3 dias | Bolsista | Uma vez |
| Relatório devolvido pelo orientador | Bolsista | Imediato |
| Bolsista sem lançamento há 14 dias | Orientador | Semanal |
| Renovação de vínculo próxima (30 dias) | Bolsista + orientador | Uma vez |
| Relatório aprovado | Bolsista | Imediato |
