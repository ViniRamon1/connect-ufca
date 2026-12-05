# Histórico de Versões

```mermaid
timeline
    title UFCA Connect — Linha do Tempo
    section Promessa 01
      10 Jun 2026 : v1.0.0 Concepção e contexto
                  : v1.1.0 Onion Model · Entrevistas · Benchmarking
                  : v1.2.0 Wiki completa
    section Promessa 02
      12 Jun 2026 : v1.3.0 Análise de entrevistas · HTA · Storytelling
      15 Jun 2026 : v1.4.0 User Stories (40) · BPMN · Rastreabilidade
                  : v1.5.0 Promessa 02 revisada · Gherkin completo
    section Promessa 03
      17 Jun 2026 : v1.6.0 Redução de escopo
                  : v1.7.0 Entrevista E4 · Personas PATHY 4.1
                  : v1.8.0 6 Personas + CHATY 2.0
      18 Jun 2026 : v1.9.0 Wiki reorganizada · US38–US40
    section Promessa 04
      28 Jul 2026 : v2.0.0 Protótipo Hi-Fi v1.1 (21 telas)
                  : Mapa de Jornada v2.2 · Service Blueprint
                  : UCDs · Wireflow · Matriz de Rastreabilidade
    section Promessa 05
      03 Ago 2026 : v2.1.0 Inspeção CAEQ+AH (18 problemas)
                  : Protótipo v1.2 (4 correções Sev. 3)
                  : Diagramas de Atividades · Registro de Inconsistências
    section Promessa 06
      12 Ago 2026 : v2.2.0 Roteiro de Teste · Resultados (SUS 91,25)
                  : v2.3.0 Protótipo v1.3 (6 correções Sev. 2)
                  : v2.4.0 Protótipo v1.4 (11 correções — backlog zerado)
                  : Wiki atualizada com rastreabilidade pós-teste
    section Marco 02
      15 Ago 2026 : v2.5.0 Relatório Técnico complementar (v3.0.0)
                  : Consolidação das Promessas 04–06 no relatório
                  : v2.6.0 Protótipo v1.5 — backlog de usabilidade zerado
      16 Ago 2026 : v2.7.0 Protótipo v1.6 — cobertura de requisitos 40/40 US
                  : v2.8.0 Revisão de consistência Marco 02 (Promessas 04–06)
                  : v2.9.0 Atas de Reunião consolidadas (13 reuniões)
                  : v2.10.0 Atas separadas em documento próprio do Marco 02
```

---

## v2.10.0 — Marco 02 · Atas Separadas em Documento Próprio
**Data:** 16/08/2026
**Autor:** Vinicius Ramon
**Tag:** a definir

### O que foi feito
A pedido do usuário, revertida a abordagem da v2.9.0 (documento único com as 13 reuniões). Passou-se a ter **dois documentos separados**, para facilitar a análise do professor em cada marco:

- **Marco 01** (Reuniões 01–09): `g11/docs/ES_IHC_TrabalhoPratico1_Equipe11_Atas.md` revertido ao estado original (commit `a9a73ea`), sem as Reuniões 10–13. O PDF já entregue em 27/06/2026 (`ES_ER_IHC_TrabalhoPratico1_Equipe11_Atas.pdf`) permanece válido e não foi tocado
- **Marco 02** (Reuniões 10–13): novo arquivo `g11/docs/ES_IHC_TrabalhoPratico1_Equipe11_Atas_Marco02.md`, com identificação do grupo, as 4 reuniões (já com as correções de nome e de divisão de responsabilidades da v2.9.0) e uma seção "Evolução do Trabalho no Marco 02" própria. Gerado como `entregaveis/ES_ER_IHC_TrabalhoPratico1_Equipe11_Atas_Marco02.pdf`/`.docx` (7 páginas)
- **`projeto/atas-reuniao.md`** (wiki) atualizado para refletir apenas o Marco 02, com link para o entregável correto
- **`pesquisa/relatorio-tecnico.md`** (Apêndice A e Apêndice C) atualizado para referenciar o documento de atas do Marco 02 separadamente, não mais "13 reuniões consolidadas"

---

## v2.9.0 — Marco 02 · Atas de Reunião Consolidadas (Reuniões 01–13)
**Data:** 16/08/2026
**Autor:** Vinicius Ramon
**Tag:** a definir

### O que foi feito
- **Atas do Marco 02 recebidas de Antônio Lô:** 4 novas atas (Reuniões 10–13), cobrindo o período de 11/07 a 14/08/2026, entregues como `UFCA_Connect_Ata_10.docx` a `_13.docx`
- **Consolidação em documento único:** as Reuniões 10–13 foram incorporadas ao documento único de atas (junto às Reuniões 01–09 do Marco 01), gerando o entregável `ES_ER_IHC_TrabalhoPratico1_Equipe11_Atas.pdf`/`.docx` (17 páginas, 13 reuniões) em `entregaveis/`
- **Adicionado à wiki:** nova página `projeto/atas-reuniao.md`, referenciada no sidebar em "Processo", com o conteúdo completo das 13 reuniões
- **Duas inconsistências encontradas e corrigidas**, conforme instrução de que a wiki/Changelog prevalece sobre a ata quando houver divergência (as atas foram escritas depois, retroativamente):
  - As 4 novas atas identificavam o integrante **Vinicius Ramon** como "**Vinicius Silva**" — corrigido nas 13 reuniões para manter consistência com a Seção 1 (Identificação do Grupo), o Changelog e o usuário GitLab @viniramon1
  - A Ata da Reunião 11 atribuía a **Inspeção de Usabilidade dos Protótipos** a Antônio Lô e a **Modelagem dos Diagramas de Atividades** a Vinicius Ramon — invertido em relação ao cabeçalho de `pesquisa/inspecao-usabilidade.md` (Vinicius Ramon) e `pesquisa/diagrama-atividades.md` (Antônio Lô) e ao Changelog v2.1.0. Corrigido na consolidação, com nota de conciliação explícita no documento
- **Arquivos originais preservados:** os 4 docx originais de Antônio Lô (sem alteração) foram copiados para `g11/docs/atas/` como `ES_IHC_TrabalhoPratico1_Equipe11_Ata_10.docx` a `_13.docx`, mantendo o padrão de nomenclatura das Atas 01–09; as correções foram aplicadas apenas no documento consolidado, não nos originais
- **`pesquisa/relatorio-tecnico.md`** (Apêndice C) atualizado: a nota que dizia "atas sendo consolidadas" foi substituída pela referência ao artefato completo, já entregue

---

## v2.8.0 — Marco 02 · Revisão de Consistência (Promessas 04–06)
**Data:** 16/08/2026
**Autor:** Vinicius Ramon
**Tag:** a definir

### O que foi feito
Auditoria pedida explicitamente pelo usuário: "Marco 2 são Promessas 4-6, veja se falta algo no relatório, tem que ser bastante consistente." Releitura integral do `pesquisa/relatorio-tecnico.md` (1200+ linhas) e checagem cruzada de todos os 27 arquivos de `pesquisa/*.md` contra o Apêndice A. Achados e correções:

- **`pesquisa/relatorio-tecnico.md` § 11.1:** corrigido "corrigido em quatro versões rastreáveis" para "seis versões rastreáveis (v1.1 → v1.6)"; parágrafo agora menciona os dois marcos de qualidade (backlog de usabilidade zerado + cobertura de requisitos 40/40) como conquistas distintas, não uma só
- **`pesquisa/relatorio-tecnico.md` § 10.5:** nota de escopo adicionada explicando por que a v1.6 não consta na tabela de backlog de usabilidade (eixo diferente — cobertura de requisitos, não usabilidade)
- **`pesquisa/relatorio-tecnico.md` § 8.7 e § 8.9:** diagramas de visão geral (`ucd-visao-geral.png`, `dfi-d1-visao-geral.png`) estavam prontos em `uploads/` mas não embutidos no relatório — apenas descritos em tabela. Adicionados como imagem, seguindo o mesmo padrão já usado nas Seções 6.1 e 6.4
- **`pesquisa/relatorio-tecnico.md` § Apêndice A:** `pesquisa/benchmarking.md` é um arquivo próprio, mas estava sendo citado apenas implicitamente junto de `analise-entrevistas.md`; agora tem linha própria
- **`projeto/declaracao-ia.md`:** desatualizada — só descrevia o uso de IA do Marco 01 (formatação e revisão textual). Adicionada seção "Atualização — Marco 02" listando com transparência o uso mais extenso desta fase: redação do relatório complementar a partir de artefatos já existentes, verificação cruzada entre documentos e implementação de código no protótipo (correções C02/C08, telas US06/US20/US37) — relevante para a exigência de transparência da especificação (Seção 7.1)
- **`pesquisa/relatorio-tecnico.md` § Apêndice A:** entrada da declaração de IA atualizada para refletir a revisão

### Verificação de completude
Confirmado que todos os artefatos das Promessas 04, 05 e 06 (conforme o histórico deste Changelog) têm representação no relatório técnico: Mapa de Jornada v2.2, Service Blueprint, Protótipo Hi-Fi v1.1, UCDs, Matriz de Rastreabilidade (software), Validação de Artefatos, Declaração de IA (P04); Inspeção CAEQ+AH, Protótipo v1.2, Diagramas de Atividades, Registro de Inconsistências (P05); Roteiro e Resultados de Teste de Usabilidade, Protótipo v1.3/v1.4 (P06). Nenhum artefato de `pesquisa/*.md` ficou de fora do Apêndice A.

---

## v2.7.0 — Marco 02 · Protótipo v1.6 · Cobertura de Requisitos Completa (40/40 US)
**Data:** 16/08/2026
**Autor:** Vinicius Ramon
**Tag:** a definir

### O que foi feito
- **Verificação da afirmação "todos os requisitos foram implementados no protótipo":** checagem direta do código-fonte (`/c/Users/vinic/Documents/g11/public/index.html`) contra as 40 User Stories mostrou que 3 não tinham implementação real, apesar de `matriz-rastreabilidade.md` e `validacao-artefatos.md` marcarem cobertura via referência a Casos de Uso, não a uma tela funcional verificada:
  - **US06** — botão "Relatório de dúvidas (IA)" no painel da secretaria disparava apenas um `toast()` vazio
  - **US20** e **US37** — nenhum conceito de "trilha" existia no modelo de dados de eventos; sem contador operacional nem painel estratégico
- **Protótipo Hi-Fi v1.6** — 2 telas novas implementadas e verificadas em navegador (sem erros de console):
  - **T17b — Relatório de Dúvidas Frequentes:** ranking de 5 temas com contagem, barra de proporção e fonte normativa citada (US06/UC07)
  - **T18b — Painel Estratégico do Evento:** contador operacional de check-ins por trilha (US20) + tabela de taxa de presença com alerta automático abaixo de 50% + exportação CSV real via `Blob`/`URL.createObjectURL` (US37); trilhas de exemplo adicionadas ao evento "Jornada Acadêmica UFCA 2026"
- **`pesquisa/prototipos.md`** atualizado: versão v1.3→v1.6, telas 21→23, cobertura 38/40→**40/40 US**; seções "Correções v1.5" e "Correções v1.6" adicionadas (v1.5 não tinha sido registrada neste arquivo antes)
- **`pesquisa/validacao-artefatos.md`** atualizado: linha de verificação cruzada corrigida para refletir a cobertura real do protótipo
- **`pesquisa/relatorio-tecnico.md`** atualizado: Seções 8.6, 9.6 e Apêndices A/C revisados — protótipo agora descrito como T1–T23, 40/40 US, v1.1→v1.6

---

## v2.6.0 — Marco 02 · Protótipo v1.5 · Backlog de Usabilidade Genuinamente Zerado
**Data:** 15/08/2026
**Autor:** Vinicius Ramon
**Tag:** a definir

### O que foi feito
- **Divergência da v2.5.0 resolvida:** a checagem cruzada feita ao atualizar o relatório técnico do Marco 02 encontrou que `registro-problemas-usabilidade.md` listava 2 itens abertos (C02 Sev. 2 + C08 Sev. 1) enquanto o Changelog da v2.4.0 resumia "backlog zerado" citando apenas C02. Verificação direta em `/c/Users/vinic/Documents/g11/public/index.html` (repositório do protótipo, distinto deste wiki) confirmou que **nenhum dos dois** estava de fato corrigido no código.
- **Protótipo Hi-Fi v1.5** — 2 correções aplicadas diretamente no protótipo (verificadas em navegador, sem erros de console):
  - **C02** — Dashboard do bolsista (T4/`renderBolsa`): cartão de prioridade isolado no topo com prazo e status do relatório em destaque + CTA; estatísticas secundárias reagrupadas; kanban rotulado explicitamente como "CONTEXTO SECUNDÁRIO"
  - **C08** — Noticiário (T7/`renderNoticias`): filtro por categoria (Todas/Edital/Notícia/Resultado) via chips; marcação automática de "lida" ao abrir um item; badge "NOVA" nos não lidos; contador no cabeçalho; ação "Marcar todas como lidas"
- **`pesquisa/registro-problemas-usabilidade.md`** atualizado: C02 e C08 movidos para nova seção "Corrigidos em v1.5"; tabela de Resumo Executivo ganhou as linhas v1.4 (2 abertos) e v1.5 (0 abertos)
- **`pesquisa/inspecao-usabilidade.md`** atualizado: tabela de Próximos Passos ganhou coluna "Status final" com todos os itens marcados ✅ (exceto a ampliação para 3–5 avaliadores, mantida como trabalho futuro)
- **`pesquisa/relatorio-tecnico.md`** atualizado: Seções 9.6, 10.5, 11.3 e 11.4 revisadas para refletir o backlog genuinamente zerado; a nota de divergência da v2.5.0 foi substituída pelo relato de como ela foi encontrada e resolvida
- Servidor de preview `ufca-connect-prototipo` adicionado a `.claude/launch.json` para permitir verificação visual do protótipo (repositório externo) direto do wiki

---

## v2.5.0 — Marco 02 · Relatório Técnico Complementar
**Data:** 15/08/2026
**Autor:** Vinicius Ramon
**Tag:** a definir

### O que foi feito
- **`pesquisa/relatorio-tecnico.md` atualizado de v2.0.0 (Marco 01) para v3.0.0 (Marco 02)**, consolidando todos os artefatos das Promessas 04, 05 e 06 que ainda não estavam refletidos no relatório:
  - **Seção 6** expandida: Mapa de Jornada com 2 personas (Sakura 8 etapas · Kakashi 9 etapas) + novo Service Blueprint (5 camadas · 8 etapas)
  - **Seção 8** ampliada: Regras de Negócio 21 → 27 (RNA07–09 + módulo RNAdm01–03) · nova matriz de rastreabilidade de software (6 artefatos) · novas subseções de Casos de Uso (UCD, 28 UCs), Diagrama de Atividades (F1–F4) e Diagrama de Fluxo de Interação (D1–D5)
  - **Seção 9** ampliada: nova 9.6 — Protótipo de Alta Fidelidade, documentando a evolução v1.1 → v1.4 (21 telas, GitLab Pages, mudança de paleta pós-teste)
  - **Nova Seção 10 — Validação e Avaliação de Usabilidade:** validação pré-protótipo (HE + Cognitive Walkthrough), inspeção CAEQ+AH pós-protótipo (18 problemas), registro de inconsistências (13), teste de usabilidade com 10 usuários (SUS 91,25) e ciclo completo de correções rastreadas
  - **Seção 11 (Conclusão)** revisada: síntese, contribuições e limitações atualizadas; trabalhos futuros substituídos pelos itens ainda pendentes (2ª rodada de teste, integração SIGAA, backlog v2)
  - **Referências** ampliadas com a bibliografia de usabilidade e modelagem UML (Bastien & Scapin, Nielsen, Wharton et al., Brooke, Sauro & Lewis, Bitner/Ostrom/Morgan, ISO 9241-11, OMG UML)
  - **Apêndices A, B e C** atualizados com todos os artefatos, instrumentos e divisão de trabalho das Promessas 04–06
- **Divergência sinalizada:** o relatório documenta explicitamente que 2 itens do backlog de usabilidade permanecem abertos (C02 e C08), não apenas 1 como resumido no Changelog da v2.4.0 — mantido para reconciliação pela equipe
- Atas do período do Marco 02 e slides da apresentação ficam para entrega em separado (Antônio Lô)

---

## v2.4.0 — Promessa 06 · Protótipo v1.4 · Backlog Zerado
**Data:** 12/08/2026
**Autores:** Vinicius Ramon · Antônio Lô
**Tag:** a definir

### O que foi feito
- **Protótipo Hi-Fi v1.4:** 11 correções Sev. 2 do backlog de inspeção CAEQ+AH — todas as inconsistências abertas resolvidas:
  - **C01** — legenda inline abaixo das barras de progresso (`< 50%` / `50–75%` / `> 75%` com amostras de cor)
  - **C05** — lista de orientandos ordenada por prioridade de revisão (Aguardando → Atrasado → Devolvido → Aprovado) com label
  - **C06** — dicionário `TIPS` (9 termos) + função `tipText()`; termos institucionais exibem tooltip `<abbr title="...">` inline
  - **C07** — modal de confirmação antes de mover card para "Concluído": nome da atividade + horas a registrar + desfazer
  - **H03** — spinner animado `⟳` por 1,4 s entre "Confirmar inscrição" e exibição do QR Code (`S.qrLoading`)
  - **H05** — horário "🔄 Atualizado às HH:MM · Sincronizado com o SIGAA" no dashboard do orientador
  - **H06** — hierarquia de botões corrigida: "Voltar e editar" virou link textual discreto; botão primário com `min-width:180px`
  - **H07** — campo `f:{t,u}` em 6 respostas do `BOT_RESPONSES`; fonte citada como "📄 [título]" abaixo da bolha
  - **H09** — `addEventListener('offline'/'online')` com toasts de conectividade
  - **H10** — botão "💬 Ajuda" nas páginas Atividades, Relatório e Eventos; aciona `askAssistente(q)` pré-preenchido
  - **T9-ORI** — formulário de criação de evento expandido (8 campos), validação com foco automático, persistência em `S.eventos`
- **`pesquisa/registro-problemas-usabilidade`** atualizado: todos os 11 itens movidos para "Corrigidos em v1.4"; backlog reduzido a 1 item (C02 — densidade dashboard)
- **`pesquisa/prototipos`** atualizado: seção "Correções v1.4" adicionada
- **`pesquisa/resultados-teste-usabilidade`** atualizado: T9-ORI marcado como corrigido

---

## v2.3.0 — Promessa 06 · Protótipo v1.3 · Rastreabilidade Pós-Teste
**Data:** 12/08/2026
**Autores:** Vinicius Ramon · Antônio Lô
**Tag:** `promessa-06`

### O que foi feito
- **Protótipo Hi-Fi v1.3:** 6 correções Sev. 2 aplicadas a partir dos achados do teste de usabilidade — navbar com rótulos (H01), contador de caracteres (C04), handle e dica no Kanban (T3-KB), campo tipo de participação em eventos (T6-GAP), banner de confirmação de envio de relatório (C05b), paleta UFCA completa + login institucional (PAL) — publicado em [`https://g11-283740.gitlab.io/`](https://g11-283740.gitlab.io/)
- **Dark mode desativado:** sistema agora sempre renderiza no modo claro institucional (creme/marrom/branco), independente da configuração do SO
- **`pesquisa/registro-problemas-usabilidade`** atualizado: novos achados do P06 adicionados e marcados como corrigidos, tabela resumo atualizada (14 → 13 abertos), novo item T9-ORI adicionado ao backlog
- **`pesquisa/prototipos`** atualizado: versão corrigida para v1.3, seção "Correções v1.3" adicionada com 6 itens
- **`pesquisa/resultados-teste-usabilidade`** atualizado: coluna "Status" adicionada à tabela de pontos de melhoria com rastreabilidade para v1.3

---

## v2.2.0 — Promessa 06 · Teste de Usabilidade · Resultados
**Data:** 12/08/2026
**Autores:** Antônio Lô · Vinicius Ramon
**Tag:** `promessa-06`

### O que foi feito
- **Roteiro de Teste de Usabilidade:** conversão completa do docx (127 parágrafos, 15 tabelas) para markdown — 11 seções, 10 tarefas, protocolo de moderação, SUS, TCLE — `pesquisa/roteiro-teste-usabilidade`
- **Resultados do Teste de Usabilidade:** compilação do xlsx — 10 participantes, 3 perfis, SEQ por tarefa, escores SUS individuais, entrevistas qualitativas, análise — `pesquisa/resultados-teste-usabilidade`
- **SUS médio:** 91,25 (Excelente — Grade A, Sauro & Lewis)
- **Problema de efetividade:** T3 (Kanban) — 100% bolsistas com ajuda, SEQ 6
- **Sidebar** atualizado com os dois novos documentos

---

## v2.1.0 — Promessa 05 · Inspeção de Usabilidade · Protótipo v1.2
**Data:** 03/08/2026
**Autor:** Vinicius Ramon
**Tag:** `promessa-05`

### O que foi feito
- **Inspeção de Usabilidade (CAEQ + AH):** 18 problemas identificados no protótipo hi-fi v1.1 — 4 Sev. 3 · 13 Sev. 2 · 1 Sev. 1 — `pesquisa/inspecao-usabilidade`
- **Registro de Inconsistências:** 13 inconsistências documentadas entre artefatos (I01–I13) com correção aplicada e rastreabilidade de versão — `pesquisa/registro-inconsistencias`
- **Registro de Problemas de Usabilidade:** todos os 18 problemas com evidência de código dos 4 corrigidos em v1.2 — `pesquisa/registro-problemas-usabilidade`
- **Protótipo Hi-Fi v1.2:** 4 correções Sev. 3 aplicadas — validação de horas (C03), badge de pendentes com tooltip (H02), destaque de campo na tela de correção (H04), busca na lista de orientandos (H08) — `uploads/ufca-connect-prototipo-v1.2.html`
- **Rastreabilidade:** linha "Telas no hi-fi" adicionada à seção de decisões de design de cada fluxo em `pesquisa/prototipos`

---

## v2.0.0 — Promessa 04 · Protótipo Hi-Fi · Mapa de Jornada v2.2 · Service Blueprint
**Data:** 28/07/2026
**Autores:** Vinicius Ramon · Antônio Lô
**Tag:** `promessa-04`

### O que foi feito
- **Mapa de Jornada v2.2:** dois mapas completos (Sakura 8 etapas · Kakashi 9 etapas) com curva emocional, rastreabilidade US e diagrama SVG — `pesquisa/jornada-usuario`
- **Service Blueprint v1.0:** 8 etapas · 5 camadas · 3 linhas estruturais · diagrama SVG — `pesquisa/service-blueprint`
- **Protótipo Hi-Fi v1.1:** SPA HTML + JS com 21 telas, 4 fluxos interativos, design system com tokens CSS, publicado em `https://g11-283740.gitlab.io/` — `pesquisa/prototipos`
- **Validação e Verificação:** HE individual pré-prototipagem (10 problemas) + Cognitive Walkthrough dos Fluxos 1 e 2 (6 problemas) — `pesquisa/validacao-artefatos`
- **Artefatos de Antônio Lô:** UC26–UC28 (Administrador Geral) · RNA07–RNA09 · Diagramas de Fluxo de Interação D1–D5 · Wireflow integrado ao wiki
- **Declaração de IA:** formalizada em `projeto/declaracao-ia`

---

## v1.9.0 — Reorganização da Wiki · US38–US40 · Rastreabilidade Completa
**Data:** 18/06/2026  
**Autores:** Vinicius Ramon · Antônio Lô  
**Tag:** `wiki-reorganizacao-us40`

### O que foi feito
- **Reorganização de arquivos:** todos os arquivos da raiz movidos para pastas `projeto/`, `modulos/` e `pesquisa/` com nomes limpos (sem acentos ou caracteres especiais)
- **Sidebar e home atualizados:** todos os links corrigidos com os novos caminhos de pasta
- **US38–US40 criadas:** canal de mensagens orientador–bolsista (US38), validação de horas antes do envio (US39), prorrogação de relatório expirado (US40) — com Gherkin completo e matriz atualizada
- **Rastreabilidade corrigida:** atores das US alinhados às personas corretas em todos os artefatos; periodicidade mensal corrigida no E3; padrões E2 do informe UFCA atualizados
- **HTA e Storytelling:** visual atualizado com árvores ASCII, storyboard em cards e tabela de rastreabilidade HTA × personas
- **Personas:** revisão de linguagem em todos os CHATYs; 6 fichas completas com US corrigidas

---

## v1.8.0 — Personas PATHY 4.1 + CHATY 2.0
**Data:** 17/06/2026  
**Autores:** Vinicius Ramon · Antônio Lô  
**Tag:** `personas-pathy-chaty`

### O que foi feito
- **Arquivo criado:** `pesquisa/personas-empatia.md` — entregável da Promessa 03 Etapa 1
- **PATHY 4.1 (Ferreira et al.):** modelo aplicado às 4 entrevistas no formato de texto corrido com seções QUEM · CONTEXTO · EXPERIÊNCIAS PRÉVIAS/PREFERÊNCIAS · PROBLEMAS/NECESSIDADES/DESEJOS · SOLUÇÕES EXISTENTES (Q1–Q4, C1, E1–E7, P1–P2, S1–S3)
- **CHATY 2.0:** adicionado para todas as 6 personas — cobre Sobre a Persona, Perfil e Contexto, Soluções e Oportunidades, Interação com o Chatbot, Expectativas de Respostas, Comportamento Emocional e Design da Conversa
- **2 novas personas por papel no sistema:** Shizune (Secretária de Atendimento — US05, US06, US26–US28) e Tenten (Organizadora de Eventos — US16–US19, US34–US37)
- **Identidade das personas:** personagens de Naruto — Naruto Uzumaki (calouro E1), Sakura Haruno (bolsista E2), Iruka Umino (servidor PROCULT E3), Kakashi Hatake (orientador extensão E4), Shizune (secretária), Tenten (org. eventos)
- **Mapa de empatia comparativo:** atualizado para 6 personas em duas tabelas (entrevistadas + por papel)
- **Navegação:** link `pesquisa/personas-empatia` adicionado em `home.md` e `_sidebar.md`

---

## v1.7.0 — Entrevista 4 (Professor Orientador Acadêmico)
**Data:** 17/06/2026  
**Autores:** Vinicius Ramon · Antônio Lô
**Tag:** `entrevista-4`

### O que foi feito
- **E4 adicionada:** Professor / Orientador Acadêmico — 3 projetos de extensão, 20+ orientandos voluntários, 1 bolsista FUNCAP
- Análise individual com separação survey (quantitativo) × entrevista qualitativa
- Padrões Recorrentes: coluna E4 adicionada; novo padrão "Sobrecarga do canal de notificação institucional (informe UFCA)"
- Validação Quantitativa: atualizada para 4 entrevistados (75% usam 3-4 ferramentas; 50% Altíssimo × 50% Moderado na IA; descoberta de editais sobe de 67% para 75%)
- Personas prioritárias: 4ª persona adicionada — "Professor orientador com muitos orientandos"
- Requisitos emergentes: novos itens derivados de E4 em Assistente, Vínculos e Noticiário
- **Matriz de rastreabilidade:** coluna E4 adicionada (37 US × 9 técnicas)
- **User Stories:** justificativas de US01, US02, US04, US10 e US21 atualizadas com referência a E4

---

## v1.6.0 — Redução de Escopo (Hub de Inovação removido)
**Data:** 17/06/2026  
**Autor:** Vinicius Ramon  
**Tag:** `escopo-reduzido`

### O que foi feito
- Equipe reduzida de 4 para 2 integrantes (Antônio Lô · Vinicius Ramon) — Hub de Inovação excluído do produto
- **User Stories:** US38–US42 removidas; total passa de 42 para **37 histórias**; seções 6.4 (Hub) excluída, 6.5 e 6.6 renumeradas para 6.4 e 6.5
- **BPMN:** Processos 5 (Candidatura à Incubação) e 6 (Agendamento de Mentoria) removidos; produto fica com 4 processos
- **Matriz de rastreabilidade:** US38–US42 removidas; passa a 37 requisitos × 8 técnicas
- **Análise de entrevistas:** linha do Hub removida do benchmarking; seção de requisitos emergentes do Hub excluída
- **Navegação (home e sidebar):** link para Módulo Hub de Inovação removido
- **Módulos restantes:** Assistente com IA · Gestão de Projetos e Vínculos · Gestão de Eventos · Noticiário e Oportunidades

---

## v1.5.0 — Promessa 02 Revisada
**Data:** 15/06/2026  
**Autor:** Vinicius Ramon  
**Tag:** `promessa-02`

### O que foi feito
- Documento único da Promessa 02 consolidando todos os entregáveis (PDF + DOCX)
- BPMN: modelagem inicial dos 3 processos (relatório de atividades, assistente com IA, inscrição e certificação em evento)
- User Stories: partindo de 15 histórias iniciais, expandidas para **42 histórias** cobrindo todos os módulos
- Módulos completados: tutorial do assistente (US28), horas via assistente (US29), prazo de relatório (US30), dashboards do bolsista e do orientador (US31, US32), comentário em kanban (US33), trilhas de evento (US34), tipo de participante (US35), lista de espera (US36), painel do organizador (US37); Hub de Inovação (US38–US42, posteriormente removido em v1.6.0)
- Critérios de aceitação reescritos em **Gherkin estrito** para todas as 42 histórias, com dados concretos (tempos em segundos, caracteres mínimos, percentuais)
- Cenários alternativos e de erro modelados para cada história
- Classificação **MoSCoW com justificativa** adicionada (Must have: 22 · Should have: 16 · Could have: 4)
- BPMN expandido com 3 novos processos: Criação e Publicação de Evento, Candidatura à Incubação, Agendamento de Mentoria (últimos dois removidos em v1.6.0)
- Processos 1–3 revisados: caminhos de erro e saídas definidas em todos os fluxos
- Matriz de rastreabilidade atualizada: 42 requisitos × 8 técnicas
- Seção de requisitos emergentes reestruturada por módulo (16 requisitos com referência às user stories)
- Wiki atualizada: links quebrados corrigidos, histórico de versões e seção de atualização na home

---

## v1.3.0 — Promessa 02 (Entregáveis 1 e 2)
**Data:** 12/06/2026  
**Autor:** Vinicius Ramon e Antônio Lô
**Tag:** `promessa-02-parcial`

### O que foi feito
- Análise consolidada das 3 entrevistas (E1: Estudante, E2: Bolsista, E3: Servidor PROCULT)
- Padrões recorrentes identificados e validação quantitativa do conceito
- Síntese do benchmarking por funcionalidade com referências de mercado
- HTA — Rotina de Bolsas e Eventos Acadêmicos (com expansão dos nós folha)
- HTA — Assistente com IA e Hub de Inovação (com expansão dos nós folha)
- Storytelling e Storyboarding (9 quadros com narrativa João + Professor Carlos)
- Wiki atualizada com páginas `pesquisa/analise-entrevistas` e `pesquisa/hta-storytelling`

---

## v1.2.0 — Wiki e Documentação Técnica
**Data:** 11/06/2026  
**Autor:** Vinicius Ramon  
**Tag:** `wiki-v1.2`

### O que foi feito
- Criação da wiki completa do projeto no GitLab (13 páginas)
- Benchmarking reformulado por funcionalidade com referências de mercado (Intercom, Linear, Sympla, Certifier, etc.)
- Página de Arquitetura com diagramas ASCII de todos os módulos
- Página de Roles e Permissões com matriz de acesso detalhada
- Documentação técnica do Assistente com IA: arquitetura em camadas, domínios, ações por perfil
- Documentação do módulo de Gestão de Vínculos com fluxo de aprovação
- Perfis de usuário com template de persona para preenchimento pós-entrevista
- Roteiros específicos por perfil (bolsista, PRAE, professor, organizador, DTI, PROCULT)
- Declaração de uso de IA formalizada
- Roadmap com checklist do que falta produzir até 22/06

---

## v1.1.0 — Promessa 01
**Data:** 10/06/2026  
**Autor:** Vinicius Ramon  
**Tag:** `promessa-01`

### O que foi feito
- Identificação de stakeholders com Onion Model (4 camadas)
- Planejamento das 8 entrevistas com distribuição por integrante
- Roteiro de entrevista semiestruturado (30 min, 5 blocos)
- Benchmarking inicial comparando SIGAA, Google Forms, Trello e UFCA Connect
- Atas das reuniões 01 a 04 no padrão UFCA (Times New Roman, narrativa formal)
- Documento da Promessa 01 em PDF e DOCX seguindo nomenclatura da disciplina

### Artefatos entregues
- `ES_IHC_TrabalhoPratico1_Equipe11_Promessa01.pdf`
- `ES_IHC_TrabalhoPratico1_Equipe11_Promessa01.docx`
- `Ata_Reuniao_01.docx` até `Ata_Reuniao_04.docx`
- `Declaracao_Uso_IA.pdf`

---

## v1.0.0 — Concepção e Contexto
**Data:** 01/06/2026  
**Autor:** Vinicius Ramon  
**Tag:** `v1.0`

### O que foi feito
- Concepção do UFCA Connect como solução para fragmentação da vida acadêmica na UFCA
- Definição dos 4 módulos: Assistente com IA, Gestão de Vínculos, Gestão de Eventos, Hub de Inovação
- Pesquisa dos fluxos institucionais da UFCA (PRAE, PRPI, PROEX, PROCULT, PROGRAD)
- Documento de Contexto Geral do Projeto (especificação inicial)
- Pitch deck de 7 slides (identidade visual azul/verde)
- Roteiro de pitch de 5 minutos com blocos cronometrados
- README do projeto
- Reuniões 01 a 04 realizadas (formação, benchmarking, proposta de valor, ensaio)

### Decisões de produto tomadas
- Relatório de atividades com envio retroativo (não timesheet de ponto)
- Notificações por e-mail separadas do assistente
- Secretário por setor (não admin único sobrecarregado)
- Escopo do TPI: Assistente + Noticiário (demais módulos como visão de produto)
