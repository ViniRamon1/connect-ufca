---
title: Módulo — Assistente
---
# Módulo — Assistente Conversacional com IA

## O que é

O assistente não é um FAQ com respostas pré-cadastradas. É um **agente ativo** que:

1. Conhece o perfil do usuário logado e seus vínculos ativos
2. Acessa dados reais da plataforma em tempo real
3. Executa ações dentro do sistema por comandos em linguagem natural
4. Escala para humanos quando necessário, com contexto preenchido

---

## Arquitetura em Camadas

```
┌─────────────────────────────────────────────────────────────┐
│                    Input do usuário                          │
│              (linguagem natural, qualquer perfil)            │
└─────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│              Camada de linguagem natural (IA)                │
│   Entende intenção mesmo com texto mal formulado             │
│   Mantém contexto da conversa (memória de sessão)            │
└─────────────────────────┬───────────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
┌─────────────────────┐   ┌────────────────────────────────┐
│  Camada de contexto │   │   Camada de conhecimento        │
│  - Perfil do usuário│   │   - Editais abertos             │
│  - Vínculos ativos  │   │   - Regulamentos UFCA           │
│  - Tarefas abertas  │   │   - Prazos institucionais       │
│  - Histórico        │   │   - FAQs por setor              │
└──────────┬──────────┘   └───────────────┬────────────────┘
           │                              │
           └──────────────┬───────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                  Camada de ação                              │
│   Criar task · Mover card · Gerar PDF · Registrar horas     │
│   Abrir formulário · Buscar edital · Listar pendências       │
└─────────────────────────┬───────────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
┌────────────────────┐     ┌───────────────────────────────┐
│  Resposta direta   │     │  Escalonamento humano          │
│  ao usuário        │     │  (com resumo automático        │
│                    │     │   já preenchido)               │
└────────────────────┘     └───────────────────────────────┘
```

---

## Domínios de Conhecimento

### PRAE — Assistência Estudantil
- Tipos de auxílio disponíveis e requisitos de elegibilidade
- Documentação exigida por tipo de auxílio
- Prazos do edital vigente
- Status de solicitação (via consulta ao sistema)
- Como recorrer de uma decisão
- Acúmulo de benefícios — limites por portaria

### PRPI — Bolsas e Pesquisa
- PIBIC, PIBITI, PIBIC-AF, PIVIC — diferenças, requisitos e como candidatar-se
- Obrigações do bolsista: carga horária, relatórios, prazo
- Como renovar ou encerrar uma bolsa
- Edital vigente com link e prazo

### PROGRAD — TCC e Estágio
- Fluxo completo de TCC: orientador → protocolo → defesa → repositório
- Diferença entre estágio obrigatório e não-obrigatório
- Documentação para convênio e TAE
- Prazos por semestre e por coordenação

### PROCULT — Cultura
- Programas culturais ativos
- Como candidatar-se a bolsas culturais
- Espaços disponíveis e como reservar

### PROEX — Extensão
- Programas de extensão ativos e como ingressar
- PIBEX: requisitos, carga horária e relatórios

### Pós-Graduação
- Programas de mestrado e doutorado disponíveis
- Calendário de seleção
- Bolsas CAPES e CNPq disponíveis
- Fluxo de qualificação e defesa

### Inovação e Empreendedorismo
- Como cadastrar um projeto no Hub de Inovação
- Processo de candidatura à incubação
- Editais de fomento abertos (FINEP, SEBRAE, CNPq)
- Como registrar propriedade intelectual na UFCA

---

## Ações que o Assistente Executa

### Para o professor / orientador

| Comando | Ação executada |
|---|---|
| "Cria uma tarefa de revisão para o João com prazo sexta" | Cria task no Kanban, atribui ao aluno, define prazo |
| "Quais bolsistas não enviaram relatório esse mês?" | Puxa relatório consolidado |
| "Resume as atividades do João nos últimos 30 dias" | Gera resumo dos relatórios aprovados |
| "Manda lembrete de entrega para meus orientandos" | Dispara e-mail para o grupo |

### Para o aluno / bolsista

| Comando | Ação executada |
|---|---|
| "Finalizei a análise de dados" | Move card para 'Concluído' no Kanban |
| "Registra 3h de reunião com orientador hoje" | Cria lançamento no relatório de atividades |
| "Quais tarefas tenho em aberto?" | Lista tasks pendentes do projeto |
| "Quando fecha o edital do PIBIC?" | Busca nos dados institucionais e responde |
| "Preciso do PDF do meu relatório de maio" | Gera e disponibiliza para download |

### Para o servidor / secretário

| Comando | Ação executada |
|---|---|
| "Quais foram as dúvidas mais frequentes sobre auxílio moradia?" | Relatório de atendimentos por categoria |
| "Quantos estudantes estão com relatório atrasado?" | Lista vínculos com pendências no setor |

---

## Base de Conhecimento

**Quem mantém:** secretário de cada setor

**O que inclui:**
- Editais vigentes com prazos e links
- Regulamentos e resoluções institucionais
- FAQs do setor (perguntas mais comuns)
- Fluxos passo a passo de cada processo
- Contatos e horários de atendimento presencial

**Atualização:** responsabilidade do secretário. O assistente consulta em tempo real — nunca responde com informação desatualizada.

---

## Comportamento com Incerteza

Quando o assistente não consegue responder com segurança:

1. Informa ao usuário que não tem a informação
2. Sugere o canal correto (setor responsável)
3. Registra a dúvida no painel do secretário com o contexto da conversa
4. O secretário recebe sem precisar pedir que o estudante explique tudo novamente

---

## O que o Assistente NÃO faz

- ❌ Não envia notificações proativas (responsabilidade do sistema de e-mail)
- ❌ Não toma decisões institucionais (aprovar bolsa, validar documento)
- ❌ Não acessa dados de outros usuários sem permissão
- ❌ Não responde perguntas fora do domínio acadêmico da UFCA
