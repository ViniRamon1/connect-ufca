# Diagrama de Casos de Uso (UCD)

> Promessa 03 — Entregável: Diagrama UML de Casos de Uso · v1.0 · 2026  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos / IHC — UFCA

---

## Atores do Sistema

Um mesmo indivíduo pode ocupar mais de um papel simultaneamente (ex.: um Bolsista também é, na prática, um Estudante). A separação abaixo reflete os papéis distintos adotados na matriz de permissões (ver [Roles e Permissões](projeto/roles-permissoes)).

| Ator | Tipo | Descrição |
|---|---|---|
| **Usuário Autenticado** | Ator abstrato (generalização) | Representa qualquer perfil autenticado; agrupa os casos de uso comuns a todos os perfis (autenticação, assistente, feed) |
| **Estudante de Graduação** | Primário | Usuário matriculado sem vínculo de bolsa ou estágio ativo; consome informação institucional e participa de eventos |
| **Bolsista / Estagiário / Extensionista** | Primário | Estudante com vínculo institucional ativo (PIBIC, PIBITI, PIBEX, estágio); registra atividades e mantém o vínculo em dia |
| **Orientador / Supervisor** | Primário | Docente ou servidor responsável por acompanhar e aprovar as atividades de um ou mais vinculados |
| **Secretário de Setor** | Primário | Servidor de uma pró-reitoria (PRAE · PRPI · PROEX · PROCULT · PROGRAD) responsável pela base de conhecimento, publicações e escalonamentos do setor |
| **Organizador de Eventos** | Primário | Servidor técnico responsável por criar e operar eventos institucionais, do cadastro ao certificado |
| **Administrador Geral** | Primário | Perfil com acesso irrestrito a todos os módulos; gerencia usuários e permissões |
| **SIGAA** | Secundário — sistema externo | Sistema acadêmico institucional oficial; fornece dados de matrícula e histórico para pré-preenchimento de perfil |
| **Sistema de E-mail** | Secundário — sistema externo | Canal de notificações automáticas, independente do assistente; dispara os alertas proativos do sistema |

> **v1.1:** UC26–UC28 especificados no Pacote F (ver Diagrama 7 abaixo). O Administrador Geral tem acesso irrestrito a todos os módulos via herança; os casos de uso exclusivos cobrem gestão de contas, auditoria e configuração global.

---

## Convenção de Notação

Os diagramas seguem a notação UML 2.5.1 de casos de uso, com elementos representados no estilo **Blueprint Functionalist** do projeto (preto, cinza e branco, sem cor semântica, sem sombras e sem arredondamento de cantos).

| Elemento | Representação | Descrição |
|---|---|---|
| **Ator** | Retângulo com estereótipo `«ator»` | Adota retângulos em vez do boneco-palito tradicional, para manter consistência visual com os demais diagramas |
| **Sistema externo** | Retângulo com estereótipo `«sistema»` | Diferenciado dos atores humanos pelo estereótipo |
| **Caso de uso** | Elipse | Comportamento do sistema observável externamente |
| **Pacote** | Retângulo com aba | Agrupa casos de uso por domínio funcional |
| **Associação** | Linha sólida | Liga um ator a um caso de uso que ele inicia ou no qual participa |
| **«include»** | Seta tracejada, do base → incluído | O caso base sempre invoca o incluído como parte obrigatória do seu fluxo |
| **«extend»** | Seta tracejada, da extensão → base | O caso de extensão insere comportamento opcional no base, sob condição específica |
| **Generalização** | Seta com ponta vazada | Um ator mais específico herda todos os casos de uso do ator mais genérico |

**Legenda de relacionamentos:**

![Legenda de relacionamentos UCD](../uploads/ucd-legenda-relacionamentos.png)

**Legenda de elementos:**

![Legenda de elementos UCD](../uploads/ucd-legenda-elementos.png)

---

## Diagrama 1 — Visão Geral: Atores, Sistemas Externos e Pacotes

Apresenta o mapa completo de atores do sistema, a generalização dos seis atores concretos para o ator abstrato **Usuário Autenticado**, e a relação de cada ator com os cinco pacotes de casos de uso. Neste nível de visão geral, as associações ligam atores a pacotes (não a casos de uso individuais); o detalhamento por caso de uso está nos Diagramas 2 a 6.

![Diagrama UCD — Visão Geral](../uploads/ucd-visao-geral.png)

**Notas de leitura:**

- Por definição de produto, o Assistente com IA **nunca dispara notificação**; por isso o Pacote B não se associa ao Sistema de E-mail neste diagrama — todo alerta proativo parte de outro pacote.
- Por herança do papel, o **Administrador Geral** tem acesso irrestrito aos cinco pacotes; essa relação não é desenhada individualmente para preservar a legibilidade do diagrama.

---

## Diagrama 2 — Pacote A: Autenticação e Perfil

Cobre o acesso ao sistema e a gestão da sessão, comuns a todos os perfis, além do caso de uso de pré-preenchimento de perfil a partir do SIGAA.

![Diagrama UCD — Pacote A: Autenticação e Perfil](../uploads/ucd-pacote-a-autenticacao.png)

**Casos de uso:** `UC01` · `UC02` · `UC03` · `UC04`

| UC | Nome | Ator principal | Relações |
|---|---|---|---|
| UC01 | Autenticar-se no Sistema | Usuário Autenticado | — |
| UC02 | Recuperar Senha | Usuário Autenticado | UC01 `«extend»` UC02 (disparado por FE1) |
| UC03 | Encerrar Sessão | Usuário Autenticado | — |
| UC04 | Pré-preencher Perfil via SIGAA | Estudante de Graduação | UC01 `«include»` UC04 (requer autenticação) |

---

## Diagrama 3 — Pacote B: Assistente com IA

Cobre a interação em linguagem natural com o assistente — tanto consultas informativas quanto comandos de ação — e os dois casos de uso de apoio ao secretário de setor: consulta ao relatório de dúvidas frequentes e recebimento de dúvidas escaladas.

![Diagrama UCD — Pacote B: Assistente com IA](../uploads/ucd-pacote-b-assistente-ia.png)

**Casos de uso:** `UC05` · `UC06` · `UC07` · `UC08`

| UC | Nome | Ator principal | Relações |
|---|---|---|---|
| UC05 | Interagir com o Assistente com IA | Usuário Autenticado | UC05 `«include»` UC06 (escalonamento automático) |
| UC06 | Escalonar Dúvida ao Secretário | Usuário Autenticado / Secretário de Setor | Incluído por UC05 |
| UC07 | Consultar Relatório de Dúvidas Frequentes | Secretário de Setor | — |
| UC08 | Visualizar Tutorial Contextual do Assistente | Estudante de Graduação | UC05 `«extend»` UC08 (primeiro acesso) |

---

## Diagrama 4 — Pacote C: Gestão de Vínculos

O pacote mais extenso do sistema, cobrindo o ciclo completo de bolsas, estágios e projetos de extensão: lançamento e aprovação de relatórios, kanban de tarefas, dashboard de pendências, canal de comunicação orientador–bolsista e prorrogação de prazo.

![Diagrama UCD — Pacote C: Gestão de Vínculos](../uploads/ucd-pacote-c-vinculos.png)

**Casos de uso:** `UC09` · `UC10` · `UC11` · `UC12` · `UC13` · `UC14` · `UC15` · `UC16`

| UC | Nome | Ator principal | Relações |
|---|---|---|---|
| UC09 | Registrar e Enviar Relatório Mensal | Bolsista | UC09 `«include»` UC10 (envia para aprovação) |
| UC10 | Aprovar ou Devolver Relatório | Orientador | UC10 `«include»` UC11 (caminho devolução) |
| UC11 | Corrigir e Reenviar Relatório Devolvido | Bolsista | Incluso por UC10; retorna a UC10 |
| UC12 | Criar Tarefa no Kanban | Orientador | UC12 habilita UC13 |
| UC13 | Atualizar e Comentar Tarefas | Bolsista | — |
| UC14 | Consultar Dashboard de Vínculos | Orientador / Secretário | — |
| UC15 | Comunicar-se pelo Canal Orientador–Bolsista | Bolsista / Orientador | — |
| UC16 | Solicitar Prorrogação de Relatório Expirado | Bolsista | — |

---

## Diagrama 5 — Pacote D: Gestão de Eventos

Cobre o ciclo completo de um evento institucional, da criação pelo organizador até a emissão do certificado ao participante, incluindo o check-in por QR Code e o painel estratégico com indicadores em tempo real.

![Diagrama UCD — Pacote D: Gestão de Eventos](../uploads/ucd-pacote-d-eventos.png)

**Casos de uso:** `UC17` · `UC18` · `UC19` · `UC20` · `UC21`

| UC | Nome | Ator principal | Relações |
|---|---|---|---|
| UC17 | Criar e Publicar Evento Institucional | Organizador de Eventos | UC17 habilita UC18 |
| UC18 | Inscrever-se em Evento | Estudante (Participante) | UC18 `«include»` UC19 (habilita check-in) |
| UC19 | Realizar Check-in via QR Code | Organizador / Voluntário | UC19 `«include»` UC20 (habilita certificado) |
| UC20 | Emitir e Baixar Certificado de Participação | Estudante (Participante) | Incluso por UC19 |
| UC21 | Consultar Painel Estratégico do Evento | Organizador de Eventos | — |

---

## Diagrama 6 — Pacote E: Noticiário e Oportunidades

Cobre o consumo do feed institucional e a publicação de conteúdo pelo secretário de setor. O caso de uso "Inscrever-se em Evento pelo Card do Feed" estende a consulta ao feed e inclui obrigatoriamente o caso de uso "Inscrever-se em Evento" do Pacote D, evitando duplicar a lógica de inscrição.

![Diagrama UCD — Pacote E: Noticiário e Oportunidades](../uploads/ucd-pacote-e-noticiario.png)

**Casos de uso:** `UC22` · `UC23` · `UC24` · `UC25`

| UC | Nome | Ator principal | Relações |
|---|---|---|---|
| UC22 | Consultar Feed Personalizado de Oportunidades | Usuário Autenticado | UC22 `«extend»` UC25 (salvar preferências) |
| UC23 | Publicar Edital ou Notícia no Feed do Setor | Secretário de Setor | — |
| UC24 | Inscrever-se em Evento pelo Card do Feed | Estudante de Graduação | UC24 `«extend»` UC22 · UC24 `«include»` UC18 |
| UC25 | Configurar Preferências de Notificação e Filtros | Usuário Autenticado | Incluso por UC22 via `«extend»` |

---

## Diagrama 7 — Pacote F: Administração do Sistema

Cobre o ciclo de vida das contas da plataforma, a auditoria de ações críticas e a manutenção dos parâmetros globais — operados exclusivamente pelo Administrador Geral. O ator tem acesso irrestrito a todos os pacotes via herança (generalização de Usuário Autenticado); os UCs abaixo são os exclusivos do perfil.

**Casos de uso:** `UC26` · `UC27` · `UC28`

```mermaid
flowchart LR
  AdminGeral["«ator»\nAdministrador Geral"]

  subgraph PacoteF["Pacote F — Administração do Sistema"]
    UC26(["UC26\nGerenciar Usuários\ne Permissões"])
    UC27(["UC27\nConsultar Logs\nde Auditoria"])
    UC28(["UC28\nConfigurar Parâmetros\nGlobais"])
  end

  AdminGeral --- UC26
  AdminGeral --- UC27
  AdminGeral --- UC28
  UC26 -. "«include»" .-> UC27
  UC28 -. "«include»" .-> UC27
```

| UC | Nome | Ator principal | Relações |
|---|---|---|---|
| UC26 | Gerenciar Usuários e Permissões | Administrador Geral | UC26 `«include»` UC27 (toda alteração registrada no log, `RNAdm01`) |
| UC27 | Consultar Logs de Auditoria do Sistema | Administrador Geral | Incluído por UC26 e UC28 |
| UC28 | Configurar Parâmetros Globais do Sistema | Administrador Geral | UC28 `«include»` UC27 (`RNAdm03`) |

---

## Referências Cruzadas

| Artefato | Link |
|---|---|
| Especificação detalhada de cada UC (incluindo UC26–UC28) | [Casos de Uso Descritivos](pesquisa/casos-de-uso-descritivos) |
| Rastreabilidade UC ↔ US ↔ BPMN | [Matriz de Rastreabilidade](pesquisa/matriz-rastreabilidade) |
| Fluxos de interação detalhados | [Diagrama de Fluxo de Interação](pesquisa/diagrama-fluxo-interacao) |
| Processos BPMN por pacote | [BPMN e Rastreabilidade](pesquisa/bpmn-rastreabilidade) |
