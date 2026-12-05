# Casos de Uso Descritivos

> Promessa 03 — Entregável: Especificação de Casos de Uso · v1.0 · 2026  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos / IHC — UFCA

---

## Índice por Pacote

| Pacote | Casos de Uso |
|---|---|
| A — Autenticação e Perfil | UC01 · UC02 · UC03 · UC04 |
| B — Assistente com IA | UC05 · UC06 · UC07 · UC08 |
| C — Gestão de Vínculos | UC09 · UC10 · UC11 · UC12 · UC13 · UC14 · UC15 · UC16 |
| D — Gestão de Eventos | UC17 · UC18 · UC19 · UC20 · UC21 |
| E — Noticiário e Oportunidades | UC22 · UC23 · UC24 · UC25 |

**Relações principais:**  
UC05 →`«include»`→ UC06 (escalonamento) · UC18 →`«include»`→ UC19 →`«include»`→ UC20  
UC24 →`«include»`→ UC18 · UC22 →`«extend»`→ UC25

---

## Pacote A — Autenticação e Perfil

Casos de uso comuns a todos os perfis, referentes ao acesso ao sistema e à gestão do perfil do usuário.

---

### UC01 — Autenticar-se no Sistema

**Objetivo:** Permitir que o usuário obtenha acesso autenticado ao sistema usando suas credenciais institucionais.

| | |
|---|---|
| **Ator principal** | Usuário Autenticado (qualquer perfil) |
| **Atores secundários** | — |
| **Pré-condições** | E-mail institucional válido (@ufca.edu.br) e senha cadastrada |
| **Pós-condições** | Sessão autenticada criada; usuário direcionado ao Dashboard Geral (T2) com perfil, vínculos ativos e prazos carregados |

**Fluxo Principal**

1. O usuário acessa a tela de Login (T1).
2. O usuário informa e-mail institucional e senha.
3. O usuário aciona o botão ENTRAR.
4. O sistema valida as credenciais.
5. O sistema carrega o perfil, os vínculos ativos e os prazos do usuário.
6. O sistema direciona o usuário ao Dashboard Geral (T2).

**Fluxos de Exceção**

- **FE1** (passo 4) — Credenciais inválidas: o sistema exibe mensagem de erro e mantém o usuário em T1, oferecendo o link de recuperação de senha (→ UC02).

**Regras Associadas:** `RNF-SEG-01` · `RNF-SEG-02`

---

### UC02 — Recuperar Senha

**Objetivo:** Permitir que o usuário redefina a senha esquecida sem depender de atendimento manual.

| | |
|---|---|
| **Ator principal** | Usuário Autenticado |
| **Atores secundários** | Sistema de E-mail |
| **Pré-condições** | E-mail institucional cadastrado no sistema |
| **Pós-condições** | Nova senha definida; usuário consegue autenticar-se normalmente (→ UC01) |

**Fluxo Principal**

1. Na tela de Login (T1), o usuário aciona o link "Esqueci minha senha".
2. O sistema solicita o e-mail institucional.
3. O sistema envia um link de redefinição por e-mail.
4. O usuário acessa o link recebido e define uma nova senha.
5. O sistema confirma a alteração e retorna o usuário à tela de Login.

**Fluxos de Exceção**

- **FE1** (passo 2) — E-mail não cadastrado: o sistema exibe mensagem genérica de confirmação de envio, sem revelar se o e-mail existe na base (mitigação contra enumeração de contas).
- **FE2** (passo 4) — Link expirado: o sistema informa a expiração e oferece o reenvio de um novo link.

**Regras Associadas:** `RNF-SEG-01` · `RNF-SEG-04`

---

### UC03 — Encerrar Sessão

**Objetivo:** Permitir o encerramento controlado — manual ou automático — de uma sessão autenticada.

| | |
|---|---|
| **Ator principal** | Usuário Autenticado |
| **Atores secundários** | — |
| **Pré-condições** | Usuário autenticado no sistema |
| **Pós-condições** | Sessão invalidada; usuário redirecionado à tela de Login (T1) |

**Fluxo Principal**

1. O usuário aciona a opção "Sair", disponível em qualquer tela do sistema.
2. O sistema invalida o token de sessão.
3. O sistema redireciona o usuário à tela de Login (T1).

**Fluxos Alternativos**

- **FA1** (disparado pelo sistema) — Sessão inativa por mais de 30 minutos é encerrada automaticamente (`RNF-SEG-05`); ao retomar a interação, o sistema exibe mensagem informando o encerramento por inatividade.

**Regras Associadas:** `RNF-SEG-05` · `RNF-SEG-06`

---

### UC04 — Pré-preencher Perfil via SIGAA

**Objetivo:** Reduzir o preenchimento manual de dados cadastrais, aproveitando informações já existentes no SIGAA.

| | |
|---|---|
| **Ator principal** | Estudante de Graduação |
| **Atores secundários** | SIGAA (sistema externo) |
| **Pré-condições** | Usuário autenticado (→ UC01) · Integração institucional com o SIGAA disponível |
| **Pós-condições** | Perfil exibe curso, matrícula e vínculo pré-preenchidos a partir do SIGAA |

**Fluxo Principal**

1. O usuário acessa a tela de edição de perfil.
2. O sistema consulta o SIGAA com os dados de matrícula do usuário.
3. O SIGAA retorna curso, período e situação de matrícula.
4. O sistema preenche automaticamente os campos correspondentes do perfil.
5. O usuário revisa e confirma os dados apresentados.

**Fluxos de Exceção**

- **FE1** (passo 2) — SIGAA indisponível ou integração não configurada: o sistema mantém o preenchimento manual e informa que a sincronização automática não está disponível.
- **FE2** (passo 3) — Matrícula não localizada ou dado divergente: o sistema exibe um alerta e mantém os campos em branco para preenchimento manual.

**Regras Associadas:** `RNA07`

---

## Pacote B — Assistente com IA

Casos de uso da interação em linguagem natural com o assistente, incluindo os caminhos de escalonamento ao secretário de setor quando o assistente não consegue responder com confiança suficiente.

---

### UC05 — Interagir com o Assistente com IA

**Objetivo:** Permitir que o usuário obtenha respostas institucionais confiáveis ou execute ações no sistema por meio de linguagem natural.

| | |
|---|---|
| **Ator principal** | Usuário Autenticado |
| **Atores secundários** | Secretário de Setor (recebe escalonamentos — ver UC06) |
| **Pré-condições** | Usuário autenticado (→ UC01) |
| **Pós-condições** | Usuário recebe resposta com fonte citada, ou ação executada com confirmação visual |

**Fluxo Principal**

1. O usuário abre o Assistente com IA (T3).
2. O usuário digita uma dúvida ou comando em linguagem natural.
3. O sistema identifica se a entrada é uma pergunta informativa ou um comando de ação.
4. [Pergunta] O sistema identifica o domínio institucional (PRAE/PRPI/PROEX/PROCULT/PROGRAD) e consulta a base de conhecimento.
5. O sistema retorna a resposta citando a fonte (setor, edital ou regulamento de origem), em até 3–5 segundos.

**Fluxos Alternativos**

- **FA1** (passo 3, entrada é comando de ação) — O sistema verifica sessão válida e vínculo ativo (`RNI04`); se válido, executa a ação solicitada (criar tarefa, mover card do kanban, registrar horas) e exibe confirmação visual em até 1 segundo.

**Fluxos de Exceção**

- **FE1** (passo 4) — Domínio não reconhecido (`RNI01`): o sistema informa o limite de atuação, sugere o canal correto e registra a dúvida no painel do secretário do setor mais provável (→ UC06).
- **FE2** (passo 5) — Confiança da resposta inferior a 80% (`RNI02`): o sistema cria protocolo de escalonamento com o histórico completo e direciona ao secretário (→ UC06).
- **FE3** (FA1) — Sessão inválida ou sem vínculo ativo (`RNI04`): o sistema bloqueia a execução e exibe mensagem explicativa.

**Regras Associadas:** `RNI01` · `RNI02` · `RNI03` · `RNI04` · `RNF-DES-02`

---

### UC06 — Escalonar Dúvida ao Secretário

**Objetivo:** Garantir que dúvidas não resolvidas pelo assistente cheguem ao secretário correto, com contexto completo, sem exigir que o usuário repita a explicação.

| | |
|---|---|
| **Ator principal** | Usuário Autenticado (indiretamente, via UC05) |
| **Atores secundários** | Secretário de Setor |
| **Pré-condições** | UC05 em andamento · Domínio não reconhecido (`RNI01`) ou confiança < 80% (`RNI02`) |
| **Pós-condições** | Protocolo criado no painel do secretário responsável com histórico completo; usuário recebe número de protocolo |

**Fluxo Principal**

1. O sistema identifica que a dúvida não pode ser respondida com confiança suficiente ou está fora do domínio.
2. O sistema gera um protocolo de atendimento com o histórico completo da conversa.
3. O sistema associa o protocolo ao setor responsável.
4. O sistema exibe o número de protocolo ao usuário.
5. O Secretário de Setor recebe o protocolo em seu painel, com contexto completo, sem necessidade de nova explicação.

**Regras Associadas:** `RNI01` · `RNI02` · `RNI05`

---

### UC07 — Consultar Relatório de Dúvidas Frequentes

**Objetivo:** Permitir que o secretário de setor identifique padrões de dúvidas recorrentes para atualizar a base de conhecimento e reduzir escalonamentos futuros.

| | |
|---|---|
| **Ator principal** | Secretário de Setor |
| **Atores secundários** | — |
| **Pré-condições** | Autenticado com perfil Secretário de Setor · Existem interações registradas no período consultado |
| **Pós-condições** | Relatório consolidado das dúvidas mais frequentes exibido ou exportado |

**Fluxo Principal**

1. O secretário acessa o painel administrativo do setor.
2. O secretário seleciona a opção "Relatório de dúvidas frequentes".
3. O sistema agrega as interações do assistente e os protocolos escalados do setor no período selecionado.
4. O sistema exibe o relatório agrupado por tema/domínio, com contagem de ocorrências.

**Fluxos de Exceção**

- **FE1** (passo 3) — Nenhuma interação no período: o sistema informa ausência de dados.

**Regras Associadas:** `RNI02` (protocolos por baixa confiança alimentam este relatório)

---

### UC08 — Visualizar Tutorial Contextual do Assistente

**Objetivo:** Orientar o estudante calouro sobre o uso do assistente e a navegação do sistema logo no primeiro acesso.

| | |
|---|---|
| **Ator principal** | Estudante de Graduação |
| **Atores secundários** | — |
| **Pré-condições** | Primeiro acesso do usuário ao Assistente com IA (T3) |
| **Pós-condições** | Usuário compreende as principais formas de interação; preferência "tutorial já visto" salva no perfil |

**Fluxo Principal**

1. O sistema detecta que é o primeiro acesso ao Assistente com IA.
2. O sistema exibe sequência de dicas contextuais sobre como formular perguntas e comandos.
3. O usuário navega pelas dicas ou as dispensa.
4. O sistema marca o tutorial como concluído no perfil do usuário.

**Fluxos Alternativos**

- **FA1** — O usuário pode reabrir o tutorial manualmente pelo menu de ajuda, a qualquer momento.

**Regras Associadas:** `RNF-USA-01`

---

## Pacote C — Gestão de Vínculos

O pacote mais extenso do sistema: cobre o ciclo completo de bolsas, estágios e projetos de extensão — lançamento e aprovação de relatórios, kanban de tarefas, dashboard de pendências, canal de comunicação orientador–bolsista e prorrogação de prazo.

---

### UC09 — Registrar e Enviar Relatório Mensal de Atividades

**Objetivo:** Permitir que o bolsista registre e envie suas atividades para aprovação do orientador, mantendo o vínculo em conformidade.

| | |
|---|---|
| **Ator principal** | Bolsista / Estagiário / Extensionista |
| **Atores secundários** | Sistema de E-mail (alerta de prazo) |
| **Pré-condições** | Usuário autenticado com vínculo ativo · Data do lançamento dentro do período de vigência do vínculo |
| **Pós-condições** | Lançamento registrado; relatório mensal enviado para aprovação do orientador (habilita UC10) |

**Fluxo Principal**

1. O bolsista acessa o Dashboard do Bolsista (T4).
2. O bolsista abre o formulário de nova atividade.
3. O bolsista preenche data (podendo ser retroativa, dentro da vigência), horas, categoria e descrição.
4. O sistema valida se a data está dentro do período de vigência do vínculo (`RNA01`).
5. O sistema valida se o campo de horas foi preenchido com valor maior que zero (`RNA03`/US39).
6. O bolsista envia o relatório mensal para aprovação.
7. O sistema aguarda a aprovação formal do orientador antes de computar as horas (`RNA02`) — ver UC10.

**Fluxos Alternativos**

- **FA1** (disparado pelo sistema) — O bolsista recebe alerta por e-mail 3 dias antes do prazo do relatório mensal, disparado pelo Sistema de E-mail — nunca pelo assistente (`RNI05`).

**Fluxos de Exceção**

- **FE1** (passo 4) — Data fora da vigência (`RNA01`): o sistema rejeita o lançamento com a mensagem "Data fora do período do vínculo".
- **FE2** (passo 5) — Horas vazias ou iguais a zero (`RNA03`/US39): o sistema bloqueia o envio, destaca o campo e exibe mensagem descritiva.

**Regras Associadas:** `RNA01` · `RNA02` · `RNA03` · `RNF-DES-01`

---

### UC10 — Aprovar ou Devolver Relatório de Atividades

**Objetivo:** Permitir que o orientador valide formalmente as atividades registradas pelo bolsista antes que as horas sejam computadas.

| | |
|---|---|
| **Ator principal** | Orientador / Supervisor |
| **Atores secundários** | Sistema de E-mail |
| **Pré-condições** | Ao menos um relatório mensal enviado e pendente de aprovação (→ UC09) |
| **Pós-condições** | Aprovação: PDF gerado em até 5 min (`RNA04`) e bolsista notificado por e-mail · Devolução: relatório retorna ao bolsista para correção (→ UC11) |

**Fluxo Principal**

1. O orientador acessa o Dashboard do Orientador (T5) e visualiza os relatórios pendentes.
2. O orientador analisa o relatório de um bolsista.
3. O orientador aprova o relatório.
4. O sistema gera o PDF do relatório automaticamente em até 5 minutos (`RNA04`).
5. O sistema envia e-mail de confirmação ("relatório aprovado") ao bolsista.

**Fluxos Alternativos**

- **FA1** (passo 3) — Devolver relatório: o orientador escreve uma observação; o sistema exige mínimo de 20 caracteres (`RNA05`), bloqueando o envio com contador visível; ao confirmar, o sistema notifica o bolsista por e-mail (→ UC11).

**Regras Associadas:** `RNA02` · `RNA04` · `RNA05`

---

### UC11 — Corrigir e Reenviar Relatório Devolvido

**Objetivo:** Permitir que o bolsista corrija um relatório devolvido pelo orientador e o reenvie para nova avaliação.

| | |
|---|---|
| **Ator principal** | Bolsista / Estagiário / Extensionista |
| **Atores secundários** | — |
| **Pré-condições** | Relatório devolvido pelo orientador com observação (→ UC10) |
| **Pós-condições** | Relatório corrigido reenviado para nova aprovação (retorna a UC10), fechando o laço de revisão |

**Fluxo Principal**

1. O bolsista recebe e visualiza a observação de devolução registrada no relatório.
2. O bolsista corrige os lançamentos apontados na observação.
3. O bolsista reenvia o relatório para aprovação.
4. O sistema submete novamente o relatório ao orientador (retorna ao passo 1 de UC10).

**Regras Associadas:** `RNA05`

---

### UC12 — Criar Tarefa no Kanban do Projeto

**Objetivo:** Permitir que o orientador atribua atividades estruturadas a um bolsista por meio do kanban do projeto.

| | |
|---|---|
| **Ator principal** | Orientador / Supervisor |
| **Atores secundários** | — |
| **Pré-condições** | Autenticado com perfil Orientador · Ao menos um vínculo ativo sob sua orientação |
| **Pós-condições** | Nova tarefa criada na coluna "A fazer" do kanban, atribuída ao bolsista, com prazo e categoria |

**Fluxo Principal**

1. O orientador acessa o kanban do projeto.
2. O orientador cria uma nova tarefa informando título, descrição, responsável, prazo e categoria.
3. O sistema registra a tarefa na coluna "A fazer" e no histórico de alterações.
4. O bolsista responsável visualiza a nova tarefa em seu kanban (→ UC13).

**Regras Associadas:** `RNA08`

---

### UC13 — Atualizar e Comentar Progresso de Tarefas

**Objetivo:** Permitir que o bolsista mantenha o kanban do projeto refletindo o andamento real de suas atividades.

| | |
|---|---|
| **Ator principal** | Bolsista / Estagiário / Extensionista |
| **Atores secundários** | — |
| **Pré-condições** | Ao menos uma tarefa atribuída ao bolsista (→ UC12) |
| **Pós-condições** | Status da tarefa atualizado (A fazer → Em andamento → Em revisão → Concluído); comentário registrado no histórico, quando aplicável |

**Fluxo Principal**

1. O bolsista acessa o kanban do projeto em seu Dashboard (T4).
2. O bolsista move o card da tarefa para a coluna correspondente ao novo status.
3. O sistema registra a alteração no histórico da tarefa, com data e responsável.

**Fluxos Alternativos**

- **FA1** — Comentar em card: o bolsista adiciona um comentário de progresso ao card sem necessariamente mudar o status; o sistema registra o comentário no histórico.

**Regras Associadas:** Histórico obrigatório de alterações (Documentação Consolidada § 4.2)

---

### UC14 — Consultar Dashboard de Vínculos e Pendências

**Objetivo:** Dar visibilidade consolidada do status de relatórios e tarefas de todos os vinculados sob responsabilidade do ator, sem cobrança manual individual.

| | |
|---|---|
| **Ator principal** | Orientador / Supervisor · Secretário de Setor |
| **Atores secundários** | Sistema de E-mail |
| **Pré-condições** | Autenticado com perfil Orientador ou Secretário de Setor |
| **Pós-condições** | Lista de vinculados com badge de status por pendência |

**Fluxo Principal**

1. O ator acessa o dashboard de vínculos (T5 para orientador; painel de setor para secretário).
2. O sistema exibe contadores agregados (orientandos/bolsistas, pendentes) e lista com badge verde/vermelho por vinculado.
3. O ator filtra a lista por status de relatório, quando necessário.

**Fluxos Alternativos**

- **FA1** (disparado pelo sistema) — Quando um bolsista fica sem lançamento de atividade por 7 dias corridos, o sistema envia e-mail ao orientador com nome, vínculo e data do último registro, repetindo semanalmente enquanto a inatividade persistir (US10).

**Regras Associadas:** `RNA02` · Regra de alerta de inatividade (US10, Documentação Consolidada § 4.2)

---

### UC15 — Comunicar-se pelo Canal Orientador–Bolsista

**Objetivo:** Oferecer um canal de comunicação formal e rastreável entre orientador e bolsista, substituindo o uso de aplicativos de mensagens de terceiros para esse fim.

| | |
|---|---|
| **Ator principal** | Bolsista / Estagiário / Extensionista · Orientador / Supervisor |
| **Atores secundários** | — |
| **Pré-condições** | Vínculo ativo entre as partes |
| **Pós-condições** | Mensagem registrada e visível no histórico do canal para ambas as partes |

**Fluxo Principal**

1. O usuário (bolsista ou orientador) acessa o canal de mensagens a partir de T4 ou T5.
2. O usuário escreve e envia uma mensagem.
3. O sistema registra a mensagem no histórico do canal, associado ao vínculo.
4. A outra parte visualiza a mensagem em sua próxima visita ao canal.

**Regras Associadas:** `RNA09`

---

### UC16 — Solicitar Prorrogação de Relatório Expirado

**Objetivo:** Permitir que o bolsista solicite formalmente mais tempo para regularizar um relatório cujo prazo já expirou, evitando bloqueio indefinido do vínculo.

| | |
|---|---|
| **Ator principal** | Bolsista / Estagiário / Extensionista |
| **Atores secundários** | Secretário de Setor (PROEX) |
| **Pré-condições** | Prazo do relatório mensal já expirado |
| **Pós-condições** | Protocolo de prorrogação criado e encaminhado à ProEx; relatório permanece bloqueado até resposta institucional |

**Fluxo Principal**

1. O bolsista tenta acessar um relatório cujo prazo está expirado.
2. O sistema identifica a expiração e oferece a opção "Solicitar prorrogação".
3. O bolsista confirma a solicitação.
4. O sistema gera um protocolo automático e o encaminha à ProEx (`RNA06`).
5. O relatório permanece bloqueado até a resposta institucional.

**Regras Associadas:** `RNA06`

---

## Pacote D — Gestão de Eventos

Cobre o ciclo completo de um evento institucional, da criação pelo organizador até a emissão do certificado ao participante.

---

### UC17 — Criar e Publicar Evento Institucional

**Objetivo:** Permitir que o organizador cadastre um evento e o disponibilize para inscrição, sem depender de Google Forms ou planilhas.

| | |
|---|---|
| **Ator principal** | Organizador de Eventos |
| **Atores secundários** | — |
| **Pré-condições** | Autenticado com perfil Organizador de Eventos |
| **Pós-condições** | Evento publicado na agenda institucional e no feed do Noticiário, disponível para inscrição (habilita UC18) |

**Fluxo Principal**

1. O organizador acessa a Gestão de Eventos (T6) e inicia a criação de um novo evento.
2. O organizador informa título, data, local, capacidade e trilhas (quando aplicável).
3. O sistema valida a existência de conflito de sala/horário com outros eventos.
4. O sistema publica o evento na agenda institucional e no feed do Noticiário.

**Fluxos de Exceção**

- **FE1** (passo 3) — Conflito de sala/horário detectado: o sistema bloqueia a publicação e exibe mensagem de conflito, mantendo o formulário disponível para correção.

**Regras Associadas:** `RNE01`–`RNE05` (aplicadas nas fases seguintes de inscrição e certificação)

---

### UC18 — Inscrever-se em Evento

**Objetivo:** Permitir que um participante garanta sua vaga em um evento institucional, com controle automático de capacidade.

| | |
|---|---|
| **Ator principal** | Estudante (Participante) |
| **Atores secundários** | Sistema de E-mail |
| **Pré-condições** | Evento publicado e com inscrições abertas (→ UC17) |
| **Pós-condições** | Sucesso: inscrição confirmada com QR Code individual gerado · Sem vaga: participante posicionado na lista de espera |

**Fluxo Principal**

1. O participante acessa a Gestão de Eventos (T6) e seleciona um evento.
2. O participante escolhe o tipo de participação (ouvinte, apresentador ou voluntário).
3. O sistema verifica a disponibilidade de vagas (`RNE02`).
4. O sistema confirma a inscrição e gera um QR Code individual e intransferível (`RNE01`).

**Fluxos Alternativos**

- **FA1** (passo 3, sem vagas) — Lista de espera: o sistema posiciona o participante na lista e exibe sua posição; quando uma vaga é liberada por desistência, o próximo da fila tem até 48h para confirmar (`RNE03`); sem confirmação, a vaga passa ao próximo.

**Regras Associadas:** `RNE01` · `RNE02` · `RNE03`

---

### UC19 — Realizar Check-in de Participante via QR Code

**Objetivo:** Registrar a presença do participante no dia do evento, habilitando a emissão futura do certificado.

| | |
|---|---|
| **Ator principal** | Organizador de Eventos (ou voluntário designado) |
| **Atores secundários** | — |
| **Pré-condições** | Participante com inscrição confirmada e QR Code válido (→ UC18) · Evento em andamento |
| **Pós-condições** | Presença registrada em tempo real; painel do organizador atualizado; QR Code inativado |

**Fluxo Principal**

1. No dia do evento, o voluntário/organizador lê o QR Code do participante na entrada.
2. O sistema verifica se o QR Code já foi utilizado.
3. O sistema registra a presença em tempo real e atualiza o painel do organizador, incluindo o contador de check-ins por trilha.
4. O sistema inativa o QR Code, impedindo nova leitura.

**Fluxos Alternativos**

- **FA1** — Leitura offline: o dispositivo funciona sem conexão à internet e sincroniza os check-ins automaticamente ao reconectar.

**Fluxos de Exceção**

- **FE1** (passo 2) — QR Code já utilizado: o sistema rejeita a leitura e exibe alerta de tentativa de reutilização.

**Regras Associadas:** `RNE01` · `RNE04` · `RNF-DES-06`

---

### UC20 — Emitir e Baixar Certificado de Participação

**Objetivo:** Disponibilizar automaticamente o certificado de participação ao final do evento, sem necessidade de solicitação manual.

| | |
|---|---|
| **Ator principal** | Estudante (Participante) |
| **Atores secundários** | Sistema de E-mail |
| **Pré-condições** | Presença confirmada por check-in (→ UC19) · Evento encerrado |
| **Pós-condições** | Certificado em PDF disponível no painel do participante, com o tipo de participação no texto |

**Fluxo Principal**

1. Ao final do evento, o sistema verifica quais participantes tiveram presença confirmada (`RNE04`).
2. O sistema gera automaticamente o certificado em PDF para cada participante presente, incluindo o tipo de participação selecionado na inscrição (`RNE05`).
3. O sistema disponibiliza o certificado no painel do participante e envia notificação por e-mail.
4. O participante acessa e baixa o certificado.

**Fluxos de Exceção**

- **FE1** (passo 1) — Participante sem check-in registrado: o certificado não é gerado (`RNE04`).

**Regras Associadas:** `RNE04` · `RNE05`

---

### UC21 — Consultar Painel Estratégico do Evento

**Objetivo:** Dar ao organizador visibilidade em tempo real sobre a taxa de presença e o desempenho do evento, com possibilidade de exportação dos dados.

| | |
|---|---|
| **Ator principal** | Organizador de Eventos |
| **Atores secundários** | — |
| **Pré-condições** | Evento criado (→ UC17) · Evento em andamento ou encerrado |
| **Pós-condições** | Organizador visualiza indicadores consolidados (inscritos, presentes, taxa por trilha) e pode exportar em CSV |

**Fluxo Principal**

1. O organizador acessa o painel estratégico do evento.
2. O sistema exibe contadores em tempo real de check-ins confirmados por trilha.
3. O organizador solicita a exportação dos dados.
4. O sistema gera um arquivo CSV com os indicadores do evento.

**Regras Associadas:** `RNF-DES-01`

---

## Pacote E — Noticiário e Oportunidades

Cobre o consumo do feed institucional personalizado e a publicação de conteúdo pelo secretário de setor.

---

### UC22 — Consultar Feed Personalizado de Oportunidades

**Objetivo:** Manter o usuário informado sobre editais, eventos e oportunidades relevantes ao seu perfil, sem precisar visitar múltiplos sites institucionais.

| | |
|---|---|
| **Ator principal** | Usuário Autenticado |
| **Atores secundários** | Sistema de E-mail |
| **Pré-condições** | Usuário autenticado (→ UC01) |
| **Pós-condições** | Feed filtrado por perfil e vínculo ativo exibido, com editais urgentes em destaque |

**Fluxo Principal**

1. O usuário acessa o Noticiário e Oportunidades (T7).
2. O sistema aplica automaticamente o filtro por perfil e vínculo ativo (`RNN01`).
3. O usuário pode aplicar filtros adicionais (categoria, pró-reitoria, prazo).
4. O sistema verifica se algum edital exibido tem prazo inferior a 7 dias.
5. O sistema destaca esses editais com banner "URGENTE" e envia notificação por e-mail aos estudantes elegíveis (`RNN02`).

**Fluxos Alternativos**

- **FA1** (passo 3) — Orientador com área de pesquisa/extensão cadastrada: editais relevantes da área são entregues separados do informe geral (`RNN04`).
- **FA2** — Preferências de filtro aplicadas são salvas automaticamente para a próxima sessão (`RNN03`) — ver UC25.

**Regras Associadas:** `RNN01` · `RNN02` · `RNN03` · `RNN04`

---

### UC23 — Publicar Edital ou Notícia no Feed do Setor

**Objetivo:** Permitir que o secretário de setor mantenha o feed institucional atualizado com editais, avisos e resultados de processos.

| | |
|---|---|
| **Ator principal** | Secretário de Setor |
| **Atores secundários** | Sistema de E-mail |
| **Pré-condições** | Autenticado com perfil Secretário de Setor |
| **Pós-condições** | Publicação visível no feed do setor vinculado à conta do secretário |

**Fluxo Principal**

1. O secretário acessa a área de publicação do feed.
2. O secretário redige a publicação (edital, aviso, comunicado ou resultado) e informa o prazo, quando aplicável.
3. O sistema verifica se a publicação está restrita ao setor vinculado à conta do secretário (`RNN05`).
4. O sistema publica o conteúdo no feed do setor.

**Fluxos de Exceção**

- **FE1** (passo 3) — Tentativa de publicar fora do setor vinculado: o sistema bloqueia a publicação (`RNN05`).

**Regras Associadas:** `RNN05`

---

### UC24 — Inscrever-se em Evento pelo Card do Feed

**Objetivo:** Permitir que o usuário se inscreva em um evento diretamente a partir do feed, sem sair da tela de navegação.

| | |
|---|---|
| **Ator principal** | Estudante de Graduação |
| **Atores secundários** | — |
| **Pré-condições** | Usuário consultando o feed (→ UC22) · Card de evento exibido no feed |
| **Pós-condições** | Inscrição realizada com o mesmo resultado de UC18 |

**Fluxo Principal**

1. O usuário visualiza um card de evento no feed personalizado.
2. O usuário aciona o botão de inscrição diretamente no card.
3. O sistema executa o mesmo fluxo de UC18 — Inscrever-se em Evento, sem navegar para a tela de Gestão de Eventos.

**Regras Associadas:** `RNE01` · `RNE02` (herdadas de UC18)

---

### UC25 — Configurar Preferências de Notificação e Filtros

**Objetivo:** Permitir que o usuário controle quais categorias de conteúdo e notificação deseja receber, evitando sobrecarga de informação irrelevante.

| | |
|---|---|
| **Ator principal** | Usuário Autenticado |
| **Atores secundários** | — |
| **Pré-condições** | Usuário autenticado (→ UC01) |
| **Pós-condições** | Preferências de filtro e notificação salvas no perfil, aplicadas automaticamente nas próximas sessões |

**Fluxo Principal**

1. O usuário acessa as configurações de notificação e filtros do feed.
2. O usuário seleciona as categorias de interesse e os canais de notificação desejados.
3. O sistema salva as preferências no perfil do usuário (`RNN03`).
4. Nas próximas sessões, o feed e as notificações por e-mail respeitam as preferências salvas.

**Regras Associadas:** `RNN03`

---

## Pacote F — Administração do Sistema

Casos de uso exclusivos do Administrador Geral, cobrindo o ciclo de vida de contas, a auditoria de ações críticas e a configuração de parâmetros globais da plataforma.

---

### UC26 — Gerenciar Usuários e Permissões

**Objetivo:** Permitir que o Administrador Geral crie, edite, desative ou remova contas de usuário e atribua perfis de acesso.

| | |
|---|---|
| **Ator principal** | Administrador Geral |
| **Atores secundários** | — |
| **Pré-condições** | Autenticado como Administrador Geral |
| **Pós-condições** | Conta criada, atualizada ou desativada; alteração registrada no log de auditoria (→ UC27) |

**Fluxo Principal**

1. O Administrador acessa a tela de gestão de usuários.
2. O Administrador localiza o usuário por nome, matrícula ou perfil.
3. O Administrador edita dados cadastrais e/ou atribui ou remove perfis de acesso.
4. O sistema valida as alterações e solicita confirmação.
5. O sistema salva as alterações e registra a ação no log (`RNAdm01`).

**Fluxos Alternativos**

- **FA1** (passo 2) — Usuário não localizado: o Administrador cria nova conta informando CPF, nome e e-mail institucional; o sistema gera credenciais e envia e-mail de ativação.

**Fluxos de Exceção**

- **FE1** (passo 3) — Remoção da única conta Administrador ativa: bloqueada com mensagem "Deve existir ao menos um Administrador Geral ativo no sistema".

**Regras Associadas:** `RNAdm01`

---

### UC27 — Consultar Logs de Auditoria do Sistema

**Objetivo:** Fornecer ao Administrador Geral visibilidade sobre ações críticas realizadas na plataforma, com possibilidade de exportação para conformidade.

| | |
|---|---|
| **Ator principal** | Administrador Geral |
| **Atores secundários** | — |
| **Pré-condições** | Autenticado como Administrador Geral |
| **Pós-condições** | Log exibido com filtros aplicados; exportação gerada se solicitada |

**Fluxo Principal**

1. O Administrador acessa o painel de auditoria.
2. O Administrador filtra por período, tipo de ação (login · aprovação · publicação · alteração de permissão) ou usuário.
3. O sistema exibe a lista de registros com timestamp, ator, tipo e descrição.
4. O Administrador exporta os registros em CSV se necessário.

**Regras Associadas:** `RNAdm02`

---

### UC28 — Configurar Parâmetros Globais do Sistema

**Objetivo:** Permitir que o Administrador Geral ajuste configurações técnicas globais sem necessidade de deploy.

| | |
|---|---|
| **Ator principal** | Administrador Geral |
| **Atores secundários** | — |
| **Pré-condições** | Autenticado como Administrador Geral |
| **Pós-condições** | Parâmetros atualizados; alteração registrada no log de auditoria |

**Fluxo Principal**

1. O Administrador acessa as configurações do sistema.
2. O Administrador edita parâmetros: URL do SIGAA, credenciais SMTP, intervalos de alerta D-3 e de inatividade, limites de tamanho de arquivo.
3. O sistema exibe modal de confirmação com resumo das mudanças (`RNAdm03`).
4. O Administrador confirma; o sistema aplica e registra no log.

**Fluxos de Exceção**

- **FE1** (passo 2) — Parâmetro inválido (URL malformada, credencial SMTP incorreta): sistema bloqueia o salvamento e destaca o campo com mensagem de erro.

**Regras Associadas:** `RNAdm03`

---

## Referências Cruzadas

| Regra | Descrita em |
|---|---|
| `RNI01`–`RNI05` | Regras do Assistente com IA — [Regras de Negócio e RNF](pesquisa/regras-rnf) |
| `RNA01`–`RNA09` | Regras de Gestão de Vínculos e Integrações — [Regras de Negócio e RNF](pesquisa/regras-rnf) |
| `RNAdm01`–`RNAdm03` | Regras de Administração do Sistema — [Regras de Negócio e RNF](pesquisa/regras-rnf) |
| `RNE01`–`RNE05` | Regras de Gestão de Eventos — [Regras de Negócio e RNF](pesquisa/regras-rnf) |
| `RNN01`–`RNN05` | Regras do Noticiário — [Regras de Negócio e RNF](pesquisa/regras-rnf) |
| `RNF-*` | Requisitos Não Funcionais — [Regras de Negócio e RNF](pesquisa/regras-rnf) |
| Diagrama UML dos pacotes | [Diagrama de Casos de Uso](pesquisa/diagrama-casos-de-uso) |
| Rastreabilidade UC ↔ US ↔ BPMN | [Matriz de Rastreabilidade](pesquisa/matriz-rastreabilidade) |
