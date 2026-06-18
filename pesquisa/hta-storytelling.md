# HTA — Modelo Hierárquico de Tarefas e Storytelling

> Promessa 02 — Entregável 2 (atualizado v1.8.0 — 4 entrevistas)  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026

> **Personas com base em entrevista:** Naruto Uzumaki (E1), Sakura Haruno (E2), Iruka Umino (E3), Kakashi Hatake (E4)  
> **Personas por papel no sistema (sem entrevista):** Shizune (Secretária de Atendimento), Tenten (Organizadora de Eventos)

---

## Storytelling e Storyboarding

### Narrativa

A história representa dois perfis centrais — **Sakura Haruno** (bolsista de pesquisa, E2) e **Kakashi Hatake** (professor orientador de extensão, E4) — ilustrando a jornada do estado atual de dificuldades até o estado futuro com o UFCA Connect.

Sakura está sobrecarregada com assinaturas, e-mails e prazos dispersos. Ao tentar resolver uma pendência com Kakashi nos corredores da UFCA, recebe a resposta padrão: *"Mande por e-mail"*. O professor, responsável por mais de 20 voluntários de extensão em 3 projetos simultâneos, não consegue rastrear quem enviou, qual tarefa está travada ou qual prazo está vencendo.

A comunicação informal via WhatsApp — mensagens sobre e-mail da PRPI mudado, anexos não visualizados e revisões sem resposta — reforça o caos identificado nas 4 entrevistas.

A virada ocorre com o UFCA Connect. Sakura registra atividades pelo celular na biblioteca. Kakashi cria tarefas por comando ao assistente. O kanban é atualizado automaticamente. No final: zero pendências.

### Descrição dos Quadros

| Quadro | Título | Descrição |
|---|---|---|
| 1 | O Labirinto Burocrático | Sakura rodeada de planilhas, assinaturas e prazos. Evidencia múltiplas ferramentas sem integração (E2) |
| 2 | A Busca pelo Professor | Sakura intercepta Kakashi no corredor para assinatura do relatório PRPI. Resposta: "Mande por e-mail" |
| 3 | Kakashi e seus 20+ Orientandos | Sem visibilidade: quem enviou? Prazos PRPI? Revisão travada? Valida a dor da Entrevista E4 |
| 4 | A Comunicação era um Caos | Troca de mensagens no WhatsApp sem rastreamento — padrão recorrente nas 4 entrevistas |
| 5 | O Futuro Chegou: UFCA Connect | Ponto de virada da narrativa: descoberta do sistema |
| 6 | A Segunda-Feira Sem Estresse | Kakashi usa o assistente: "Cria uma tarefa de Revisão Bibliográfica para a Sakura com prazo sexta." Sistema executa |
| 7 | Na Biblioteca UFCA | Sakura registra atividades pelo celular diretamente no sistema |
| 8 | Kanban Atualizado | Card "Análise de Dados" movendo para "Concluído". Sem Excel |
| 9 | O Controle Absoluto | Kakashi consulta pendências. Resposta: 0. "Sem estresse, sem papelada, sem e-mails perdidos." |

---

## HTA 1 — Rotina de Bolsas e Eventos Acadêmicos

**Objetivo raiz:** Monitorar, executar e validar atividades diárias de projetos acadêmicos  
**Plano 0:** Executar 1 (semanal); 2 e 3 (diário); 4 (mensal)

### Rotina de Bolsas

**1. Visualizar pendências e prazos vigentes** — Plano: 1.1 / 1.2 / 1.3
- 1.1  Acessar dashboard do vínculo ativo no UFCA Connect
- 1.2  Verificar tarefas com prazo próximo no kanban
- 1.3  Verificar status do relatório mensal (pendente / aprovado / devolvido)

**2. Atualizar progresso no dia a dia** — Plano: 2.1 > 2.2
- 2.1  Mover card de tarefa para o status atual — manualmente ou por comando ao assistente
- 2.2  Adicionar observação na tarefa atualizada

**3. Registrar dedicação e reuniões** — Plano: 3.1 > 3.2
- 3.1  Abrir formulário de nova atividade no módulo de relatório
- 3.2  Preencher: data (com suporte a envio retroativo), horas, categoria e descrição livre

**4. Validar entregas mensais** — Plano: 4.1 / 4.2 / 4.3
- 4.1  Orientador acessa lista de relatórios pendentes de aprovação
- 4.2  Aprova ou devolve com observação
- 4.3  Sistema gera PDF do relatório mensal automaticamente após aprovação

### Gestão de Eventos

**Objetivo raiz:** Promover, registrar frequência e certificar sem digitação manual  
**Plano 0:** 1 (antes) > 2 (divulgação) > 3 (no dia) > 4 (pós)

**1. Disponibilizar e divulgar o evento** — Plano: 1.1 > 1.2
- 1.1  Organizador cria evento com nome, data, local, capacidade e trilhas
- 1.2  Sistema publica na agenda institucional e no feed de notícias

**2. Realizar inscrição e controle prévio** — Plano: 2.1 > 2.2
- 2.1  Participante se inscreve — QR Code individual gerado automaticamente
- 2.2  Sistema controla vagas e ativa lista de espera ao atingir capacidade

**3. Controlar frequência no local** — Plano: 3.1 > 3.2
- 3.1  Voluntário lê QR Code do participante na entrada
- 3.2  Sistema registra presença em tempo real e atualiza painel do organizador

**4. Disponibilizar certificação pós-evento** — Plano: 4.1 > 4.2
- 4.1  Sistema gera certificado em PDF automaticamente após confirmação de presença
- 4.2  Participante acessa certificado no painel sem solicitação manual

---

## HTA 2 — Assistente com IA e Noticiário

### Assistente com IA

**Objetivo raiz:** Responder dúvidas e executar ações via linguagem natural  
**Plano 0:** Capturar Entrada (1) > Processar (2) > Agir (3)

**1. Capturar entrada** — Plano: 1.1 ou 1.2
- 1.1  Usuário digita dúvida ou comando em linguagem natural
- 1.2  (alternativa) Entrada por voz com transcrição automática

**2. Processar intenção e responder** — Plano: 2.1 > 2.2
- 2.1  Sistema identifica domínio da dúvida (PRAE, PRPI, evento, vínculo...)
- 2.2  Consulta base de conhecimento institucional e formula resposta com fonte identificada

**3. Executar ação no sistema** — Plano: 3.1 / 3.2
- 3.1  Quando implica ação (criar tarefa, mover card, registrar horas): executa via API interna
- 3.2  Quando não resolve: escala para secretário do setor com resumo automático do atendimento

### Noticiário e Oportunidades

**Objetivo raiz:** Descobrir editais e eventos institucionais relevantes sem busca manual  
**Plano 0:** Configurar (1) > Receber (2) > Agir (3)

**1. Configurar preferências** — Plano: 1.1 > 1.2
- 1.1  Selecionar categorias de interesse (pesquisa, extensão, eventos, bolsas)
- 1.2  Ativar alertas por e-mail para prazos críticos (≤ 7 dias)

**2. Consumir o feed** — Plano: 2.1 / 2.2
- 2.1  Acessar feed unificado de editais e notícias filtrado por perfil e vínculo ativo
- 2.2  Aplicar filtros adicionais por categoria, pró-reitoria ou intervalo de prazo

**3. Agir a partir do feed** — Plano: 3.1 / 3.2
- 3.1  Inscrever-se em evento pelo card do feed sem sair da tela (US25)
- 3.2  Orientador recebe alerta segmentado de editais de pesquisa e extensão separados do informe geral (E4)
