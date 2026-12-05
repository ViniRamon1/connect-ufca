# Diagrama de Fluxo de Interação

> Promessa 03 — Entregável: Diagramas de Fluxo de Interação · v1.0 · 2026  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos / IHC — UFCA

---

## Convenção de Notação

Todos os diagramas seguem a mesma convenção visual, alinhada à paleta do design system **Blueprint Functionalist** adotado nos wireframes do projeto (preto, cinza e branco, sem cor semântica, sem sombras e sem arredondamento de cantos).

| Símbolo | Forma | Significado |
|---|---|---|
| Início / Encerramento | Elipse preenchida (preta) | Ponto de entrada ou saída do fluxo de interação |
| Tela do wireflow | Retângulo de borda dupla (branco) | Uma das 7 telas T1–T7 |
| Ação de sistema | Retângulo cinza claro | Ação executada pelo sistema em segundo plano, sem tela dedicada |
| Ponto de decisão | Losango cinza médio | Ramificação do sistema com rótulos Sim/Não ou por perfil |
| Dado de entrada/saída | Paralelogramo | Dado fornecido pelo usuário ou retornado pelo sistema |
| Caminho de exceção | Retângulo tracejado | Bloqueios, erros, escalonamentos e casos de borda |

![Legenda dos diagramas de fluxo](../uploads/dfi-legenda.png)

> **Nota (v1.0):** Os Diagramas 3 (Gestão de Vínculos) e 4b (Inscrição/Certificação) são candidatos à adição de **raias (swim lanes)** em revisão futura, para tornar explícita a separação das responsabilidades entre Bolsista, Orientador e Sistema — especialmente nos pontos de aprovação/devolução de relatórios (RNA02, RNA05) e notificação da lista de espera (RNE03).

---

## Diagrama 1 — Visão Geral de Navegação entre Telas

Representa o caminho principal de uso: autenticação em T1, chegada ao Dashboard Geral (T2) e ramificação para os quatro módulos funcionais a partir dos cards de módulo. As setas tracejadas indicam navegação condicional, dependente do perfil do usuário ou de uma ação contextual dentro de outra tela.

```mermaid
flowchart TD
    classDef tela fill:#f8fafc,stroke:#334155,stroke-width:2px,color:#0f172a
    classDef sis fill:#e2e8f0,stroke:#64748b,color:#1e293b
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef ev fill:#f8fafc,stroke:#475569,stroke-width:3px,color:#0f172a

    I([Início]):::ev --> T1[T1 — Login]:::tela
    T1 --> G1{Credenciais\nválidas?}:::gw
    G1 -- Não --> E1[Mensagem de erro\nlink recuperação de senha]:::sis --> T1
    G1 -- Sim --> S1[Carrega perfil,\nvínculos e prazos]:::sis
    S1 --> T2[T2 — Dashboard Geral]:::tela
    T2 --> T3[T3 — Assistente com IA]:::tela
    T2 --> T4[T4 — Dashboard do Bolsista]:::tela
    T2 --> T5[T5 — Dashboard do Orientador]:::tela
    T2 --> T6[T6 — Gestão de Eventos]:::tela
    T2 --> T7[T7 — Noticiário]:::tela
    G2{Perfil =\nOrientador?}:::gw
    T4 -.-> G2
    G2 -- Sim --> T5
    T3 -.-> T4
    T6 -.-> T3
    G3{Sessão\ninativa 30 min?}:::gw
    T2 -.-> G3
    G3 -- Sim --> F1([Fim — sessão encerrada\nautomaticamente]):::ev --> T1
```

**Diagrama original (Antônio Lô):**

![D1 — Visão Geral de Navegação](../uploads/dfi-d1-visao-geral.png)

**Pontos de decisão e exceções:**

- **Decisão de login:** credenciais válidas → Dashboard (T2); inválidas → mensagem de erro e link de recuperação de senha, sem sair de T1.
- **Entrada/saída:** e-mail @ufca.edu.br e senha (T1); saída — sessão autenticada com perfil carregado.
- **Alternativa por perfil:** T5 (Dashboard do Orientador) só é alcançável por usuários com esse perfil; T4↔T5 e T3→T4 dependem de botões contextuais específicos.
- **Exceção:** sessão inativa por mais de 30 minutos é encerrada automaticamente (`RNF-SEG-05`), retornando o usuário a T1.

---

## Diagrama 2 — Assistente com IA (Processo P2)

Detalha a interação em T3 a partir da entrada em linguagem natural, cobrindo os dois caminhos possíveis — execução de uma ação no sistema ou resposta a uma pergunta informativa — com as regras RNI01 a RNI05 aplicadas em cada ponto de decisão.

```mermaid
flowchart TD
    classDef tela fill:#f8fafc,stroke:#334155,stroke-width:2px,color:#0f172a
    classDef sis fill:#e2e8f0,stroke:#64748b,color:#1e293b
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef exc fill:#fef2f2,stroke:#dc2626,color:#7f1d1d,stroke-dasharray:4 2
    classDef ev fill:#f8fafc,stroke:#475569,stroke-width:3px,color:#0f172a

    I([Início — T3]):::ev --> E1[(Entrada:\ndúvida ou comando\nem texto livre)]
    E1 --> G1{Pergunta\nou ação?}:::gw
    G1 -- Ação --> G2{Vínculo\nativo? RNI04}:::gw
    G2 -- Não --> EX1[Bloqueia execução\nmensagem explicativa]:::exc --> F2([Fim — ação bloqueada]):::ev
    G2 -- Sim --> S1[Executa ação no sistema\ncriar tarefa / mover card / registrar horas]:::sis
    S1 --> S2[Confirmação visual em até 1s]:::sis --> F1([Fim — ação executada]):::ev
    G1 -- Pergunta --> G3{Domínio\nreconhecido? RNI01}:::gw
    G3 -- Não --> EX2[Informa limite\nsugerere canal correto\nregistra no painel do secretário]:::exc --> UC06[Escalonar → UC06]:::sis --> F3([Fim — escalonado]):::ev
    G3 -- Sim --> S3[Consulta base de conhecimento\ncita fonte — setor, edital, regulamento]:::sis
    S3 --> G4{Confiança\n≥ 80%? RNI02}:::gw
    G4 -- Não --> EX3[Cria protocolo de\nescalonamento com histórico]:::exc --> UC06
    G4 -- Sim --> S4[(Resposta com fonte\nem até 3–5s RNF-DES-02)]
    S4 --> F1
```

**Diagrama original (Antônio Lô):**

![D2 — Assistente com IA](../uploads/dfi-d2-assistente-ia.png)

**Pontos de decisão e exceções:**

- **Decisão inicial:** comando de ação (executa no sistema, exige vínculo ativo — `RNI04`) ou pergunta informativa (consulta à base de conhecimento).
- **Entrada/saída:** dúvida ou comando em texto livre; saída — confirmação visual em até 1s ou resposta com fonte citada em até 3–5s.
- **Exceções:** pergunta fora do domínio institucional → informa limite, sugere canal correto e registra dúvida no painel do secretário (`RNI01`); confiança abaixo de 80% → escalonamento automático com protocolo (`RNI02`).

---

## Diagrama 3 — Gestão de Vínculos: Relatório de Atividades (Processo P1)

Cobre o ciclo completo de lançamento e aprovação do relatório mensal do bolsista, incluindo o caminho de exceção de devolução com observação obrigatória (`RNA05`) e o caminho alternativo de prorrogação por prazo expirado (`RNA06`, US40).

```mermaid
flowchart TD
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef s fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef o fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef exc fill:#fef2f2,stroke:#dc2626,color:#7f1d1d,stroke-dasharray:4 2
    classDef ev fill:#f8fafc,stroke:#475569,stroke-width:3px,color:#0f172a

    I([Início — T4 Bolsista]):::ev --> G0{Prazo\nexpirado?}:::gw
    G0 -- Sim --> UC16[Solicita prorrogação RNA06]:::exc --> F0([Fim — protocolo à ProEx]):::ev
    G0 -- Não --> B1[Preenche data, horas,\ncategoria e descrição]:::b
    B1 --> G1{Data dentro\nda vigência? RNA01}:::gw
    G1 -- Não --> EX1[Rejeita lançamento\nmensagem de erro]:::exc --> B1
    G1 -- Sim --> G2{Horas > 0?\nRNA03}:::gw
    G2 -- Não --> EX2[Bloqueia envio\ndestaca campo com contador]:::exc --> B1
    G2 -- Sim --> B2[Envia relatório\npara aprovação]:::b
    B2 --> S1[Status: Aguardando aprovação\ne-mail ao orientador]:::s
    S1 --> O1[Orientador revisa\nem T5]:::o
    O1 --> G3{Aprovar ou\ndevolver?}:::gw
    G3 -- Devolver --> O2[Escreve observação\nmín. 20 chars RNA05]:::o
    O2 --> G4{≥ 20\ncaracteres?}:::gw
    G4 -- Não --> EX3[Bloqueia devolução\ncontador visível]:::exc --> O2
    G4 -- Sim --> S2[Notifica bolsista\ncom observação]:::s
    S2 --> B3[Corrige lançamentos]:::b --> O1
    G3 -- Aprovar --> O3[Confirma aprovação]:::o
    O3 --> S3[Gera PDF em até 5 min RNA04\nNotifica bolsista por e-mail]:::s
    S3 --> F1([Fim — relatório aprovado]):::ev
```

**Diagrama original (Antônio Lô):**

![D3 — Gestão de Vínculos](../uploads/dfi-d3-gestao-vinculos.png)

**Pontos de decisão e exceções:**

- **Decisões em cadeia:** (1) prazo expirado → prorrogação (`RNA01`/`RNA06`); (2) data dentro da vigência (`RNA01`); (3) horas preenchidas e maiores que zero (`RNA03`/US39); (4) orientador aprova ou devolve; (5) observação de devolução com ≥ 20 caracteres (`RNA05`).
- **Entrada/saída:** data, horas, categoria e descrição da atividade; saída — PDF gerado em até 5 min após aprovação (`RNA04`) e e-mail de confirmação ao bolsista.
- **Exceções:** lançamento fora do período → rejeitado; devolução sem observação suficiente → bloqueada com contador visível; relatório devolvido → retorna ao bolsista para correção e reenvio, fechando laço até nova aprovação.

> **Nota:** Este diagrama é candidato à adição de **swim lanes** (raias) em revisão futura para separar explicitamente as responsabilidades de Bolsista, Orientador e Sistema.

---

## Diagrama 4 — Gestão de Eventos

### Diagrama 4a — Criação e Publicação de Evento (Processo P4)

Fluxo do Organizador de Eventos em T6: cadastro dos dados do evento e validação de conflito de sala/horário antes da publicação na agenda institucional e no feed do Noticiário.

```mermaid
flowchart TD
    classDef org fill:#fdf4ff,stroke:#9333ea,color:#581c87
    classDef sis fill:#e2e8f0,stroke:#64748b,color:#1e293b
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef exc fill:#fef2f2,stroke:#dc2626,color:#7f1d1d,stroke-dasharray:4 2
    classDef ev fill:#f8fafc,stroke:#475569,stroke-width:3px,color:#0f172a

    I([Início — T6 Organizador]):::ev --> O1[Informa título, data,\nlocal, capacidade e trilhas]:::org
    O1 --> S1[Valida conflito\nde sala/horário]:::sis
    S1 --> G1{Conflito\ndetectado?}:::gw
    G1 -- Sim --> EX1[Bloqueia publicação\nmensagem de conflito]:::exc --> O1
    G1 -- Não --> S2[Publica evento na agenda\ne no feed do Noticiário]:::sis
    S2 --> F1([Fim — evento publicado\nhabilita inscrições]):::ev
```

**Diagrama original (Antônio Lô):**

![D4a — Criação e Publicação de Evento](../uploads/dfi-d4a-criacao-evento.png)

**Decisão e exceção:** conflito de sala/horário detectado → bloqueio com mensagem de conflito; ausência de conflito → publicação imediata.

---

### Diagrama 4b — Inscrição, Check-in e Certificação (Processo P3)

Fluxo do participante, do momento da inscrição em T6 até a emissão automática do certificado, incluindo o caminho alternativo de lista de espera (`RNE02`/`RNE03`) e a exceção de leitura duplicada do QR Code (`RNE01`).

```mermaid
flowchart TD
    classDef p fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef sis fill:#e2e8f0,stroke:#64748b,color:#1e293b
    classDef org fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef exc fill:#fef2f2,stroke:#dc2626,color:#7f1d1d,stroke-dasharray:4 2
    classDef ev fill:#f8fafc,stroke:#475569,stroke-width:3px,color:#0f172a

    I([Início — T6 Participante]):::ev --> P1[Seleciona evento e\ntipo de participação]:::p
    P1 --> G1{Vagas\ndisponíveis? RNE02}:::gw
    G1 -- Não --> S1[Posiciona na lista de espera\nexibe posição na fila]:::sis
    S1 --> G2{Vaga liberada\nnos próximos N dias?}:::gw
    G2 -- Sim --> S2[Notifica próximo da fila\nprazo de 48h para confirmar RNE03]:::sis
    G2 -- Não --> F0([Fim — aguardando vaga]):::ev
    S2 --> G3{Confirmado\nem 48h?}:::gw
    G3 -- Não --> S1
    G3 -- Sim --> G1
    G1 -- Sim --> S3[Confirma inscrição\ngera QR Code individual RNE01]:::sis
    S3 --> P2[(QR Code individual\ne intransferível)]
    P2 --> Ev[Dia do evento]
    Ev --> Org1[Lê QR Code do participante]:::org
    Org1 --> G4{QR Code já\nutilizado? RNE01}:::gw
    G4 -- Sim --> EX1[Rejeita leitura\nalerta de reutilização]:::exc --> F2([Fim — acesso negado]):::ev
    G4 -- Não --> S4[Registra presença em tempo real\natualiza painel — contador por trilha]:::sis
    S4 --> G5{Presença confirmada\naté encerramento? RNE04}:::gw
    G5 -- Não --> F3([Fim — sem certificado]):::ev
    G5 -- Sim --> S5[Gera certificado PDF automaticamente\ncom tipo de participação RNE05]:::sis
    S5 --> P3[Acessa e baixa certificado]:::p --> F1([Fim — certificado emitido]):::ev
```

**Diagrama original (Antônio Lô):**

![D4b — Inscrição, Check-in e Certificação](../uploads/dfi-d4b-inscricao-checkin.png)

**Pontos de decisão e exceções:**

- **Decisões em cadeia:** vagas disponíveis (`RNE02`); QR Code já utilizado; presença confirmada até o encerramento do evento (`RNE04`).
- **Entrada/saída:** tipo de participação selecionado na inscrição; saída — QR Code individual intransferível e, ao final, certificado em PDF com o tipo de participação no texto (`RNE05`).
- **Alternativas e exceções:** capacidade esgotada → lista de espera com posição visível; vaga liberada sem confirmação em 48h → repassada ao próximo da fila (`RNE03`); ausência de check-in → impede a geração do certificado (`RNE04`).

> **Nota:** Este diagrama é candidato à adição de **swim lanes** (raias) em revisão futura para separar explicitamente as responsabilidades de Participante, Organizador e Sistema — especialmente nas etapas de lista de espera e check-in.

---

## Diagrama 5 — Noticiário e Oportunidades

Cobre o consumo do feed em T7 (filtragem automática por perfil, destaque de prazos críticos e persistência de preferências) e, em paralelo, o fluxo de publicação restrita ao setor do secretário.

```mermaid
flowchart LR
    classDef u fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef sis fill:#e2e8f0,stroke:#64748b,color:#1e293b
    classDef sec fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef gw fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef exc fill:#fef2f2,stroke:#dc2626,color:#7f1d1d,stroke-dasharray:4 2
    classDef ev fill:#f8fafc,stroke:#475569,stroke-width:3px,color:#0f172a

    I([Início — T7]):::ev --> G1{Usuário ou\nSecretário?}:::gw

    G1 -- Usuário --> S1[Aplica filtro por perfil\ne vínculo ativo RNN01]:::sis
    S1 --> U1[Aplica filtros adicionais\ncategoria, pró-reitoria, prazo]:::u
    U1 --> G2{Edital com prazo\n< 7 dias? RNN02}:::gw
    G2 -- Sim --> S2[Banner URGENTE\ne-mail aos elegíveis]:::sis
    G2 -- Não --> G3{Orientador com\nárea cadastrada? RNN04}:::gw
    S2 --> G3
    G3 -- Sim --> S3[Entrega editais da área\nseparados do informe geral]:::sis
    G3 -- Não --> S4[Salva preferências de filtro\npara próxima sessão RNN03]:::sis
    S3 --> S4
    S4 --> G4{Inscrição em\nevento pelo card?}:::gw
    G4 -- Sim --> UC24[Inscrição via card → UC24 / D4b]:::sis
    G4 -- Não --> F1([Fim — feed consultado]):::ev

    G1 -- Secretário --> G5{Setor da publicação =\nsetor vinculado? RNN05}:::gw
    G5 -- Não --> EX1[Bloqueia publicação]:::exc --> F2([Fim — publicação bloqueada]):::ev
    G5 -- Sim --> S5[Publica edital, aviso,\ncomunicado ou resultado]:::sec
    S5 --> F3([Fim — publicação no feed]):::ev
```

**Diagrama original (Antônio Lô):**

![D5 — Noticiário e Oportunidades](../uploads/dfi-d5-noticiario.png)

**Pontos de decisão e exceções:**

- **Decisões:** edital com prazo inferior a 7 dias (`RNN02`); orientador com área cadastrada (`RNN04`); secretário publicando dentro do próprio setor (`RNN05`).
- **Entrada/saída:** filtros adicionais de categoria, pró-reitoria e prazo; saída — banner URGENTE com notificação por e-mail aos elegíveis e preferências salvas para a próxima sessão (`RNN03`).
- **Exceção e alternativa:** tentativa de publicação fora do setor vinculado → bloqueada; inscrição em evento pelo card → redireciona ao Diagrama 4b (US25, prioridade Could).

---

## Referências Cruzadas

| Artefato | Link |
|---|---|
| Especificação detalhada de cada UC | [Casos de Uso Descritivos](pesquisa/casos-de-uso-descritivos) |
| Diagrama UML de casos de uso | [Diagrama de Casos de Uso](pesquisa/diagrama-casos-de-uso) |
| Processos BPMN originais | [BPMN e Rastreabilidade](pesquisa/bpmn-rastreabilidade) |
| Rastreabilidade diagrama ↔ US ↔ UC | [Matriz de Rastreabilidade](pesquisa/matriz-rastreabilidade) |
