# Registro de Problemas de Usabilidade e Correções no Protótipo — UFCA Connect

> Marco 02 — Entregável (v1.2.0)
> Equipe 11 · Vinicius Ramon · Antônio Lô · IHC · UFCA · 2026
> Protótipo inspecionado: Hi-Fi v1.1 → v1.2 → v1.3 → v1.4 → v1.5
> Métodos aplicados: CAEQ (Bastien & Scapin, 1993) + Avaliação Heurística (Nielsen, 1994) + Teste de Usabilidade (P06)
> Última atualização: 15/08/2026 — correções v1.5 (revisão do relatório do Marco 02): backlog de usabilidade genuinamente zerado

---

## Objetivo

Este documento registra todos os problemas de usabilidade identificados na inspeção do protótipo hi-fi v1.1, indica quais foram corrigidos no protótipo v1.2, e fornece evidência de cada correção para rastreabilidade no processo de design.

---

## Escala de Severidade

| Nível | Descrição | Ação |
|:---:|---|---|
| 4 | Catastrófico — impede conclusão da tarefa | Corrigir antes de qualquer deploy |
| 3 | Maior — atrapalha significativamente; usuário pode desistir | Corrigir nesta versão |
| 2 | Menor — dificulta, mas usuário consegue prosseguir | Backlog prioritário |
| 1 | Cosmético — impacto mínimo | Backlog baixa prioridade |

---

## Tabela Completa de Problemas

### Severidade 3 — Corrigidos em v1.2

| ID | Método | Critério/Heurística | Tela / Fluxo | Descrição do problema | Sev. | Status | Correção aplicada |
|---|---|---|---|---|:---:|:---:|---|
| C03 | CAEQ | C5 — Gestão de erros | Formulário de atividade — campo de horas | Validação bloqueia horas = 0 mas exibe mensagem genérica ("Campo obrigatório") sem indicar o valor mínimo esperado. O campo também aceitava valor 0 silenciosamente via `\|\|4` no código (fallback para 4h sem feedback). | 3 | ✅ v1.2 | Mensagem específica: "Informe as horas trabalhadas — a atividade não pode ter 0 horas." com foco automático no campo. Substituído `\|\|4` por validação explícita com `toast()`. |
| H02 | AH | H1 — Visibilidade do estado | Menu lateral — orientador | Badge numérico de relatórios pendentes não tinha tooltip; orientador via "1" sem contexto de que significava relatórios aguardando revisão. | 3 | ✅ v1.2 | Badge com atributo `title` dinâmico: "X relatório(s) aguardando revisão". Implementado via parâmetro `badgeTitle` na função `item()`. |
| H04 | AH | H6 — Reconhecimento | Tela de correção — bolsista | Campo de relato não estava visualmente destacado quando relatório era devolvido; feedback do orientador aparecia desconectado do campo a editar, exigindo memorização de onde estava o problema. | 3 | ✅ v1.2 | Textarea destacada com borda vermelha (`var(--danger)`) e box-shadow quando `st==='devolvido'`. Auto-scroll ao card de feedback via `scrollIntoView`. Texto do título do card atualizado: "Relatório devolvido — corrija o campo abaixo". |
| H08 | AH | H7 — Flexibilidade e eficiência | Tela de orientador — lista de orientandos | Tela UC26 sem campo de busca; com mais de 3 orientandos, localização por rolagem inviável. Orientador com 10+ orientandos precisaria rolar manualmente para encontrar um por nome. | 3 | ✅ v1.2 | Campo de busca em tempo real adicionado acima da tabela. Função `filterOrientandos()` filtra linhas por nome e projeto com `display:none` nas não-correspondentes. |

---

### Severidade 2 — Corrigidos em v1.3 (pós-inspeção + teste de usabilidade P06)

| ID | Origem | Critério/Heurística | Tela / Fluxo | Descrição do problema | Sev. | Status | Correção aplicada |
|---|---|---|---|---|:---:|:---:|---|
| H01 | AH (inspeção) | H4 — Consistência | Navbar global | Ícones 🔔 e 👤 sem rótulo de texto — inconsistência com demais itens do navbar que têm rótulo. | 2 | ✅ v1.3 | Span `.nav-btn-lbl` adicionado abaixo de cada ícone da navbar; exibe "Notif." e "Perfil" em 10px. |
| C04 | CAEQ (inspeção) | C3 — Controle explícito | Devolução — campo de observação | Campo exige mínimo 20 caracteres mas não exibe contador; orientador não sabe quantos faltam para liberar o botão. | 2 | ✅ v1.3 | Contador dinâmico com feedback visual: "X / 20 mínimo" em vermelho abaixo do limite; "✓ X caracteres" em verde quando atingido. |
| T3-KB | Teste P06 (T3) | H3 — Controle e liberdade | Kanban — arrastar cards | Drag-and-drop não descoberto espontaneamente por 100% dos bolsistas (SEQ 6). Nenhum affordance visual indicava que os cards eram arrastáveis. | 2 | ✅ v1.3 | Handle ⠿ adicionado em cada card com `cursor:grab`; dica "Arraste para mover" exibida no topo de cada coluna; atributo `title="Arraste para mover entre colunas"` no card. |
| T6-GAP | Teste P06 (Gap) | C1 — Condução | Formulário de evento — tipo de participação | Campo "tipo de participação" (presencial / online / ouvinte) ausente no formulário de inscrição em evento, identificado como ausência de funcionalidade no roteiro de teste. | 2 | ✅ v1.3 | Select com três opções adicionado ao formulário: Presencial · Online — transmissão ao vivo · Ouvinte (sem emissão de certificado). |
| C05b | Teste P06 / CAEQ C1 | C1 — Condução | Pós-envio de relatório — bolsista | Após "Enviar relatório", sistema redirecionava ao dashboard sem exibir banner de confirmação; bolsista não sabia se o envio havia sido registrado. | 2 | ✅ v1.3 | Banner de sucesso exibido na própria tela de relatório após envio: "✓ Relatório enviado ao orientador" com prazo de revisão. Redirecionamento corrigido: `navigate('relatorio')` em vez de `navigate('dashboard')`. |
| PAL | Teste P06 (qualitativo) | — | Global — identidade visual | 3/10 participantes mencionaram espontaneamente que a paleta de cores não estava alinhada com a identidade da UFCA (azul/cinza genérico). | 2 | ✅ v1.3 | Paleta completa trocada para tons quentes UFCA: marrom escuro `#4A2415`, laranja `#B55810`, creme `#F5EDE0`. Dark mode automático desativado; modo claro fixo com `color-scheme:light`. Login redesenhado com cabeçalho institucional. |

---

### Severidade 2 — Corrigidos em v1.4

| ID | Método | Critério/Heurística | Tela / Fluxo | Descrição | Sev. | Status | Correção aplicada |
|---|---|---|---|---|:---:|:---:|---|
| C01 | CAEQ | C1 — Condução | Dashboard — barras de progresso | Barras coloridas sem legenda — usuário novato não sabe o que vermelho/laranja/verde significam. | 2 | ✅ v1.4 | Legenda inline abaixo da barra: `< 50%` / `50–75%` / `> 75%` com amostras de cor; atributo `title` com percentual exato. |
| C05 | CAEQ | C1 — Condução | Pós-aprovação — orientador | Após "Aprovar", lista de orientandos não priorizava os que ainda precisavam de revisão. | 2 | ✅ v1.4 | Lista ordenada por prioridade: Aguardando → Em atraso → Devolvido → Aprovado. Label "Ordenado por prioridade de revisão" adicionado. |
| C06 | CAEQ | C7 — Significado dos códigos | Global — terminologia | Termos institucionais (PROCULT, PIBIC-AF, RNA, PRPI, SIGAA) sem glossário ou tooltip. | 2 | ✅ v1.4 | Dicionário `TIPS` + função `tipText()` global; termos envolvidos em `<abbr class="tip" title="...">` no sidebar, tela de confirmação e perfil. |
| C07 | CAEQ | C5 — Gestão de erros | Kanban — coluna "Concluído" | Mover card para "Concluído" não solicitava confirmação nem oferecia desfazer. | 2 | ✅ v1.4 | Modal de confirmação: nome da atividade + horas a registrar + aviso de que pode desfazer. `commitDrop()` executa apenas após confirmação. |
| H03 | AH | H1 — Visibilidade | Fluxo de inscrição em evento | Sem indicador de carregamento entre "Confirmar inscrição" e exibição do QR Code. | 2 | ✅ v1.4 | Estado `S.qrLoading=true` exibe spinner ⟳ animado por 1,4 s antes de renderizar o QR. |
| H05 | AH | H1 — Visibilidade | Dashboard orientador | Sem indicação de "última sincronização"; orientador não sabia se dados estavam atualizados. | 2 | ✅ v1.4 | Horário "🔄 Atualizado às HH:MM · Sincronizado com o SIGAA" exibido no canto superior direito da página. |
| H06 | AH | H3 — Controle e liberdade | Confirmação de envio | "Voltar e editar" era botão `btn-s` competindo visualmente com botão primário. | 2 | ✅ v1.4 | Trocado para link textual discreto em `var(--muted)`; botão primário ganhou `min-width:180px` para dominância clara. |
| H07 | AH | H2 — Correspondência | Assistente — card de resposta | Respostas do bot sem referência à fonte normativa. | 2 | ✅ v1.4 | Campo `f:{t,u}` adicionado a 6 das 10 respostas em `BOT_RESPONSES`; exibido como "📄 [título da fonte]" abaixo de cada resposta. |
| H09 | AH | H9 — Recuperação de erros | Global — conectividade | Nenhum estado de erro de rede; tela ficava em branco silenciosamente. | 2 | ✅ v1.4 | `window.addEventListener('offline', ...)` e `'online'` — toasts informativos quando conexão cai ou retorna. |
| H10 | AH | H10 — Ajuda | Global — ajuda contextual | Nenhuma tela oferecia ajuda contextual sem sair do fluxo. | 2 | ✅ v1.4 | Botão "💬 Ajuda" adicionado ao cabeçalho das páginas Atividades, Relatório e Eventos; aciona `askAssistente(q)` que pré-preenche e envia a pergunta ao Assistente IA. |
| T9-ORI | Teste P06 (T9) | C1 — Condução | Criação de evento — Organizador | Formulário de criação sem orientação, sem validação e sem persistência (toast vazio). | 2 | ✅ v1.4 | Formulário expandido: 8 campos (nome*, data*, hora, vagas*, modalidade, local*, categoria, certificado, descrição); validação com foco no campo; `criarEvento()` persiste em `S.eventos` e navega para "Meus Eventos". |

---

### Severidade 2 e 1 — Corrigidos em v1.5 (revisão do relatório do Marco 02)

> Estes dois itens permaneciam em aberto desde a inspeção CAEQ+AH original e foram sinalizados como divergência entre este documento (2 itens abertos) e o resumo do Changelog v2.4.0 ("backlog zerado", citando apenas C02) durante a atualização do relatório técnico para o Marco 02. A divergência foi resolvida corrigindo ambos os itens diretamente no protótipo, em vez de escolher qual registro estava certo.

| ID | Método | Critério/Heurística | Tela / Fluxo | Descrição do problema | Sev. | Status | Correção aplicada |
|---|---|---|---|---|:---:|:---:|---|
| C02 | CAEQ | C2 — Carga de trabalho | Dashboard do bolsista (T4) — densidade informacional | Kanban + barra de horas + badge de prazo + próximas atividades sem hierarquia visual clara; carga cognitiva elevada. | 2 | ✅ v1.5 | Cartão de prioridade isolado no topo da tela ("PRIORIDADE — PRAZO DO RELATÓRIO MENSAL") com prazo e status do relatório em destaque + CTA; estatísticas secundárias (horas, kanban, progresso) reagrupadas abaixo; rótulo explícito "CONTEXTO SECUNDÁRIO — REGISTRO DE ATIVIDADES" antes do Kanban. |
| C08 | CAEQ | C4 — Adaptabilidade | Feed de notícias (T7) | Feed idêntico para todos os perfis; sem marcação de lido ou filtro por categoria. | 1 | ✅ v1.5 | Filtro por categoria (Todas/Edital/Notícia/Resultado) com chips clicáveis; marcação automática de "lida" ao abrir o item (`marcarLida()`), com badge "NOVA" nos itens não lidos, contador "X não lida(s)" no cabeçalho e ação em lote "Marcar todas como lidas". |

---

## Evidência das 4 Correções — v1.1 → v1.2

### C03 — Mensagem de validação do campo de horas

**Antes (v1.1):**
```javascript
const h=parseInt(document.getElementById('act-h').value)||4;  // fallback silencioso para 4h
if(!t){alert('Informe a descrição.');return;}  // alert() nativo, sem foco no campo
```

**Depois (v1.2):**
```javascript
const hRaw=parseInt(document.getElementById('act-h').value);
if(!t){toast('Informe a descrição da atividade.','err');document.getElementById('act-t').focus();return;}
if(!hRaw||hRaw<=0){toast('Informe as horas trabalhadas — a atividade não pode ter 0 horas.','err');document.getElementById('act-h').focus();return;}
const h=hRaw;
```
> Impacto: mensagem específica → usuário entende o que preencher; `focus()` elimina a necessidade de rolar para encontrar o campo.

---

### H02 — Badge descritivo no menu do orientador

**Antes (v1.1):**
```javascript
const item = (icon,lbl,route,badge='')=>
  `...${badge?`<span class="sb-badge">${badge}</span>`:''}...`;

h+=item('👥','Orientandos','orientador', S.orientandos.filter(o=>o.st==='aguardando').length||'');
// badge exibia "1" sem contexto
```

**Depois (v1.2):**
```javascript
const item = (icon,lbl,route,badge='',badgeTitle='')=>
  `...${badge?`<span class="sb-badge"${badgeTitle?` title="${badgeTitle}"`:''}>${badge}</span>`:''}...`;

const pendOrientandos=S.orientandos.filter(o=>o.st==='aguardando').length;
h+=item('👥','Orientandos','orientador',pendOrientandos||'',pendOrientandos?pendOrientandos+' relatório(s) aguardando revisão':'');
// badge exibe "1" + tooltip "1 relatório(s) aguardando revisão" no hover
```
> Impacto: orientador entende o contexto da notificação sem clicar no item para descobrir o que está pendente.

---

### H04 — Destaque do campo na tela de correção

**Antes (v1.1):**
```javascript
// renderRelatorio() — card de feedback sem id, sem vínculo visual com o textarea
${st==='devolvido'?`<div class="card mb16" style="border-left:4px solid var(--danger);">
  <div>⚠ Relatório devolvido para correção</div>
  <p>${b.relFeedback||'Verifique os comentários do orientador e reenvie.'}</p>
</div>`:''}

// textarea sem estilo de destaque
<textarea class="fi" id="rel-ta" rows="6" ...>${S.relatorioTexto}</textarea>
```

**Depois (v1.2):**
```javascript
// card com id para scroll target
${st==='devolvido'?`<div class="card mb16" style="border-left:4px solid var(--danger);" id="feedback-correcao">
  <div>⚠ Relatório devolvido para correção — corrija o campo abaixo</div>
  <p>${b.relFeedback||'Verifique os comentários do orientador e reenvie.'}</p>
</div>`:''}

// textarea com borda e shadow vermelho quando devolvido
<textarea ... style="${st==='devolvido'?'border-color:var(--danger);box-shadow:0 0 0 3px rgba(160,24,24,.12);':''}"></textarea>

// afterRender() — auto-scroll ao abrir a tela
if(S.bolsa.relStatus==='devolvido'){
  setTimeout(()=>{const fb=document.getElementById('feedback-correcao');if(fb)fb.scrollIntoView({behavior:'smooth',block:'start'});},150);
}
```
> Impacto: bolsista vê imediatamente qual campo corrigir sem memorizar o feedback do orientador.

---

### H08 — Busca na lista de orientandos

**Antes (v1.1):**
```javascript
function renderOrientador(){
  // ...
  return `...
    <div class="card">
      <div class="card-title">Lista de Orientandos</div>
      <table class="tbl">
        // sem busca
  ...`;
}
```

**Depois (v1.2):**
```javascript
function renderOrientador(){
  // ...
  return `...
    <div class="card">
      <div class="card-title">Lista de Orientandos</div>
      <div class="fg" style="margin-bottom:12px;">
        <input class="fi" id="orientandos-search" placeholder="Buscar orientando por nome ou projeto…" oninput="filterOrientandos(this.value)">
      </div>
      <table class="tbl" id="orientandos-tbl">
  ...`;
}

function filterOrientandos(q){
  const rows=document.querySelectorAll('#orientandos-tbl tbody tr');
  const t=q.toLowerCase();
  rows.forEach(r=>r.style.display=r.textContent.toLowerCase().includes(t)?'':'none');
}
```
> Impacto: orientador com 10+ orientandos localiza por nome ou projeto em tempo real sem rolagem.

---

## Resumo Executivo

| Versão | Problemas Sev. 3 | Problemas Sev. 2 | Problemas Sev. 1 | Total abertos |
|---|:---:|:---:|:---:|:---:|
| v1.1 (pós-inspeção) | 4 | 13 | 1 | 18 |
| v1.2 (após correções P05) | **0** | 13 | 1 | **14** |
| v1.3 (após teste P06) | **0** | **12** | 1 | **13** |
| v1.4 (backlog de inspeção) | 0 | **1** | 1 | **2** |
| v1.5 (revisão relatório Marco 02) | 0 | **0** | **0** | **0** |

> v1.3: H01 e C04 fechados (backlog inspeção); 4 novos problemas identificados no teste de usabilidade, todos corrigidos na mesma versão (T3-KB, T6-GAP, C05b, PAL); 1 novo aberto (T9-ORI). Saldo: −2 do backlog original, +5 novos descobertos, +4 fechados imediatamente = 1 novo aberto líquido.
> v1.4: 11 correções de Severidade 2 aplicadas (ver tabela acima), restando C02 (Sev. 2) e C08 (Sev. 1) — 2 itens, não 1 como o Changelog v2.4.0 resumiu.
> v1.5: C02 e C08 corrigidos diretamente no protótipo (`/c/Users/vinic/Documents/g11/public/index.html`) durante a revisão do relatório técnico do Marco 02. **Backlog de usabilidade genuinamente zerado — 0 problemas abertos de qualquer severidade.**

As 4 correções de Severidade 3 (v1.2) eliminaram os problemas que poderiam causar abandono de tarefa. As 6 correções de Severidade 2 (v1.3) respondem diretamente aos achados do teste de usabilidade com 10 participantes (SUS 91,25 — Excelente). As 11 correções de v1.4 e as 2 correções de v1.5 fecharam a totalidade do backlog identificado nas inspeções CAEQ e de Avaliação Heurística — nenhum problema de usabilidade permanece em aberto ao final do Marco 02.
