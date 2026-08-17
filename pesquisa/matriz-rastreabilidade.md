# Matriz de Rastreabilidade entre Artefatos

> Promessa 03 — Entregável: Matriz de Rastreabilidade · v1.0 · 2026  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos / IHC — UFCA

---

## Objetivo

Esta matriz relaciona os requisitos do sistema — 40 User Stories e 25 Requisitos Não Funcionais — com os artefatos de software produzidos ao longo do projeto, indicando em qual artefato (ou artefatos) cada requisito está representado ou detalhado.

---

## Legenda dos Artefatos

| Código | Artefato | Descrição |
|---|---|---|
| **Protótipo** | Wireflow (T1–T7) | T1 Login · T2 Dashboard Geral · T3 Assistente com IA · T4 Dashboard do Bolsista · T5 Dashboard do Orientador · T6 Gestão de Eventos · T7 Noticiário |
| **Caso de Uso** | UC01–UC25 | Especificados nos [Casos de Uso Descritivos](pesquisa/casos-de-uso-descritivos) e no [Diagrama de Casos de Uso](pesquisa/diagrama-casos-de-uso) |
| **BPMN** | P1–P4 | P1 Relatório de Atividades · P2 Dúvida via Assistente · P3 Inscrição e Certificação em Evento · P4 Criação e Publicação de Evento — ver [BPMN e Rastreabilidade](pesquisa/bpmn-rastreabilidade) |
| **Jornada** | Sakura / Kakashi | Etapas do mapa de jornada de Sakura Haruno (Bolsista) e Kakashi Hatake (Orientador) — ver [Mapa de Jornada](pesquisa/jornada-usuario) |
| **Service Blueprint** | Etapas Et.1–Et.X | Pontos de falha críticos do ciclo de relatório mensal — ver [Service Blueprint](pesquisa/service-blueprint) |
| **Diagrama de Interação** | D1–D5 | D1 Visão Geral · D2 Assistente · D3 Vínculos · D4a Criação de Evento · D4b Inscrição/Certificação · D5 Noticiário — ver [Diagrama de Fluxo de Interação](pesquisa/diagrama-fluxo-interacao) |

Um traço (—) indica que o requisito não está representado naquele artefato.

---

## Matriz de Rastreabilidade — Requisitos Funcionais (User Stories)

### Pacote A — Autenticação e Perfil

| Requisito (User Story) | Prior. | Protótipo | Caso de Uso | BPMN | Jornada | Service Blueprint | Diagrama Interação |
|---|---|---|---|---|---|---|---|
| **US27** — Estudante: perfil pré-preenchido com dados do vínculo institucional do SIGAA | Should | T2 (edição de perfil) | UC04 | — | — | — | — |

### Pacote B — Assistente com IA

| Requisito (User Story) | Prior. | Protótipo | Caso de Uso | BPMN | Jornada | Service Blueprint | Diagrama Interação |
|---|---|---|---|---|---|---|---|
| **US01** — Estudante: perguntar ao assistente sobre processos institucionais | Must | T3 | UC05 | P2 | — | — | D2 |
| **US02** — Bolsista: assistente cria tarefas no kanban por comando de texto | Must | T3 / T4 | UC05, UC13 | P2 | — | — | D2 |
| **US03** — Bolsista: assistente move cards no kanban por comando de texto | Must | T3 / T4 | UC05, UC13 | P2 | — | — | D2 |
| **US04** — Orientador: consultar assistente sobre bolsistas sem relatório enviado | Must | T3 / T5 | UC05 | P2 | — | — | D2 |
| **US05** — Usuário: assistente encaminha dúvida ao setor quando não resolve | Should | T3 | UC06 | P2 | — | — | D2 |
| **US06** — Servidor: assistente gera relatório das dúvidas mais frequentes do mês | Should | T17b *(v1.6)* | UC07 | — | — | — | — |
| **US23** — Estudante calouro: orientações passo a passo sobre processos acadêmicos | Must | T3 | UC08 | — | — | — | — |
| **US28** — Estudante: ver tutorial contextual ao abrir o assistente pela 1ª vez | Should | T3 | UC08 | — | — | — | — |
| **US29** — Bolsista: registrar horas no relatório por comando ao assistente | Must | T3 / T4 | UC05, UC09 | P2 | — | — | D2 |

### Pacote C — Gestão de Vínculos

| Requisito (User Story) | Prior. | Protótipo | Caso de Uso | BPMN | Jornada | Service Blueprint | Diagrama Interação |
|---|---|---|---|---|---|---|---|
| **US07** — Bolsista: registrar atividades de dias anteriores (envio retroativo) | Must | T4 | UC09 | P1 | Sakura Et.2 | Blueprint Et.2 | D3 |
| **US08** — Bolsista: receber e-mail quando relatório for devolvido com observação | Must | T4 | UC11 | P1 | Sakura Et.5 | — | D3 |
| **US09** — Bolsista: receber notificação quando nova tarefa for atribuída | Must | T4 | UC12 (efeito colateral) | P1 | Kakashi Et.4 | Blueprint Et.5 | — |
| **US10** — Orientador: alerta automático se bolsista não registra atividade por 7 dias | Must | T5 | UC14 | P1 | — | — | — |
| **US11** — Orientador: aprovar ou devolver relatórios com observação obrigatória | Must | T5 | UC10 | P1 | Kakashi Et.1–8 | Blueprint Et.4–8 | D3 |
| **US12** — Orientador: criar tarefas no kanban com título, prazo e responsável | Should | T5 | UC12 | P1 | Kakashi Et.8 | Blueprint Et.8 | — |
| **US13** — Bolsista: relatório final gerado a partir dos mensais aprovados | Must | T4 | UC10 | P1 | Kakashi Et.9 | — | — |
| **US14** — Servidor de setor: dashboard com status de todos os bolsistas do setor | Must | T5 | UC14 | P1 | — | — | — |
| **US15** — Servidor de setor: filtrar bolsistas por status de relatório | Should | T5 | UC14 | P1 | — | — | — |
| **US30** — Bolsista: notificação 3 dias antes do prazo do relatório mensal | Must | T4 | UC09 | P1 | Sakura Et.1 | Blueprint Et.1 | — |
| **US31** — Bolsista: dashboard com horas, tarefas abertas e próximos prazos | Must | T4 | UC14 | P1 | Sakura Et.1,4,8 | — | — |
| **US32** — Orientador: dashboard com todos os orientandos e alertas de atraso | Must | T5 | UC14 | P1 | — | — | — |
| **US33** — Bolsista: comentar em cards do kanban para registrar progresso | Should | T4 | UC13 | P1 | — | — | — |
| **US38** — Bolsista/Orientador: canal de mensagens dentro do sistema | Should | T4 / T5 | UC15 | P1 | Sakura/Kakashi Et.6 | Blueprint Et.6 | — |
| **US39** — Bolsista: aviso quando horas não foram preenchidas antes do envio | Must | T4 | UC09 | P1 | Sakura Et.3 | Blueprint Et.3 | D3 |
| **US40** — Orientador: solicitar prorrogação de relatório expirado | Could | T4 | UC16 | P1 | — | — | D3 |

### Pacote D — Gestão de Eventos

| Requisito (User Story) | Prior. | Protótipo | Caso de Uso | BPMN | Jornada | Service Blueprint | Diagrama Interação |
|---|---|---|---|---|---|---|---|
| **US16** — Participante: certificado automático após presença confirmada | Must | T6 | UC20 | P3 | — | — | D4b |
| **US17** — Participante: baixar certificado em PDF com QR Code de validação | Must | T6 | UC20 | P3 | — | — | D4b |
| **US18** — Organizador: controle automático de vagas e lista de espera | Must | T6 | UC18 | P3 | — | — | D4b |
| **US19** — Organizador: check-in por QR Code (online e offline) | Must | T6 | UC19 | P3 | — | — | D4b |
| **US20** — Organizador: contador de check-ins confirmados por trilha | Should | T18b *(v1.6)* | UC19, UC21 | — | — | — | — |
| **US25** — Estudante: inscrever-se em evento pelo card do feed | Could | T7 | UC24 | — | — | — | D5 |
| **US34** — Organizador: criar evento com múltiplas trilhas simultâneas | Should | T6 | UC17 | P4 | — | — | D4a |
| **US35** — Participante: inscrever-se com tipo específico de participação | Must | T6 | UC18 | P3 | — | — | D4b |
| **US36** — Participante: entrar na lista de espera e ser notificado | Must | T6 | UC18 | P3 | — | — | D4b |
| **US37** — Organizador: painel estratégico com taxa de presença e exportação CSV | Should | T18b *(v1.6)* | UC21 | — | — | — | — |

### Pacote E — Noticiário e Oportunidades

| Requisito (User Story) | Prior. | Protótipo | Caso de Uso | BPMN | Jornada | Service Blueprint | Diagrama Interação |
|---|---|---|---|---|---|---|---|
| **US21** — Estudante: notificação por e-mail de editais compatíveis com o perfil | Must | T7 | UC22 | — | — | — | D5 |
| **US22** — Estudante: filtrar feed por categoria e salvar preferências | Should | T7 | UC22, UC25 | — | — | — | D5 |
| **US24** — Secretário de setor: publicar editais e notícias no feed do setor | Should | T7 (painel do secretário) | UC23 | — | — | — | D5 |
| **US26** — Usuário: controlar categorias de notificação recebidas por e-mail | Should | T7 | UC25 | — | — | — | D5 |

---

## Matriz de Rastreabilidade — Requisitos Não Funcionais

| Requisito (RNF) | Categoria | Protótipo | Caso de Uso | BPMN | Diagrama Interação |
|---|---|---|---|---|---|
| **RNF-SEG-01** — Autenticação obrigatória via credenciais institucionais, com suporte a SSO | Segurança | T1 | UC01 | — | D1 |
| **RNF-SEG-02** — Controle de acesso baseado em perfis (RBAC) | Segurança | Todas as telas | — | — | — |
| **RNF-SEG-03** — Conformidade com a LGPD (Lei 13.709/2018) | Segurança | — | — | — | — |
| **RNF-SEG-04** — Criptografia TLS 1.2+ em trânsito; dados sensíveis criptografados em repouso | Segurança | — | UC02 | — | — |
| **RNF-SEG-05** — Sessões inativas por 30 min encerradas automaticamente | Segurança | Todas as telas | UC03 | — | D1 |
| **RNF-SEG-06** — Log de auditoria de todas as operações críticas | Segurança | — | — | — | — |
| **RNF-SEG-07** — Proteção contra CSRF, SQL Injection, XSS e rate limiting | Segurança | — | — | — | — |
| **RNF-DES-01** — Páginas e consultas: máx. 2s sob carga normal (até 200 usuários simultâneos) | Desempenho | — | UC09, UC21 | — | — |
| **RNF-DES-02** — Assistente com IA: máx. 5s por consulta; consultas simples ≤ 3s | Desempenho | T3 | UC05 | P2 | D2 |
| **RNF-DES-03** — Disponibilidade de 99,5% das 07h às 22h em dias úteis | Desempenho | — | — | — | — |
| **RNF-DES-04** — Suporte mínimo a 500 usuários simultâneos com escalonamento horizontal | Desempenho | — | — | — | — |
| **RNF-DES-05** — Geração de PDFs (relatórios e certificados): máx. 10s | Desempenho | T4 / T6 | UC10, UC20 | — | — |
| **RNF-DES-06** — Leitura de QR Code e registro de presença: máx. 3s | Desempenho | T6 | UC19 | P3 | D4b |
| **RNF-CON-01** — Restauração em até 4h em caso de falha crítica | Confiabilidade | — | — | — | — |
| **RNF-CON-02** — Backup automático diário; RPO ≤ 24h | Confiabilidade | — | — | — | — |
| **RNF-CON-03** — Isolamento de módulos: falha do assistente não afeta outros módulos | Confiabilidade | — | — | — | — |
| **RNF-USA-01** — Tarefa principal concluída em até 15 min sem treinamento prévio | Usabilidade | T3 | UC08 | — | — |
| **RNF-USA-02** — Sistema de design único, com paleta, tipografia e componentes padronizados | Usabilidade | Todas as telas | — | — | — |
| **RNF-USA-03** — Toda ação gera resposta visual em até 1s | Usabilidade | T3 | UC05 | — | D2 |
| **RNF-ACE-01** — Conformidade com WCAG 2.1 Nível AA | Acessibilidade | Todas as telas | — | — | — |
| **RNF-ACE-02** — Compatibilidade com leitores de tela (atributos ARIA) | Acessibilidade | Todas as telas | — | — | — |
| **RNF-ACE-03** — Contraste mínimo 4,5:1 (texto regular) e 3:1 (texto grande) | Acessibilidade | Todas as telas | — | — | — |
| **RNF-POR-01** — Compatível com as 2 versões mais recentes de Chrome, Firefox, Safari, Edge | Portabilidade | — | — | — | — |
| **RNF-POR-02** — Design responsivo: smartphones, tablets e desktops sem perda de funcionalidade | Portabilidade | Todas as telas | — | — | — |
| **RNF-POR-03** — Acesso exclusivo via navegador; sem necessidade de instalação | Portabilidade | — | — | — | — |

---

## Análise de Cobertura

### Requisitos Funcionais por cobertura de artefatos

| Artefato | US cobertos | % do total (40 US) |
|---|---|---|
| Protótipo (T1–T7) | 40 | 100% |
| Caso de Uso (UC01–UC25) | 40 | 100% |
| BPMN (P1–P4) | 19 | 48% |
| Jornada do Usuário | 10 | 25% |
| Service Blueprint | 8 | 20% |
| Diagrama de Interação | 18 | 45% |

### Requisitos Não Funcionais sem cobertura em nenhum artefato

Os RNFs abaixo estão especificados mas não estão representados em nenhum dos artefatos de modelagem mapeados — correspondem a requisitos de infraestrutura, conformidade legal e arquitetura que demandarão artefatos específicos em fases posteriores do projeto:

- `RNF-SEG-03` (LGPD) · `RNF-SEG-06` (log de auditoria) · `RNF-SEG-07` (CSRF/SQLi/XSS)
- `RNF-DES-03` (disponibilidade 99,5%) · `RNF-DES-04` (500 usuários simultâneos)
- `RNF-CON-01` (restauração em 4h) · `RNF-CON-02` (backup/RPO) · `RNF-CON-03` (isolamento)
- `RNF-POR-01` (compatibilidade cross-browser) · `RNF-POR-03` (acesso via navegador)

---

## Referências Cruzadas

| Artefato | Link |
|---|---|
| Casos de uso detalhados | [Casos de Uso Descritivos](pesquisa/casos-de-uso-descritivos) |
| Diagrama UML | [Diagrama de Casos de Uso](pesquisa/diagrama-casos-de-uso) |
| Fluxos de interação | [Diagrama de Fluxo de Interação](pesquisa/diagrama-fluxo-interacao) |
| Processos BPMN | [BPMN e Rastreabilidade](pesquisa/bpmn-rastreabilidade) |
| User Stories (US01–US40) | [User Stories](pesquisa/user-stories) |
| Regras de negócio e RNF | [Regras de Negócio e RNF](pesquisa/regras-rnf) |
| Jornadas e personas | [Mapa de Jornada](pesquisa/jornada-usuario) · [Service Blueprint](pesquisa/service-blueprint) |
