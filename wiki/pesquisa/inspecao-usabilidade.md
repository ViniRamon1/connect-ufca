# Inspeção de Usabilidade — UFCA Connect

> Promessa 05 — Entregável (v1.0.0)
> Equipe 11 · Vinicius Ramon · IHC · UFCA · 2026
> Protótipo inspecionado: Hi-Fi v1.1 — `https://viniramon1.github.io/ufca-connect/prototipo/`
> Protótipo corrigido: Hi-Fi v1.2 — 4 problemas Sev. 3 corrigidos (`uploads/ufca-connect-prototipo-v1.2.html`)
> Norma de referência: ISO 9241-11:2018

---

## Metodologia

Dois métodos de inspeção complementares aplicados ao protótipo de alta fidelidade (v1.1):

| Método | Base teórica | Foco | Avaliadores nesta inspeção |
|---|---|---|:---:|
| **CAEQ — Critérios Ergonômicos** | Bastien & Scapin (1993) | Conformidade com 8 critérios ergonômicos estruturais da interface | 1 |
| **Avaliação Heurística (AH)** | Nielsen (1994) | Violações às 10 heurísticas de usabilidade | 1 |

> **Limitação metodológica:** Ambas as inspeções foram realizadas por 1 avaliador. A cobertura esperada com 1 avaliador é ~35%; com 3–5 avaliadores a cobertura sobe para ~75% (Nielsen, 1992). Os resultados servem como guia de prioridades para a versão v1.2 do protótipo, não como inspeção formal completa.

**Escala de severidade (Nielsen):**

| Nível | Descrição |
|:---:|---|
| 4 | Catastrófico — impede a conclusão da tarefa |
| 3 | Maior — atrapalha significativamente; usuário pode desistir |
| 2 | Menor — dificulta, mas usuário consegue prosseguir |
| 1 | Cosmético — ocorre raramente ou tem impacto mínimo |
| 0 | Não é problema de usabilidade |

---

## Parte 1 — CAEQ: Critérios Ergonômicos de Bastien & Scapin (1993)

### Os 8 Critérios Ergonômicos

| # | Critério | O que avalia |
|---|---|---|
| C1 | **Condução** | Meios disponíveis para orientar o usuário na interação: presteza, agrupamento, feedback imediato |
| C2 | **Carga de trabalho** | Elementos relativos à carga perceptiva e cognitiva: brevidade e densidade informacional |
| C3 | **Controle explícito** | Processamento pelo sistema de ações explícitas do usuário e controle sobre o ritmo da interação |
| C4 | **Adaptabilidade** | Capacidade da interface de se adaptar ao contexto e nível de experiência do usuário |
| C5 | **Gestão de erros** | Mecanismos para prevenir, detectar e corrigir erros: proteção, qualidade das mensagens, correção |
| C6 | **Consistência** | Coerência nas escolhas de design (rótulos, ícones, comportamentos) entre módulos e telas |
| C7 | **Significado dos códigos** | Adequação entre denominações, abreviações e ícones e seus referentes no mundo do usuário |
| C8 | **Compatibilidade** | Grau de similaridade entre as características dos usuários e a organização da interface |

---

### Problemas identificados — CAEQ

| ID | Tela / Fluxo | Critério | Problema identificado | Sev. | Recomendação |
|---|---|---|---|:---:|---|
| C01 | Dashboard do bolsista — badges de status | C1 — Condução / Feedback imediato | Badges verde/amarelo/vermelho de status do relatório aparecem sem legenda na primeira visualização; usuário novato precisa adivinhar o significado | 2 | Exibir tooltip ou legenda inline ("verde = aprovado · amarelo = pendente · vermelho = atrasado") na primeira vez que o usuário acessa o dashboard |
| C02 | Dashboard do bolsista — tela inicial | C2 — Carga de trabalho / Densidade informacional | Tela acumula kanban + barra de progresso de horas + badge de prazo + seção de próximas atividades sem hierarquia visual clara; carga cognitiva elevada para primeiro acesso | 2 | Definir hierarquia visual: destaque o prazo e o status do relatório no topo; kanban abaixo como contexto secundário |
| C03 | Formulário de atividade — campo de horas | C5 — Gestão de erros / Qualidade da mensagem | A validação bloqueia o envio com horas = 0 (correto), mas a mensagem exibida é genérica ("Campo obrigatório") sem indicar o valor mínimo esperado ou o motivo do bloqueio | 3 | Substituir por: "Informe as horas trabalhadas — o relatório não pode ser enviado sem pelo menos 1 hora registrada" com destaque no campo |
| C04 | Tela de devolução — orientador | C3 — Controle explícito / Controle do usuário | Campo de observação exige mínimo de 20 caracteres mas não exibe contador de caracteres; orientador não sabe quantos caracteres faltam para liberar o botão "Devolver" | 2 | Adicionar contador "X / 20 caracteres" abaixo do campo; botão fica desabilitado até o mínimo ser atingido |
| C05 | Dashboard do orientador — pós-aprovação | C1 — Condução / Feedback imediato | Após clicar "Aprovar", o sistema registra a aprovação mas permanece na tela do relatório aprovado sem retornar automaticamente à fila de pendentes; orientador precisa navegar manualmente | 2 | Após aprovação: exibir toast "Relatório aprovado ✓" e redirecionar para a fila de pendentes em 2 s |
| C06 | Global — terminologia institucional | C7 — Significado dos códigos | Termos institucionais (PROCULT, PIBIC-AF, RNA, PRPI) aparecem sem glossário, tooltip ou descrição em toda a interface; calouros e orientandos de primeira bolsa não conhecem as siglas | 2 | Adicionar tooltip contextual na primeira ocorrência de cada sigla; ou link para glossário institucional no rodapé |
| C07 | Kanban — coluna "Concluído" | C5 — Gestão de erros / Proteção contra erros | Mover card para a coluna "Concluído" via drag-and-drop não solicita confirmação e não oferece desfazer visível; a ação é tratada como definitiva | 2 | Exibir snackbar "Tarefa concluída — Desfazer" por 5 s após mover o card; ou modal de confirmação para tasks com status "em andamento" |
| C08 | Feed de notícias | C4 — Adaptabilidade / Flexibilidade | Usuário não consegue marcar notícia como "lida" nem ocultar conteúdo irrelevante para seu perfil; feed é idêntico para bolsista, orientador e servidor | 1 | Filtro por categoria (bolsa · evento · edital · institucional) e marcação "Lida" por item; nice-to-have para v2 |

**Distribuição CAEQ:**

| Sev. 4 | Sev. 3 | Sev. 2 | Sev. 1 |
|:---:|:---:|:---:|:---:|
| 0 | 1 | 6 | 1 |

---

## Parte 2 — Avaliação Heurística (Nielsen, 1994) — Protótipo Hi-Fi v1.1

### Problemas identificados — AH

| ID | Tela / Fluxo | Heurística | Problema identificado | Sev. | Recomendação |
|---|---|---|---|:---:|---|
| H01 | Navbar global | H4 — Consistência e padronização | Ícones 🔔 (notificações) e 👤 (perfil) não têm rótulo de texto; todos os outros itens do navbar têm rótulo — cria inconsistência de padrão | 2 | Adicionar rótulo "Notificações" e "Meu perfil" abaixo dos ícones, ou exibir via tooltip no hover; `aria-label` já existe — adicionar texto visível |
| H02 | Menu lateral — orientador | H1 — Visibilidade do estado | Contador de relatórios pendentes não aparece como badge no item "Aprovações" do menu lateral; orientador descobre os pendentes somente ao abrir a lista | 3 | Badge numérico vermelho no item "Aprovações" do menu: "Aprovações (3)" — mesmo padrão de e-mail com mensagens não lidas |
| H03 | Fluxo de inscrição em evento | H1 — Visibilidade do estado | Sem indicador de carregamento entre o clique em "Confirmar inscrição" e o aparecimento do QR Code; gap de 1–2 s parece travamento para o usuário | 2 | Spinner ou mensagem "Gerando sua confirmação..." entre o clique e o QR Code |
| H04 | Tela de correção — bolsista | H6 — Reconhecimento em vez de memorização | Ao abrir a tela de correção pós-devolução, o campo apontado pela observação do orientador não está visualmente destacado; bolsista precisa reler tudo para encontrar o problema | 3 | Rolar automaticamente até o campo problemático e destacá-lo com borda colorida + ícone de aviso; a observação do orientador deve aparecer acima do campo |
| H05 | Dashboard do orientador | H1 — Visibilidade do estado | Sem indicação de "última sincronização" nos dados da lista de orientandos; orientador não sabe se os dados estão atualizados em tempo real ou defasados | 2 | Texto "Atualizado há X min" no topo da lista; botão de atualizar manual |
| H06 | Tela de confirmação de envio | H3 — Controle e liberdade | Botão "Voltar e editar" está como link textual pequeno na tela de confirmação, concorrendo visualmente com o botão primário "Confirmar envio"; usuário pode não perceber que pode editar | 2 | Elevar "Voltar e editar" para botão secundário com o mesmo peso visual do primário |
| H07 | Assistente — card de resposta | H2 — Correspondência com mundo real | Fonte citada exibe apenas "Resolução PRPI 04/2026" sem título descritivo nem ano de vigência; usuário novato não consegue interpretar a referência | 2 | Exibir "Fonte: Resolução PRPI 04/2026 — Normas para bolsas de extensão" com link para o documento |
| H08 | Tela de administrador — gestão de usuários | H7 — Flexibilidade e eficiência | Tela UC26 (Gerenciar Usuários) não tem campo de busca por nome ou e-mail; com 100+ usuários, rolagem é inviável | 3 | Campo de busca no topo da lista com filtro em tempo real; filtros por perfil (bolsista · orientador · servidor) |
| H09 | Global — estados de erro de rede | H9 — Ajuda a reconhecer e recuperar de erros | Nenhum estado de erro de conectividade está documentado nas telas; se a API falhar, o usuário não recebe mensagem — a tela simplesmente não carrega | 2 | Tela de erro de rede padrão: "Sem conexão — verifique sua internet e tente novamente" com botão "Tentar novamente" |
| H10 | Global — ajuda contextual | H10 — Ajuda e documentação | Nenhuma tela oferece ajuda contextual sem sair do fluxo; único ponto de suporte é o Assistente IA, que não cobre dúvidas sobre como usar a própria interface | 2 | Ícone de ajuda "?" fixo em cada tela principal; abre painel lateral com FAQ da tela atual (nice-to-have para v2) |

**Distribuição AH:**

| Sev. 4 | Sev. 3 | Sev. 2 | Sev. 1 |
|:---:|:---:|:---:|:---:|
| 0 | 3 | 6 | 0 |

---

## Parte 3 — Status dos Problemas Pré-Prototipagem (P04 → Hi-Fi v1.1)

Problemas identificados na inspeção pré-protótipo (P04, base: wireframes) e seu status no protótipo hi-fi v1.1:

| ID P04 | Problema original | Status no Hi-Fi v1.1 | Evidência |
|---|---|:---:|---|
| HE-P01 | Campo de horas sem validação antes do envio (Sev. 4) | ✅ Corrigido | Envio bloqueado se horas = 0; campo destacado (US39 implementada) |
| HE-P02 | Status do relatório não em destaque no dashboard (Sev. 3) | ✅ Corrigido | Banner persistente de status com cor semântica no topo do dashboard |
| HE-P03 | Sem histórico de atividades na tela de aprovação (Sev. 3) | ✅ Corrigido | Painel side-by-side: relatório + histórico de horas/tarefas implementado |
| HE-P04 | Erro do assistente sem tela separada (Sev. 3) | ✅ Corrigido | Tela de erro + botão "Falar com secretário" implementados (US05) |
| HE-P05 | Sem confirmação antes de devolver (Sev. 3) | ⚠️ Parcial | Campo de observação obrigatório implementado; modal de confirmação ausente |
| HE-P06 | Sem confirmação de inscrição bem-sucedida (Sev. 2) | ✅ Corrigido | Tela de QR Code exibida após inscrição confirmada (US16) |
| HE-P07 | Sem padrão de botões primários × secundários (Sev. 2) | ✅ Corrigido | Design system com hierarquia visual definida no hi-fi |
| HE-P08 | Orientador sem filtro rápido por status (Sev. 2) | ⚠️ Parcial | Badges visuais implementados; filtro por texto/status ausente → novo problema H08 |
| HE-P09 | Feed sem hierarquia entre notícias e editais urgentes (Sev. 2) | ⚠️ Parcial | Distinção visual presente mas sem banner URGENTE para prazos < 7 dias |
| HE-P10 | Termos do SIGAA sem equivalente natural (Sev. 1) | ✅ Corrigido | Rótulos em linguagem natural; tooltip nos termos técnicos |

**Resumo P04 → v1.1:** 7 corrigidos · 3 parcialmente corrigidos · 0 não corrigidos

---

## Resumo Consolidado

### Todos os problemas por severidade

| ID | Origem | Tela / Fluxo | Sev. | Status |
|---|---|---|:---:|:---:|
| C03 | CAEQ | Formulário de atividade — mensagem de validação | 3 | ✅ v1.2 |
| H02 | AH | Menu lateral — badge de pendentes (orientador) | 3 | ✅ v1.2 |
| H04 | AH | Tela de correção — destaque do campo apontado | 3 | ✅ v1.2 |
| H08 | AH | Administrador — busca de usuários | 3 | ✅ v1.2 |
| C01 | CAEQ | Dashboard — legenda dos badges de status | 2 | Aberto |
| C02 | CAEQ | Dashboard — densidade informacional | 2 | Aberto |
| C04 | CAEQ | Devolução — contador de caracteres | 2 | Aberto |
| C05 | CAEQ | Pós-aprovação — redirecionamento automático | 2 | Aberto |
| C06 | CAEQ | Global — terminologia institucional | 2 | Aberto |
| C07 | CAEQ | Kanban — confirmação ao concluir tarefa | 2 | Aberto |
| H01 | AH | Navbar — ícones sem rótulo | 2 | Aberto |
| H03 | AH | Inscrição em evento — carregamento do QR | 2 | Aberto |
| H05 | AH | Dashboard orientador — data de sincronização | 2 | Aberto |
| H06 | AH | Confirmação de envio — botão voltar e editar | 2 | Aberto |
| H07 | AH | Assistente — descrição da fonte citada | 2 | Aberto |
| H09 | AH | Global — erro de rede | 2 | Aberto |
| H10 | AH | Global — ajuda contextual | 2 | Aberto |
| C08 | CAEQ | Feed — marcação de lido / filtro por perfil | 1 | Aberto |

**Total: 4 Sev. 3 · 13 Sev. 2 · 1 Sev. 1 · 0 Sev. 4**
**Em aberto após v1.2: 0 Sev. 3 · 13 Sev. 2 · 1 Sev. 1**

```mermaid
pie title Distribuição por severidade (18 problemas)
    "Sev. 3 — Maior" : 4
    "Sev. 2 — Menor" : 13
    "Sev. 1 — Cosmético" : 1
```

### Correções aplicadas no Protótipo v1.2

**Corrigidos (Sev. 3 — todos):**
- C03 ✅ — Mensagem de validação específica + foco no campo de horas
- H02 ✅ — Badge com tooltip "X relatório(s) aguardando revisão" no sidebar
- H04 ✅ — Textarea destacada em vermelho + auto-scroll ao card de feedback
- H08 ✅ — Campo de busca em tempo real na lista de orientandos

**Backlog v1.3 (Sev. 2 críticos):**
- C04 — Contador de caracteres na devolução
- C05 — Redirecionamento automático pós-aprovação
- H01 — Rótulo dos ícones do navbar
- H06 — Botão "Voltar e editar" na confirmação de envio

**Backlog v2 (Sev. 1 / nice-to-have):**
- C08 — Feed personalizado por perfil
- H10 — Ajuda contextual por tela

```mermaid
pie title Status dos problemas após v1.2 (18 total)
    "Corrigidos em v1.2 (Sev. 3)" : 4
    "Abertos — Backlog v1.3 (Sev. 2)" : 13
    "Abertos — Backlog v2 (Sev. 1)" : 1
```

---

## Próximos Passos

| Prioridade | Ação | Versão alvo | Status final |
|---|---|---|:---:|
| Alta | Corrigir os 4 itens Sev. 2 críticos do Backlog v1.3 (C04, C05, H01, H06) | v1.3 | ✅ |
| Alta | Ampliar a inspeção para 3–5 avaliadores independentes para atingir ~75% de cobertura | P06 | Não realizado — permanece em Trabalhos Futuros do relatório técnico |
| Média | Realizar teste de usabilidade com usuários reais (Sakura / Kakashi como personas-alvo) para validar os problemas Sev. 2 ainda abertos | P06 | ✅ — ver `resultados-teste-usabilidade.md` (SUS 91,25) |
| Média | Revisar problemas Sev. 2 restantes (C01, C02, C06, C07, H03, H05, H07, H09) e priorizar por impacto na jornada crítica (Fluxo 2 — Relatório de Atividades) | v1.4 | ✅ — todos corrigidos em v1.4 |
| Baixa | Implementar itens Sev. 1 nice-to-have (C08, H10) no roadmap de v2 | v2.0 | ✅ — H10 corrigido em v1.4; C08 corrigido em v1.5 |

> **Atualização (15/08/2026 — revisão do relatório técnico do Marco 02):** todos os itens desta tabela foram concluídos, com exceção da ampliação da inspeção para 3–5 avaliadores independentes (mantida como trabalho futuro por exigir recursos além do escopo deste trabalho). O backlog de usabilidade está em **0 problemas abertos** — ver `registro-problemas-usabilidade.md` § Resumo Executivo (v1.5).
