# Mapa de Jornada — Sakura Haruno (Bolsista PROCULT)

> Promessa 03 — Entregável (v1.9.0)
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026
> Persona: Sakura Haruno · Cenário: Entrega do relatório mensal de atividades

---

## Contexto

Sakura Haruno é bolsista PROCULT (Engenharia de Software) com vínculo PIBIC-AF ativo. O cenário cobre o ciclo completo de um relatório mensal: da lembrança do prazo até a aprovação pelo orientador. Todos os pontos de dor estão rastreados à entrevista E2 e às User Stories especificadas.

---

## Jornada

| Etapa | Ação | Pensamento | Emoção | Ponto de dor | Oportunidade | Canal |
|---|---|---|---|---|---|---|
| **1. Lembrança do prazo** | Vê no WhatsApp mensagem da orientadora perguntando se o relatório foi enviado | "Vence hoje? Achei que era amanhã..." | Ansiedade · Surpresa | Prazo comunicado informalmente por WhatsApp sem registro (E2: "comunicação sem histórico") | Alerta automático 3 dias antes com prazo exato e link direto (US30) | WhatsApp → UFCA Connect |
| **2. Consulta do prazo** | Abre o SIGAA para confirmar a data exata | "Onde está essa informação no SIGAA mesmo?" | Frustração · Perda de tempo | Interface do SIGAA não exibe prazo em destaque; navegação por menus (E2, E4) | Dashboard exibe data do próximo relatório no topo com badge de dias restantes (US31) | SIGAA → Dashboard UFCA Connect |
| **3. Lançamento de atividades atrasadas** | Tenta lançar atividades de dias anteriores | "Espero que aceite data retroativa..." | Insegurança | SIGAA não aceita datas retroativas claramente ou bloqueia sem mensagem adequada (E2) | Seletor de data com retroatividade total dentro do período do vínculo (US07) | SIGAA → Formulário UFCA Connect |
| **4. Preenchimento do relatório** | Preenche horas, categorias e descrições | "Não esqueci nenhum campo?" | Concentração · Risco de erro | Campo de horas esquecido com frequência; sem validação antes do envio (E4: "campo frequentemente esquecido no SIGAA") | Validação obrigatória: envio bloqueado se horas = 0, com campo destacado (US39) | Formulário UFCA Connect |
| **5. Envio do relatório** | Clica em "Enviar relatório" | "Confirmei tudo? Não quero que seja devolvido de novo." | Alívio antecipado · Medo de erro | Relatório já foi devolvido por erros de preenchimento anteriores (E2, E4) | Tela de confirmação com resumo de horas, categorias e prazo antes do envio final | UFCA Connect |
| **6. Aguarda resposta** | Verifica o WhatsApp esperando retorno da orientadora | "Será que ela aprovou? Não tenho como saber pelo sistema..." | Incerteza · Ansiedade | Aprovação ou devolução comunicada informalmente sem histórico rastreável (E2) | Notificação por e-mail em até 5 min após aprovação ou devolução, com texto da observação (US08) | WhatsApp → E-mail + UFCA Connect |
| **7. Relatório devolvido** | Recebe no WhatsApp "Precisa corrigir a descrição da tarefa X" | "Preciso corrigir agora para não perder o prazo de correção..." | Frustração · Urgência | Observação sem histórico formal; sem link direto para o item a corrigir (E2) | Canal formal com histórico + e-mail com link direto ao relatório e texto da observação (US08, US38) | WhatsApp → UFCA Connect |
| **8. Correção e reenvio** | Corrige a descrição e reenvia | "Agora vai." | Alívio parcial | Processo de reenvio sem confirmação explícita de recebimento | Confirmação de que o relatório foi reenviado e está na fila de aprovação | UFCA Connect |
| **9. Aprovação** | Recebe confirmação de aprovação | "Finalmente, posso confirmar o pagamento." | Alívio · Satisfação | Sem notificação automática — precisava perguntar à orientadora | Notificação automática de aprovação com status atualizado no dashboard (US08) | E-mail + Dashboard UFCA Connect |
| **10. Confirmação do pagamento** | Verifica se a bolsa será creditada sem pendências | "Espero que não apareça nenhuma pendência agora..." | Incerteza residual | Pendências podem aparecer após a aprovação do relatório sem aviso antecipado (E2: "pendências que ocorrem porque eles não registram no sistema") | Status de pagamento visível no dashboard: "Sem pendências" ou "Pendência: [descrição]" (US31) | UFCA Connect |

---

## Curva Emocional

```
Alta  │                                                        ● (9)
      │                               ● (5)          ● (8)
      │     ● (3)           ● (4)
      │ ● (1–2)
      │                 ● (6–7)
Baixa └──────────────────────────────────────────────────────
       1     2     3     4     5     6     7     8     9    10
```

**Momentos críticos de intervenção:**
- **Etapas 1–2:** Alerta proativo substitui descoberta reativa do prazo
- **Etapa 3:** Retroatividade clara elimina bloqueio do lançamento
- **Etapas 6–7:** Canal formal substitui WhatsApp como meio de comunicação oficial
- **Etapa 10:** Status de pagamento elimina incerteza residual pós-aprovação

---

## Rastreabilidade de Oportunidades

| Etapa | Oportunidade | US |
|---|---|---|
| 1 | Alerta automático 3 dias antes do prazo | US30 |
| 2 | Dashboard com prazo em destaque | US31 |
| 3 | Formulário com retroatividade validada | US07 |
| 4 | Validação obrigatória de horas | US39 |
| 5 | Tela de confirmação pré-envio | US31 |
| 6 | Notificação automática de aprovação/devolução | US08 |
| 7 | Canal formal com histórico rastreável | US38 |
| 10 | Status de pagamento no dashboard | US31 |
