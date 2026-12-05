# Service Blueprint — UFCA Connect

> Promessa 04 — Entregável (v1.0.0)
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos e IHC · UFCA · 2026
> Cenário: Entrega e Aprovação do Relatório Mensal de Atividades
> Personas: Sakura Haruno (Bolsista) · Kakashi Hatake (Orientador)

---

## Estrutura do Blueprint

O Service Blueprint é o complemento do Mapa de Jornada: enquanto a jornada mostra a perspectiva emocional do usuário, o blueprint expõe toda a maquinaria organizacional por trás da experiência.

### 5 Camadas (Bitner, Ostrom & Morgan · NNGroup)

| Camada | O que representa |
|---|---|
| **Evidências físicas** | O que o usuário vê, toca ou recebe em cada momento: telas, e-mails, notificações, PDFs |
| **Ações do usuário** | O que a persona faz em cada etapa do serviço |
| **Frontstage** *(acima da linha de visibilidade)* | O que o sistema exibe ou executa de forma visível ao usuário |
| **Backstage** *(abaixo da linha de visibilidade)* | Lógica interna, validações, triggers e jobs não visíveis ao usuário |
| **Processos de suporte** *(abaixo da linha de interação interna)* | Infraestrutura e sistemas externos que habilitam o serviço |

### 3 Linhas Estruturais

- **Linha de interação** — separa ações do usuário do frontstage
- **Linha de visibilidade** — separa frontstage (visível) do backstage (invisível)
- **Linha de interação interna** — separa backstage dos processos de suporte

### Legenda

| Símbolo | Significado |
|---|---|
| 🔴 | Ponto de falha no estado atual |
| ⏱ | Tempo de espera |
| ✅ | Comportamento implementado na solução |
| «ext.» | Sistema ou serviço externo ao UFCA Connect (dependência de terceiros) |

---

## Visão Geral (Diagrama)

![Service Blueprint — UFCA Connect](../uploads/service-blueprint-visual.svg)

---

## Blueprint por Etapa do Serviço

### Etapa 1 — Alerta de prazo (D-3)

> Corresponde à Etapa 1 do Mapa de Jornada de Sakura

| Camada | Estado atual (dor) | Estado futuro (UFCA Connect) |
|---|---|---|
| **Evidência física** | Mensagem de WhatsApp da orientadora | Notificação push / e-mail com prazo exato e link direto |
| **Ação de Sakura** | Descobre o prazo reativamente pelo WhatsApp | Recebe alerta proativo D-3; acessa dashboard pelo link |
| **Frontstage** | — | Dashboard exibe badge "3 dias restantes" + link "Enviar relatório" |
| **Backstage** | — | Job agendado diário: consulta bolsistas com prazo em ≤3 dias → dispara notificação |
| **Processos de suporte** | — | BD vínculos (tabela de prazos) · Serviço de notificação «ext.» |
| **Pontos de falha** | 🔴 Notificação não existe → bolsista descobre por acaso | ✅ Alerta automático elimina dependência de WhatsApp |

---

### Etapa 2 — Registro de atividades

> Corresponde à Etapa 2 do Mapa de Jornada de Sakura

| Camada | Estado atual (dor) | Estado futuro (UFCA Connect) |
|---|---|---|
| **Evidência física** | Formulário do SIGAA sem retroatividade clara | Formulário de lançamento com seletor de data e validação inline |
| **Ação de Sakura** | Tenta lançar atividades retroativas; SIGAA bloqueia sem mensagem clara | Seleciona data retroativa dentro do período do vínculo; preenche horas, categoria e descrição |
| **Frontstage** | SIGAA: formulário sem feedback de retroatividade (E2) | Seletor de data com retroatividade total dentro do período; validação inline de campos obrigatórios |
| **Backstage** | — | API valida: data ∈ [início\_vínculo, fim\_vínculo]; calcula total de horas do período |
| **Processos de suporte** | SIGAA (sistema externo, sem API acessível) | BD vínculos · BD atividades · Regra RN-A01 (período de vínculo obrigatório) |
| **Pontos de falha** | 🔴 Datas retroativas bloqueadas sem mensagem de erro clara (E2) | ✅ Retroatividade com validação clara elimina bloqueio |

---

### Etapa 3 — Preenchimento e envio do relatório

> Corresponde às Etapas 3–4 do Mapa de Jornada de Sakura

| Camada | Estado atual (dor) | Estado futuro (UFCA Connect) |
|---|---|---|
| **Evidência física** | Formulário de relatório do SIGAA | Tela de formulário + tela de confirmação com resumo antes do envio |
| **Ação de Sakura** | Preenche horas, categorias e descrições; envia sem confirmação | Preenche formulário; vê tela de confirmação com resumo de horas; confirma envio |
| **Frontstage** | SIGAA: sem validação de campo de horas (E4: "campo frequentemente esquecido") | Validação obrigatória: envio bloqueado se horas = 0, campo destacado em vermelho; tela de confirmação mostra resumo |
| **Backstage** | — | Valida campos obrigatórios → cria registro de relatório (status: `AGUARDANDO_APROVACAO`) → dispara notificação ao orientador |
| **Processos de suporte** | — | BD relatórios · BD atividades (consolida horas do período) · Serviço de notificação «ext.» |
| **Pontos de falha** | 🔴 Campo de horas esquecido → relatório devolvido (E4) | ✅ Validação bloqueia envio com 0 horas |
| **⏱ Tempo de espera** | Sakura aguarda revisão do orientador sem previsão de prazo | Alerta proativo ao orientador (etapa 4) + status "Aguardando aprovação" visível no dashboard de Sakura |

---

### Etapa 4 — Notificação ao orientador e fila de aprovação

> Corresponde às Etapas 1–2 do Mapa de Jornada de Kakashi

| Camada | Estado atual (dor) | Estado futuro (UFCA Connect) |
|---|---|---|
| **Evidência física** | Mensagem de WhatsApp da Sakura informando o envio | E-mail/push para Kakashi com link direto ao relatório |
| **Ação de Kakashi** | Recebe aviso por WhatsApp; navega pelo SIGAA para encontrar o relatório | Recebe notificação; clica no link; acessa fila de aprovações no dashboard |
| **Frontstage** | SIGAA: sem fila centralizada de aprovações (E4) | Dashboard do orientador: fila de relatórios pendentes com badge "Novo", ordenados por prazo |
| **Backstage** | — | Trigger ao salvar relatório: insere registro na fila de aprovação do orientador · marca notificação como enviada |
| **Processos de suporte** | — | BD filas de aprovação · Serviço de e-mail/push «ext.» · BD vínculos (relação bolsista–orientador) |
| **Pontos de falha** | 🔴 Orientador não é notificado → descobre por WhatsApp (E4: "informação em 5 canais distintos") | ✅ Notificação automática vinculada ao evento de envio |

---

### Etapa 5 — Análise do relatório pelo orientador

> Corresponde às Etapas 3–4 do Mapa de Jornada de Kakashi

| Camada | Estado atual (dor) | Estado futuro (UFCA Connect) |
|---|---|---|
| **Evidência física** | PDF do relatório em aba separada; anotações pessoais do orientador | Painel de aprovação: relatório + histórico de tarefas e horas do período, lado a lado |
| **Ação de Kakashi** | Abre o PDF do relatório em aba separada; consulta a memória ou caderno para verificar horas | Lê o relatório no painel integrado; consulta histórico de atividades e horas já disponível na tela |
| **Frontstage** | PDF externo; SIGAA sem visão histórica integrada (E4) | Painel side-by-side: relatório completo + linha do tempo de atividades do período + totais de horas |
| **Backstage** | — | API busca atividades do bolsista do período do relatório → calcula totais por categoria |
| **Processos de suporte** | — | BD atividades · BD relatórios |
| **Pontos de falha** | 🔴 Orientador depende da memória para verificar horas (E4: "delega a estudante líder informal") | ✅ Contexto histórico integrado elimina dependência de memória |
| **⏱ Tempo de espera** | Kakashi pode levar dias para acessar o relatório | Fila priorizada por prazo reduz tempo de espera |

---

### Etapa 6 — Decisão: devolver ou aprovar

> Corresponde às Etapas 5–6 do Mapa de Jornada de Kakashi

| Camada | Estado atual (dor) | Estado futuro (UFCA Connect) |
|---|---|---|
| **Evidência física** | Mensagem de WhatsApp para a Sakura | Formulário de devolução com campo de observação vinculado à tarefa + confirmação de registro |
| **Ação de Kakashi** | Envia mensagem por WhatsApp com instrução de correção (sem histórico) | Clica "Devolver" → escreve observação vinculada à tarefa específica → confirma; ou clica "Aprovar" (→ vai para Etapa 8) |
| **Frontstage** | WhatsApp: sem rastreabilidade (E4, E2) | Painel de aprovação: botões "Aprovar" e "Devolver" + formulário de observação com campo obrigatório |
| **Backstage** | — | Se devolver: atualiza status → `DEVOLVIDO` · cria registro de devolução com timestamp e texto · dispara notificação para Sakura com link direto à tarefa |
| **Processos de suporte** | — | BD relatórios · BD histórico de devoluções · Serviço de notificação «ext.» |
| **Pontos de falha** | 🔴 Devolução por WhatsApp sem rastreabilidade; bolsista pode não entender o que corrigir (E2, E4) | ✅ Registro formal com timestamp; link direto na notificação elimina ambiguidade |

---

### Etapa 7 — Correção e reenvio (fluxo de devolução)

> Corresponde à Etapa 6 do Mapa de Jornada de Sakura

| Camada | Estado atual (dor) | Estado futuro (UFCA Connect) |
|---|---|---|
| **Evidência física** | Mensagem de WhatsApp com observação genérica | E-mail com texto da observação + link direto à tarefa a corrigir |
| **Ação de Sakura** | Abre SIGAA; tenta localizar o campo a corrigir sem referência clara; corrige e reenvia | Clica no link do e-mail → abre diretamente a tarefa apontada → corrige → reenvia; vê confirmação "Aguardando revisão" |
| **Frontstage** | SIGAA: sem destaque do item a corrigir | Tela de correção: tarefa problemática destacada; campo de correção em foco; botão "Reenviar para aprovação" |
| **Backstage** | — | Atualiza status → `CORRIGIDO_AGUARDANDO` · versiona a correção · dispara notificação de reenvio ao orientador |
| **Processos de suporte** | — | BD relatórios (versionamento de correções) · Serviço de notificação «ext.» |
| **Pontos de falha** | 🔴 Reenvio sem confirmação explícita; orientador não sabe que foi reenviado (E4) | ✅ Notificação automática de reenvio ao orientador; status visível para ambos |
| **⏱ Tempo de espera** | Orientador não sabe do reenvio; novo ciclo de espera indefinido | Notificação automática de reenvio aciona nova rodada de análise; status "Em revisão" visível para Sakura |

---

### Etapa 8 — Aprovação final e geração do PDF

> Corresponde à Etapa 8 de Kakashi / Etapas 7–8 de Sakura

| Camada | Estado atual (dor) | Estado futuro (UFCA Connect) |
|---|---|---|
| **Evidência física** | Aprovação registrada no SIGAA sem notificação automática | E-mail/push "Relatório aprovado" · PDF disponível no dashboard |
| **Ação de Kakashi** | Aprova no SIGAA | Aprova com um clique no painel de aprovação |
| **Ação de Sakura** | Precisa perguntar à orientadora se foi aprovado | Recebe notificação automática; abre dashboard; baixa PDF |
| **Frontstage** | SIGAA: sem notificação automática para o bolsista | Status muda para "Aprovado ✓"; PDF disponível para download; dashboard de pagamentos atualizado |
| **Backstage** | PDF gerado manualmente em outra ferramenta (E4) | Gera PDF consolidado · registra aprovação com timestamp · notifica Sakura em ≤5 min · verifica pendências de pagamento no BD |
| **Processos de suporte** | — | Gerador de PDF · BD relatórios · BD vínculos/pagamentos · Serviço de notificação «ext.» |
| **Pontos de falha** | 🔴 Bolsista não é notificada automaticamente; PDF manual | ✅ Pipeline automático: aprovação → PDF → notificação em ≤5 min (US11, US12) |

---

## Resumo dos Pontos de Falha Críticos

| Etapa | Ponto de falha atual | Solução UFCA Connect | US |
|---|---|---|---|
| 1 | Bolsista descobre prazo por WhatsApp | Alerta automático D-3 | US30 |
| 2 | SIGAA bloqueia retroatividade sem mensagem clara | Formulário com retroatividade explícita | US07 |
| 3 | Campo de horas não validado → devoluções | Validação obrigatória antes do envio | US39 |
| 4 | Orientador não é notificado do envio | Notificação automática ao evento de envio | US11 |
| 5 | Orientador sem contexto histórico | Painel integrado com histórico de atividades | US11 · US09 |
| 6 | Devolução por WhatsApp sem rastreabilidade | Canal formal com registro e link direto | US11 · US38 |
| 7 | Orientador não sabe do reenvio | Notificação automática de reenvio | US11 |
| 8 | Bolsista não é notificada da aprovação; PDF manual | Aprovação → PDF → notificação automática em ≤5 min | US11 · US12 |

---

## Rastreabilidade: Blueprint × Mapa de Jornada × BPMN

| Etapa do Blueprint | Etapa Sakura | Etapa Kakashi | BPMN P1 |
|---|---|---|---|
| 1. Alerta de prazo | 1 | — | — |
| 2. Registro de atividades | 2 | — | Pool Bolsista: Lançar Atividades |
| 3. Envio do relatório | 3–4 | — | Pool Bolsista: Preencher e Enviar |
| 4. Notificação ao orientador | 5 | 1–2 | Gateway: Relatório enviado → Notificação |
| 5. Análise do relatório | — | 3–4 | Pool Orientador: Revisar Relatório |
| 6. Decisão | — | 5–6 | Gateway: Aprovar / Devolver |
| 7. Correção e reenvio | 6 | 7 | Pool Bolsista: Corrigir e Reenviar |
| 8. Aprovação final | 7–8 | 8 | Pool Orientador: Aprovar + Gerar PDF |
