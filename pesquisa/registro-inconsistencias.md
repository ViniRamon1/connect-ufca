# Registro de Inconsistências e Correções Realizadas — UFCA Connect

> Promessa 05 — Entregável (v1.0.0)
> Equipe 11 · Vinicius Ramon · IHC · UFCA · 2026
> Artefatos cobertos: Protótipo Hi-Fi · Mapa de Jornada · Service Blueprint · User Stories · Validação

---

## Metodologia

Verificação cruzada realizada em três níveis:
1. **Interna por artefato** — consistência dentro de cada documento (nomenclatura, IDs, rastreabilidade)
2. **Entre artefatos** — coerência entre documentos interdependentes (US × UC × Protótipo × Blueprint)
3. **Protótipo × Documentação** — o protótipo implementa o que foi especificado?

Formato de registro:

| Campo | Descrição |
|---|---|
| **Inconsistência** | Descrição objetiva do que estava errado ou divergente |
| **Artefato impactado** | Documento ou tela afetada |
| **Correção aplicada** | O que foi feito para resolver |
| **Nova versão** | Versão gerada após a correção |

---

## Tabela de Inconsistências

| ID | Inconsistência identificada | Artefato impactado | Correção aplicada | Nova versão |
|---|---|---|---|---|
| I01 | Cor `--muted` original (`#6B82A0`) não atingia o contraste mínimo WCAG 2.1 AA de 4,5:1 — valor medido: 3,9:1 | Protótipo v1.0 | Cor alterada para `#52698A` (contraste 5,6:1 ✅) | Protótipo v1.1 |
| I02 | `aria-label` ausente nos botões de ícone do navbar (🔔 e 👤) — violação de acessibilidade WCAG 2.1 SC 4.1.2 | Protótipo v1.0 | `aria-label="Notificações"` e `aria-label="Meu perfil"` adicionados | Protótipo v1.1 |
| I03 | HE-P05 (P04): Modal de confirmação antes de "Devolver" especificado na inspeção pré-prototipagem mas não implementado no hi-fi | Protótipo v1.1 | Campo de observação obrigatório implementado como mitigação parcial; confirmação modal permanece como pendência → C03/H06 na inspeção v1.2 | Protótipo v1.1 (parcial) |
| I04 | HE-P08 (P04): Filtro rápido por status no dashboard do orientador especificado mas não implementado; badges visuais foram criados como substituto | Protótipo v1.1 | Badges implementados como mitigação; campo de busca por texto ausente → novo problema H08 na inspeção v1.2 | Protótipo v1.1 (parcial) |
| I05 | HE-P09 (P04): Banner URGENTE para editais com prazo < 7 dias especificado mas implementado apenas como badge compacto sem destaque visual suficiente | Protótipo v1.1 / Fluxo 4 | Badge `b-urgent` adicionado; banner de destaque no topo do feed não implementado → aberto para v2 | Protótipo v1.1 (parcial) |
| I06 | Inspeção pré-prototipagem da P04 realizada com 1 avaliador — documento usava o rótulo "HE" (Avaliação Heurística formal) sem nota metodológica sobre limitação de cobertura | `pesquisa/validacao-artefatos.md` | Nota metodológica adicionada: "cobertura esperada ~35% com 1 avaliador; serve como guia de prioridades, não como HE formal" | validacao-artefatos.md v1.0.0 |
| I07 | US38 (canal de mensagens integrado) implementada no protótipo como "Canal de mensagens" mas sem referência na Etapa 6 do Service Blueprint | `pesquisa/service-blueprint.md` (Etapa 6) | Oportunidade da Etapa 6 atualizada com referência ao canal formal integrado ao sistema | service-blueprint.md v1.0.1 |
| I08 | Swim lanes das telas D3 (Inscrição em Evento) e D4b (Criação de Evento) pendentes no Wireflow de Antônio Lô — documentado em P04 mas sem prazo de correção | Wireflow D3, D4b | Inconsistência registrada; correção a cargo de Antônio Lô | Wireflow v2 (alvo: v2.2.0 / P06) |
| I09 | Protótipo hi-fi cobre 21 telas (T1–T21) mas `pesquisa/prototipos.md` descreve apenas os 4 fluxos sem mapear as telas individualmente; rastreabilidade incompleta | `pesquisa/prototipos.md` | Nota de rastreabilidade adicionada na seção de decisões de design de cada fluxo, correlacionando com telas do hi-fi | prototipos.md v1.9.0 |
| I10 | Mensagem de validação de horas no formulário de atividade: HE-P01 marcado ✅ na P04, mas a mensagem exibida era genérica ("Campo obrigatório") sem indicar o valor mínimo ou o motivo do bloqueio | Protótipo v1.1 — Fluxo 2 | Mensagem específica implementada: "Informe as horas trabalhadas — a atividade não pode ter 0 horas." + destaque no campo | Protótipo v1.2 |
| I11 | Badge numérico de relatórios pendentes no menu do orientador não tinha tooltip explicativo; orientador via "1" sem contexto sobre o que a notificação significava | Protótipo v1.1 — Sidebar orientador | Badge com `title="X pendente(s)"` adicionado em todos os badges numéricos do sidebar | Protótipo v1.2 |
| I12 | Tela de correção pós-devolução não destacava visualmente o campo de relato como o campo a editar; orientador's feedback aparecia desconectado do campo de texto | Protótipo v1.1 — Fluxo 2 | Textarea destacada com borda vermelha e box-shadow quando status é `devolvido`; feedback do orientador posicionado diretamente acima do campo | Protótipo v1.2 |
| I13 | Tela de gestão de orientandos (UC — Gerenciar Orientandos) sem campo de busca; com 20+ orientandos, a localização por rolagem é inviável | Protótipo v1.1 — Dashboard orientador | Campo de busca em tempo real adicionado acima da tabela de orientandos | Protótipo v1.2 |

---

## Distribuição por tipo de inconsistência

| Tipo | Quantidade | Exemplos |
|---|---|---|
| Acessibilidade (WCAG) | 2 | I01, I02 |
| Especificado mas não implementado no hi-fi | 3 | I03, I04, I05 |
| Documentação metodológica imprecisa | 1 | I06 |
| Divergência entre artefatos | 3 | I07, I08, I09 |
| Mensagem/feedback insuficiente no protótipo | 4 | I10, I11, I12, I13 |

---

## Status por versão

| Versão | Inconsistências corrigidas |
|---|---|
| v1.0 → v1.1 | I01, I02, I03 (parcial), I04 (parcial), I05 (parcial), I06, I07, I09 |
| v1.1 → v1.2 | I10, I11, I12, I13 |
| Pendente (Antônio Lô) | I08 |

---

## Rastreabilidade: Inconsistências × Inspeção de Usabilidade

| Inconsistência | Problema relacionado na inspeção | Sev. |
|---|---|:---:|
| I10 (horas sem mensagem clara) | C03 — CAEQ Gestão de erros | 3 |
| I11 (badge sem contexto) | H02 — AH Visibilidade do estado | 3 |
| I12 (campo de correção não destacado) | H04 — AH Reconhecimento | 3 |
| I13 (sem busca na lista de orientandos) | H08 — AH Flexibilidade | 3 |
| I01–I02 (WCAG) | — (corrigidos em v1.1, antes desta inspeção) | — |
