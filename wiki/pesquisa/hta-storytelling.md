# HTA — Análise Hierárquica de Tarefas e Storytelling

> Promessa 02 — Entregável 2 (v1.9.0 · 4 entrevistas · 6 personas)  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026

| Personas com entrevista | Personas por papel no sistema |
|---|---|
| Naruto Uzumaki `E1` · Sakura Haruno `E2` · Iruka Umino `E3` · Kakashi Hatake `E4` | Shizune (Secretária de Atendimento) · Tenten (Organizadora de Eventos) |

---

## Storytelling e Storyboarding

### Narrativa

A história representa dois perfis centrais — **Sakura Haruno** (bolsista de pesquisa, `E2`) e **Kakashi Hatake** (professor orientador de extensão, `E4`) — ilustrando a jornada do estado atual de dificuldades até o estado futuro com o UFCA Connect.

Sakura está sobrecarregada com assinaturas, e-mails e prazos dispersos. Ao tentar resolver uma pendência com Kakashi nos corredores da UFCA, recebe a resposta padrão: *"Mande por e-mail"*. O professor, responsável por mais de 20 voluntários de extensão em 3 projetos simultâneos, não consegue rastrear quem enviou, qual tarefa está travada ou qual prazo está vencendo.

A comunicação informal via WhatsApp — mensagens sobre e-mail da PRPI mudado, anexos não visualizados e revisões sem resposta — reforça o caos identificado nas 4 entrevistas.

**A virada:** Sakura registra atividades pelo celular na biblioteca. Kakashi cria tarefas por comando ao assistente. O kanban é atualizado automaticamente. No final: zero pendências.

---

### Storyboard — 9 Quadros

> **Estado Atual** — O caos antes do UFCA Connect

| Quadro 1 | Quadro 2 | Quadro 3 | Quadro 4 |
|:---:|:---:|:---:|:---:|
| 📋 | 🚪 | 👨‍🏫 | 💬 |
| **O Labirinto Burocrático** | **A Busca pelo Professor** | **Kakashi e seus Orientandos** | **A Comunicação era um Caos** |
| Sakura rodeada de planilhas, assinaturas e prazos. Múltiplas ferramentas sem integração. | Sakura intercepta Kakashi no corredor para assinar o relatório PRPI. Resposta: *"Mande por e-mail."* | 20+ voluntários, 3 projetos simultâneos. Sem visibilidade: quem enviou? Qual prazo? Qual revisão está travada? | WhatsApp sem rastreamento: e-mail da PRPI mudou, anexo não visualizado, revisão sem resposta. |
| `E2 — múltiplas ferramentas` | `E2 + E4 — comunicação informal` | `E4 — sobrecarga de orientação` | `E1 · E2 · E3 · E4 — padrão recorrente` |

> **Ponto de Virada** — O UFCA Connect entra em cena

| Quadro 5 | Quadro 6 | Quadro 7 | Quadro 8 | Quadro 9 |
|:---:|:---:|:---:|:---:|:---:|
| ✨ | 🤖 | 📱 | ✅ | 🎯 |
| **O Futuro Chegou** | **Segunda-Feira Sem Estresse** | **Na Biblioteca UFCA** | **Kanban Atualizado** | **O Controle Absoluto** |
| Ponto de virada da narrativa: descoberta do UFCA Connect. | Kakashi: *"Cria tarefa Revisão Bibliográfica para a Sakura, prazo sexta."* Sistema executa via assistente. | Sakura registra atividades pelo celular diretamente no módulo de relatório, sem papel. | Card "Análise de Dados" move para Concluído. Sem Excel, sem e-mail. | Kakashi consulta pendências. Resposta: **0**. Sem estresse, sem papelada, sem e-mails perdidos. |
| — | `US01 · US04` | `US07 · US08` | `US09` | `US11 · US32` |

---

## HTA 1 — Rotina de Bolsas e Eventos Acadêmicos

> **Objetivo raiz:** Monitorar, executar e validar atividades diárias de projetos acadêmicos

```
0. Rotina completa de bolsas e eventos acadêmicos
    Plano 0: executar 1 (semanal) · 2 e 3 (diário) · 4 (mensal)
    │
    ├─[semanal]──  1. Visualizar pendências e prazos vigentes
    │              │   Plano: 1.1 / 1.2 / 1.3
    │              ├── 1.1  Dashboard do vínculo ativo no UFCA Connect
    │              ├── 1.2  Tarefas com prazo próximo no kanban
    │              └── 1.3  Status do relatório mensal (pendente / aprovado / devolvido)
    │
    ├─[diário]───  2. Atualizar progresso no dia a dia
    │              │   Plano: 2.1 > 2.2
    │              ├── 2.1  Mover card de tarefa → status atual (manual ou via assistente)
    │              └── 2.2  Adicionar observação na tarefa atualizada
    │
    ├─[diário]───  3. Registrar dedicação e reuniões
    │              │   Plano: 3.1 > 3.2
    │              ├── 3.1  Abrir formulário de nova atividade no módulo de relatório
    │              └── 3.2  Preencher: data (c/ suporte retroativo) · horas · categoria · descrição
    │
    └─[mensal]───  4. Validar entregas mensais
                   │   Plano: 4.1 / 4.2 / 4.3
                   ├── 4.1  Orientador acessa lista de relatórios pendentes de aprovação
                   ├── 4.2  Aprova ou devolve com observação escrita
                   └── 4.3  Sistema gera PDF automaticamente após aprovação
```

### Subtarefas — Gestão de Eventos

> **Objetivo raiz:** Promover, registrar frequência e certificar sem digitação manual

```
0. Ciclo completo de gestão de eventos institucionais
    Plano 0: 1 (antes) > 2 (divulgação) > 3 (no dia) > 4 (pós)
    │
    ├─[antes]────  1. Disponibilizar e divulgar o evento
    │              │   Plano: 1.1 > 1.2
    │              ├── 1.1  Organizador cria evento: nome · data · local · capacidade · trilhas
    │              └── 1.2  Sistema publica na agenda institucional e no feed de notícias
    │
    ├─[antes]────  2. Realizar inscrição e controle prévio
    │              │   Plano: 2.1 > 2.2
    │              ├── 2.1  Participante se inscreve → QR Code individual gerado automaticamente
    │              └── 2.2  Sistema controla vagas e ativa lista de espera ao atingir capacidade
    │
    ├─[no dia]───  3. Controlar frequência no local
    │              │   Plano: 3.1 > 3.2
    │              ├── 3.1  Voluntário lê QR Code do participante na entrada
    │              └── 3.2  Sistema registra presença em tempo real e atualiza painel do organizador
    │
    └─[pós]──────  4. Disponibilizar certificação
                   │   Plano: 4.1 > 4.2
                   ├── 4.1  Sistema gera certificado PDF automaticamente após confirmação de presença
                   └── 4.2  Participante acessa certificado no painel sem solicitação manual
```

---

## HTA 2 — Assistente com IA e Noticiário

### Assistente com IA

> **Objetivo raiz:** Responder dúvidas e executar ações via linguagem natural

```
0. Interação completa com o assistente institucional
    Plano 0: Capturar (1) > Processar (2) > Agir (3)
    │
    ├──  1. Capturar entrada
    │    │   Plano: 1.1 ou 1.2 (alternativa)
    │    ├── 1.1  Usuário digita dúvida ou comando em linguagem natural
    │    └── 1.2  [alternativa] Entrada por voz com transcrição automática
    │
    ├──  2. Processar intenção e responder
    │    │   Plano: 2.1 > 2.2
    │    ├── 2.1  Sistema identifica domínio da dúvida (PRAE · PRPI · evento · vínculo)
    │    └── 2.2  Consulta base de conhecimento institucional → resposta com fonte identificada
    │
    └──  3. Executar ação no sistema
         │   Plano: 3.1 / 3.2 (alternativa)
         ├── 3.1  Ação identificada → executa via API interna (criar tarefa · mover card · registrar horas)
         └── 3.2  [não resolvido] Escala para secretário do setor com resumo automático do atendimento
```

### Noticiário e Oportunidades

> **Objetivo raiz:** Descobrir editais e eventos institucionais relevantes sem busca manual

```
0. Ciclo de consumo do feed institucional
    Plano 0: Configurar (1) > Receber (2) > Agir (3)
    │
    ├──  1. Configurar preferências
    │    │   Plano: 1.1 > 1.2
    │    ├── 1.1  Selecionar categorias de interesse (pesquisa · extensão · eventos · bolsas)
    │    └── 1.2  Ativar alertas por e-mail para prazos críticos (< 7 dias)
    │
    ├──  2. Consumir o feed
    │    │   Plano: 2.1 / 2.2
    │    ├── 2.1  Acessar feed unificado filtrado por perfil e vínculo ativo
    │    └── 2.2  Aplicar filtros adicionais: categoria · pró-reitoria · intervalo de prazo
    │
    └──  3. Agir a partir do feed
         │   Plano: 3.1 / 3.2
         ├── 3.1  Inscrever-se em evento pelo card do feed sem sair da tela (US25)
         └── 3.2  Orientador recebe alerta segmentado — editais de pesquisa e extensão
                  separados do informe geral institucional (E4)
```

---

## Rastreabilidade HTA × Personas × Entrevistas

| HTA | Subtarefa | Persona principal | Evidência |
|---|---|---|---|
| HTA 1 — Rotina de Bolsas | Visualizar pendências (1.x) | Sakura Haruno | `E2` |
| HTA 1 — Rotina de Bolsas | Atualizar kanban (2.x) | Sakura Haruno | `E2` |
| HTA 1 — Rotina de Bolsas | Registrar atividade (3.x) | Sakura Haruno | `E2` |
| HTA 1 — Rotina de Bolsas | Validar relatório mensal (4.x) | Kakashi Hatake | `E4` |
| HTA 1 — Eventos | Criar e divulgar evento (1.x) | Tenten | Papel no sistema |
| HTA 1 — Eventos | Inscrição e lista de espera (2.x) | Naruto Uzumaki | `E1` |
| HTA 1 — Eventos | Check-in com QR Code (3.x) | Tenten | Papel no sistema |
| HTA 1 — Eventos | Certificado automático (4.x) | Naruto Uzumaki | `E1` |
| HTA 2 — Assistente | Capturar e processar entrada (1–2) | Sakura · Kakashi | `E2 · E4` |
| HTA 2 — Assistente | Executar ação / escalar (3.x) | Iruka Umino | `E3` |
| HTA 2 — Noticiário | Configurar preferências (1.x) | Naruto Uzumaki | `E1` |
| HTA 2 — Noticiário | Consumir feed (2.x) | Sakura · Naruto | `E1 · E2` |
| HTA 2 — Noticiário | Alertas segmentados (3.2) | Kakashi Hatake | `E4` |
