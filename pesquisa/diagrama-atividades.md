# Diagramas de Atividades — UFCA Connect

> Promessa 05 — Entregável (v1.0.0)
> Equipe 11 · Antônio Lô · IHC · UFCA · 2026
> Notação: UML 2.5 — Diagrama de Atividades
> Cobertura: 4 fluxos principais (F1–F4)

---

## Metodologia

Os diagramas de atividades modelam o comportamento dinâmico do sistema do ponto de vista do usuário, descrevendo a sequência de ações, decisões e fluxos alternativos de cada processo. Seguem a notação UML 2.5 com os elementos:

| Elemento | Símbolo | Significado |
|---|---|---|
| Nó inicial | Círculo preenchido | Início do fluxo |
| Ação | Retângulo arredondado | Atividade executada pelo usuário ou sistema |
| Decisão | Losango | Ponto de bifurcação condicional |
| Merge | Losango | Convergência de fluxos alternativos |
| Nó final | Círculo com borda | Fim do fluxo |
| Fork / Join | Barra horizontal | Paralelismo (atividades simultâneas) |

---

## Fluxo 1 — Assistente com IA

**Processo BPMN:** P2 — Interação com o Assistente com IA
**Personas:** Sakura Haruno (bolsista) · Kakashi Hatake (orientador)
**US cobertas:** US01, US02, US03, US04, US05, US29

```mermaid
flowchart TD
    A([Inicio]) --> B[Bolsista acessa o Assistente com IA - T3]
    B --> C{Primeiro acesso?}
    C -- Sim --> D[Tutorial modal exibido automaticamente - T3b]
    D --> E[Dispensa ou conclui o tutorial]
    E --> F
    C -- Nao --> F[Digita pergunta em linguagem natural]
    F --> G[Sistema processa a consulta]
    G --> H{Resposta encontrada\nna base de conhecimento?}
    H -- Sim --> I[Exibe card com resposta\ne fonte citada]
    H -- Nao --> J[Tela de erro contextual]
    J --> K[Botao Falar com secretario - US05]
    K --> L[Formulario de encaminhamento]
    L --> M([Fim])
    I --> N{Usuario\nsatisfeito?}
    N -- Sim --> M
    N -- Nao --> F
```

**Fluxos alternativos:**
- **FA1 — Ambiguidade:** sistema detecta pergunta ambígua → exibe 2–3 botões de clarificação → usuário seleciona → fluxo principal reinicia
- **FA2 — Timeout:** processamento excede 3 s → exibe spinner + mensagem "Aguardando resposta…" → tenta novamente automaticamente (RNF-DES-02)

---

## Fluxo 2 — Registro e Aprovação de Relatório Mensal

**Processo BPMN:** P1 — Registro e Aprovação de Relatório
**Personas:** Sakura Haruno (bolsista) · Kakashi Hatake (orientador) · Iruka Umino (servidor PROCULT)
**US cobertas:** US07, US08, US09, US10, US11, US13, US30, US31, US38, US39

```mermaid
flowchart TD
    A([Inicio: Bolsista com vinculo ativo]) --> B[Acessa Dashboard - T4]
    B --> C[Acessa Kanban de Atividades - T8]
    C --> D[Registra nova atividade]
    D --> E{Horas maior que 0?}
    E -- Nao --> F[Toast: Informe as horas\nfoco automatico no campo]
    F --> D
    E -- Sim --> G[Atividade adicionada ao Kanban]
    G --> H{Mais atividades\na registrar?}
    H -- Sim --> D
    H -- Nao --> I[Move cards para Concluido via drag-and-drop]
    I --> J[Acessa Relatorio Mensal - T9]
    J --> K[Redige relato das atividades]
    K --> L{Minimo 20\ncaracteres?}
    L -- Nao --> K
    L -- Sim --> M[Tela de Confirmacao - T9b]
    M --> N{Confirma\nenvio?}
    N -- Nao --> J
    N -- Sim --> O[Relatorio enviado ao orientador]
    O --> P[Orientador recebe notificacao - T5]
    P --> Q[Orientador revisa relatorio - T10]
    Q --> R{Decisao\ndo orientador}
    R -- Aprovar --> S[Status: Aprovado]
    R -- Devolver --> T[Campo de observacao obrigatoria\nminimo 20 caracteres]
    T --> U[Bolsista recebe notificacao de devolucao]
    U --> V[Abre tela de correcao - T9]
    V --> W[Campo de relato destacado em vermelho\nauto-scroll ao feedback]
    W --> K
    S --> X([Fim: Relatorio aprovado])
```

**Fluxos alternativos:**
- **FA1 — Prazo vencido:** bolsista acessa T4b → solicita prorrogação → protocolo gerado automaticamente → PROCULT analisa em 5 dias úteis (US40/UC16/RNA06)
- **FA2 — Rascunho:** bolsista salva rascunho a qualquer momento → status permanece "Rascunho" → retoma na próxima sessão

---

## Fluxo 3 — Inscrição e Check-in em Evento

**Processo BPMN:** P3 e P4 — Inscrição em Evento · Criação e Publicação
**Personas:** Naruto Uzumaki (participante) · Tenten (organizadora)
**US cobertas:** US16, US17, US18, US19, US20, US34, US35, US36, US37

```mermaid
flowchart TD
    A([Inicio: Estudante autenticado]) --> B[Acessa Feed de Eventos - T6]
    B --> C[Seleciona evento de interesse - T11]
    C --> D{Vagas\ndisponiveis?}
    D -- Nao --> E[Entra na lista de espera - US36]
    E --> F{Vaga\naberta?}
    F -- Nao --> G([Fim: Aguardando vaga])
    F -- Sim --> H[Notificacao automatica - 48h para confirmar]
    H --> I{Confirma\nnos 48h?}
    I -- Nao --> E
    I -- Sim --> J
    D -- Sim --> J[Seleciona tipo de participacao - US35]
    J --> K[Preenche formulario de inscricao - T12]
    K --> L[Confirma inscricao]
    L --> M[QR Code gerado e enviado por e-mail - T13]
    M --> N([Fim pre-evento])
    N --> O[No dia: check-in com QR Code]
    O --> P{QR valido?}
    P -- Nao --> Q[Operador registra presenca manual]
    P -- Sim --> R[Presenca confirmada em tempo real - US19]
    Q --> R
    R --> S{Evento\nencerrado?}
    S -- Nao --> O
    S -- Sim --> T[Certificado gerado automaticamente\nem ate 2 minutos - US17]
    T --> U([Fim: Certificado emitido])
```

**Fluxos alternativos:**
- **FA1 — Criação de Evento (Tenten):** organizadora cria evento → define vagas, trilhas e tipo de participante → publica → evento aparece no feed
- **FA2 — Painel estratégico:** organizadora acessa visão de taxa de presença por trilha em tempo real (US37)

---

## Fluxo 4 — Feed de Notícias e Oportunidades

**Processo BPMN:** Sem processo modelado — fluxo novo
**Personas:** Naruto Uzumaki · Sakura Haruno · Kakashi Hatake
**US cobertas:** US21, US22, US23, US24, US25

```mermaid
flowchart TD
    A([Inicio: Usuario autenticado]) --> B[Acessa Feed de Noticias - T7]
    B --> C{Primeiro acesso?}
    C -- Sim --> D[Tutorial contextual - 3 etapas - US23]
    D --> E[Configura preferencias de notificacao - US22]
    E --> F
    C -- Nao --> F[Visualiza feed filtrado por perfil]
    F --> G{Item com\nbadge URGENTE?}
    G -- Sim --> H[Destaque: borda vermelha\nprazo menor que 7 dias]
    G -- Nao --> I[Card padrao com data e setor]
    H --> J[Abre detalhe do edital - T14]
    I --> J
    J --> K{Quer se\ncandidatar?}
    K -- Sim --> L[Formulario de candidatura - T15]
    L --> M[Submete candidatura]
    M --> N([Fim: Candidatura enviada])
    K -- Nao --> O{Quer\nsalvar?}
    O -- Sim --> P[Edital salvo no perfil do usuario]
    O -- Nao --> Q[Retorna ao feed]
    P --> Q
    Q --> F
```

**Fluxos alternativos:**
- **FA1 — Notificação proativa:** sistema envia notificação por e-mail quando edital próximo do prazo (US21) — bolsista não precisa verificar manualmente
- **FA2 — Busca por palavras-chave:** usuário digita termo no campo de busca → feed filtra em tempo real (US24)

---

## Rastreabilidade

| Fluxo | Diagrama | BPMN | Telas hi-fi | US principais |
|---|---|---|---|---|
| F1 — Assistente IA | Acima | P2 | T3, T3b | US01–US05, US29 |
| F2 — Relatório | Acima | P1 | T4, T4b, T8, T9, T9b, T5, T10 | US07–US11, US38, US39 |
| F3 — Eventos | Acima | P3, P4 | T6, T11, T12, T13, T16 | US16–US20, US34–US37 |
| F4 — Noticiário | Acima | — | T7, T14, T15 | US21–US25 |
