# Mapas de Jornada — UFCA Connect

> Promessa 04 — Entregável (v2.2.0)
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos e IHC · UFCA · 2026
> Personas: Sakura Haruno (Bolsista) · Kakashi Hatake (Orientador)
> Cenário compartilhado: Ciclo completo do relatório mensal de atividades
> Tipo: Estado atual (dores documentadas) + Oportunidades de design (estado futuro)

---

## Diagrama Visual

![Mapas de Jornada — UFCA Connect](../uploads/journey-map-v2.2.svg)

---

## Mapa 1 — Sakura Haruno (Bolsista PROCULT)

---

### Contexto

Sakura Haruno é bolsista PROCULT (Engenharia de Software) com vínculo PIBIC-AF ativo. O cenário cobre o ciclo completo de um relatório mensal: da lembrança do prazo até a aprovação pelo orientador. Todos os pontos de dor estão rastreados à entrevista E2 e às User Stories especificadas.

**Expectativas de Sakura:** Quer saber com antecedência o prazo, registrar atividades sem burocracia e receber retorno rápido sobre a aprovação sem precisar usar WhatsApp como canal oficial.

---

### Jornada

> **Nota sobre contagem de etapas:** Este mapa tem 8 etapas (consolidadas das 10 originais). As antigas etapas 1–2 foram mescladas em "Descoberta do prazo" (mesmo momento, duas ações consecutivas); as antigas etapas 7–8 foram mescladas em "Devolução e correção" (mesmo ciclo sem quebra). Isso alinha com a recomendação NNGroup de 5–7 etapas para mapas de jornada, evitando confusão entre etapas e passos individuais.

| Etapa | Ação | Pensamento | Emoção | Ponto de dor | Oportunidade | Canal |
|---|---|---|---|---|---|---|
| **1. Descoberta do prazo** | Recebe mensagem no WhatsApp da orientadora perguntando pelo relatório; abre SIGAA para confirmar a data exata | "Vence hoje? Cadê essa informação no SIGAA..." | Ansiedade · Surpresa · Frustração | Prazo comunicado por WhatsApp sem registro; SIGAA não exibe prazo em destaque (E2: "comunicação sem histórico") | Alerta automático D-3 com prazo exato + link direto; dashboard com badge de dias restantes (US30 · US31) | WhatsApp → SIGAA → UFCA Connect |
| **2. Lançamento de atividades** | Tenta lançar atividades de dias anteriores | "Espero que aceite data retroativa..." | Insegurança | SIGAA não aceita datas retroativas claramente ou bloqueia sem mensagem adequada (E2) | Seletor de data com retroatividade total dentro do período do vínculo (US07) | SIGAA → Formulário UFCA Connect |
| **3. Preenchimento do relatório** | Preenche horas, categorias e descrições | "Não esqueci nenhum campo?" | Concentração · Risco de erro | Campo de horas esquecido com frequência; sem validação antes do envio (E4: "campo frequentemente esquecido no SIGAA") | Validação obrigatória: envio bloqueado se horas = 0, com campo destacado (US39) | Formulário UFCA Connect |
| **4. Envio do relatório** | Clica em "Enviar relatório" | "Confirmei tudo? Não quero que seja devolvido de novo." | Alívio antecipado · Medo de erro | Relatório já foi devolvido por erros de preenchimento anteriores (E2, E4) | Tela de confirmação com resumo de horas, categorias e prazo antes do envio final | UFCA Connect |
| **5. Aguarda resposta** | Verifica o WhatsApp esperando retorno da orientadora | "Será que ela aprovou? Não tenho como saber pelo sistema..." | Incerteza · Ansiedade | Aprovação ou devolução comunicada informalmente sem histórico rastreável (E2) | Notificação por e-mail em até 5 min após aprovação ou devolução, com texto da observação (US08) | WhatsApp → E-mail + UFCA Connect |
| **6. Devolução e correção** | Recebe no WhatsApp "Precisa corrigir a tarefa X"; abre o sistema pelo link, corrige e reenvia | "Preciso corrigir agora... Agora vai." | Frustração · Urgência · Alívio parcial | Observação sem histórico formal; sem link direto ao item; reenvio sem confirmação de recebimento (E2) | Canal formal com histórico + link direto + confirmação "Relatório na fila de aprovação" após reenvio (US08 · US38 · US31) | WhatsApp → UFCA Connect |
| **7. Aprovação** | Recebe confirmação de aprovação | "Finalmente, posso confirmar o pagamento." | Alívio · Satisfação | Sem notificação automática — precisava perguntar à orientadora (E2) | Notificação automática de aprovação com status atualizado no dashboard (US08) | E-mail + Dashboard UFCA Connect |
| **8. Confirmação do pagamento** | Verifica se a bolsa será creditada sem pendências | "Espero que não apareça nenhuma pendência agora..." | Incerteza residual | Pendências podem aparecer após a aprovação sem aviso antecipado (E2: "pendências que ocorrem porque eles não registram no sistema") | Status de pagamento visível no dashboard: "Sem pendências" ou "Pendência: [descrição]" (US31) | UFCA Connect |

---

### Curva Emocional

![Curva Emocional — Sakura Haruno](../uploads/curva-emocional-sakura.svg)

```
Alta  │                                              ● (7)
      │              ● (3)     ● (4)
      │ ● (1)   ● (2)                    ● (6·parcial)
      │                         ● (5) ● (6·devolução)       ● (8·residual)
Baixa └──────────────────────────────────────────────────────
       1     2     3     4     5     6     7     8
```

**Momentos críticos de intervenção:**
- **Etapa 1:** Alerta proativo D-3 substitui descoberta reativa pelo WhatsApp
- **Etapa 2:** Retroatividade clara elimina bloqueio do lançamento
- **Etapa 5–6:** Canal formal com link direto substitui WhatsApp na devolução
- **Etapa 8:** Status de pagamento elimina incerteza residual pós-aprovação

**Momento da Verdade — Etapa 7:** primeira notificação de aprovação recebida pelo sistema, sem precisar perguntar à orientadora. Se o UFCA Connect falhar aqui, o bolsista volta ao WhatsApp como canal oficial de feedback — e a proposta de valor do produto colapsa nesse ponto.

---

### Rastreabilidade de Oportunidades

| Etapa | Oportunidade | US |
|---|---|---|
| 1 | Alerta automático D-3 + dashboard com prazo em destaque | US30 · US31 |
| 2 | Formulário com retroatividade validada | US07 |
| 3 | Validação obrigatória de horas antes do envio | US39 |
| 4 | Tela de confirmação pré-envio com resumo | US31 |
| 5 | Notificação de devolução/aprovação com texto da observação | US08 |
| 5–6 | Canal formal com histórico + link direto à tarefa + confirmação de reenvio | US08 · US38 · US31 |
| 7 | Notificação automática de aprovação com status atualizado | US08 |
| 8 | Status de pagamento no dashboard | US31 |

---

## Mapa 2 — Kakashi Hatake (Professor Orientador)

### Contexto

Kakashi Hatake é professor orientador de extensão com 3 projetos simultâneos e mais de 20 voluntários. O cenário cobre o ciclo de aprovação do relatório de Sakura: do recebimento da notificação até a aprovação final com geração de PDF. Todos os pontos de dor estão rastreados à entrevista E4 e às User Stories especificadas.

**Expectativas de Kakashi:** Quer ser notificado automaticamente quando um bolsista enviar relatório, analisar com contexto histórico disponível e registrar formalmente decisões sem depender de WhatsApp.

---

### Jornada

> **Nota sobre contagem de etapas:** Este mapa tem 9 etapas. A etapa 9 (Visão geral do painel) cobre um comportamento distinto — gestão consolidada de todos os orientandos (US13) — que não pode ser mesclada sem perda de informação relevante para os requisitos. Desvio documentado da recomendação NNGroup de 5–7 etapas.

| Etapa | Ação | Pensamento | Emoção | Ponto de dor | Oportunidade | Canal |
|---|---|---|---|---|---|---|
| **1. Notificação de envio** | Recebe mensagem da Sakura no WhatsApp avisando que enviou o relatório | "Ela enviou? Não recebi nada do sistema..." | Neutro · Desconforto | Sistema não notifica o orientador — bolsista avisa por WhatsApp (E4: "informação em 5 canais distintos") | Notificação automática ao orientador assim que o relatório é enviado, com link direto (US11) | WhatsApp → UFCA Connect |
| **2. Localização do relatório** | Abre o SIGAA e navega para encontrar o relatório pendente | "Qual menu era mesmo? Isso muda toda vez que atualizam..." | Frustração · Perda de tempo | SIGAA não tem fila centralizada de aprovações — cada relatório precisa ser encontrado manualmente (E4) | Dashboard com fila de relatórios pendentes de aprovação, ordenados por prazo (US11) | SIGAA → Dashboard UFCA Connect |
| **3. Leitura do relatório** | Abre o PDF do relatório em aba separada enquanto tenta lembrar o contexto do bolsista | "Quantas horas ela deveria ter cumprido? Qual era o escopo do mês?" | Concentração · Incerteza | Sem visão do histórico integrado: horas anteriores, tarefas concluídas e pendências não aparecem junto ao relatório (E4) | Painel de aprovação exibe relatório + histórico de tarefas e horas do período, lado a lado (US11) | PDF externo → UFCA Connect |
| **4. Verificação de horas** | Compara horas declaradas com o que lembra das reuniões | "Ela disse que fez 40 horas, mas o período foi curto por causa do feriado..." | Dúvida · Cuidado | Sem registro formal das atividades semanais; orientador depende da memória ou de anotações pessoais (E4: "delega a estudante líder informal") | Linha do tempo de tarefas concluídas vinculadas ao período do relatório (US09) | Memória / Anotações → UFCA Connect |
| **5. Decisão: aprovar ou devolver** | Decide devolver porque a descrição de uma tarefa está incompleta | "Preciso explicar o que está errado sem ser genérico..." | Responsabilidade · Cuidado | Devolução feita via WhatsApp sem registro formal; bolsista pode não entender exatamente o que corrigir (E4, E2) | Formulário de devolução com campo de observação obrigatório vinculado à tarefa específica (US11, US38) | WhatsApp → UFCA Connect |
| **6. Registro da devolução** | Seleciona a tarefa, escreve a observação e clica em "Devolver" | "Assim fica registrado e ela sabe exatamente o que corrigir." | Organização · Alívio | Sem rastreabilidade: se o bolsista perguntar o motivo da devolução semanas depois, não há histórico (E2, E4) | Histórico de devoluções visível para ambos os lados com timestamp e texto da observação (US38) | UFCA Connect |
| **7. Aguarda correção** | Verifica no WhatsApp se a Sakura já corrigiu | "Ela já reenviou? Não tenho como saber pelo sistema..." | Impaciência · Sobrecarga | Sem notificação de reenvio — orientador precisa perguntar ou ficar verificando (E4) | Notificação automática quando o relatório é reenviado após correção (US11) | WhatsApp → UFCA Connect |
| **8. Aprovação final** | Lê a correção, aprova com um clique | "Perfeito. Pode fechar o ciclo." | Satisfação · Eficiência | Aprovação registrada mas bolsista não sabe imediatamente; PDF gerado manualmente em outra ferramenta (E4) | Aprovação gera PDF automaticamente e notifica a bolsista em até 5 minutos (US11, US12) | UFCA Connect |
| **9. Visão geral do painel** | Verifica se há outros relatórios pendentes dos demais orientandos | "Quem mais está com relatório pendente este mês?" | Controle · Gestão | Com 20+ orientandos, impossível rastrear quem enviou, quem está atrasado, sem planilha manual (E4) | Dashboard do orientador exibe todos os orientandos com badge de status: Enviado · Aprovado · Pendente · Atrasado (US13) | Planilha manual → Dashboard UFCA Connect |

---

### Curva Emocional

![Curva Emocional — Kakashi Hatake](../uploads/curva-emocional-kakashi.svg)

```
Alta  │                              ● (6)          ● (8–9)
      │     ● (1)         ● (5)
      │             ● (3–4)
      │ ● (inicial)
      │         ● (2)
Baixa └──────────────────────────────────────────────────────
       1     2     3     4     5     6     7     8     9
```

**Momentos críticos de intervenção:**
- **Etapa 1:** Notificação ativa substitui aviso informal por WhatsApp
- **Etapas 2–3:** Fila de aprovações e painel integrado eliminam busca manual no SIGAA
- **Etapas 5–6:** Canal formal com observação vinculada à tarefa substitui WhatsApp
- **Etapa 9:** Dashboard com status de todos os orientandos elimina planilha manual

**Momento da Verdade — Etapa 6:** primeiro registro formal de devolução com observação vinculada à tarefa específica. Se Kakashi ainda precisar do WhatsApp para comunicar a devolução, o canal formal não substitui o informal — e o UFCA Connect não resolve a dor raiz documentada em E4.

---

### Rastreabilidade de Oportunidades

| Etapa | Oportunidade | US |
|---|---|---|
| 1 | Notificação automática ao orientador ao receber relatório | US11 |
| 2 | Fila de aprovações no dashboard ordenada por prazo | US11 |
| 3 | Painel integrado: relatório + histórico de tarefas e horas | US11 |
| 4 | Linha do tempo de tarefas do período | US09 |
| 5–6 | Devolução formal com observação rastreável por tarefa | US11 · US38 |
| 7 | Notificação de reenvio após correção | US11 |
| 8 | Aprovação com geração automática de PDF e notificação | US11 · US12 |
| 9 | Dashboard com status de todos os orientandos | US13 |

---

---

## Visão Comparativa: Sakura × Kakashi

| Momento do ciclo | Ponto de dor de Sakura | Ponto de dor de Kakashi |
|---|---|---|
| Comunicação de prazo | Descobre pelo WhatsApp | Não é notificado pelo sistema |
| Localização do processo | SIGAA sem destaque | SIGAA sem fila de aprovações |
| Registro de atividades | Campo de horas esquecido | Sem visibilidade das atividades semanais |
| Devolução | Recebe por WhatsApp sem histórico | Envia por WhatsApp sem rastreabilidade |
| Confirmação final | Não sabe se foi aprovado | Não sabe se foi reenviado |
| **Causa raiz compartilhada** | **Ausência de feedback automático do sistema** | **Ausência de feedback automático do sistema** |
