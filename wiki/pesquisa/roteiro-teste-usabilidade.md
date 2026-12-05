# Roteiro de Teste de Usabilidade — UFCA Connect

> Promessa 06 — Entregável · Antônio Lô · Vinicius Ramon · IHC · UFCA · 2026
> Versão revisada — 12/08/2026, após aplicação da 1ª rodada (10 participantes)

---

## 1. Objetivo do Teste

Avaliar, com usuários reais, a usabilidade do protótipo Hi-Fi do UFCA Connect nos fluxos priorizados pelo projeto (autenticação, assistente com IA, gestão de vínculos, eventos e noticiário), identificando problemas de efetividade, eficiência e satisfação antes da entrega final.

O teste também verifica, na prática, algumas lacunas registradas no Registro de Inconsistências — por exemplo, a ausência de seletor de tipo de participante no fluxo de inscrição em evento (Gap T6) e o destaque URGENTE no noticiário (Gap T7).

---

## 2. Público-Alvo

### 2.1 Perfis de Participante

O protótipo simula cinco perfis de usuário, alinhados às personas já definidas no projeto. Cada participante é associado a um perfil primário.

| Perfil de teste | Persona equivalente | Prioridade | Cobre principalmente |
|---|---|---|---|
| Bolsista / Estagiário / Extensionista | Sakura Haruno | Alta | Kanban, relatório mensal, assistente |
| Orientador / Supervisor | Kakashi Hatake | Alta | Revisão e aprovação de relatórios |
| Estudante de Graduação | Naruto Uzumaki | Alta | Eventos, noticiário, assistente |
| Organizador de Eventos | Tenten | Média | Criação e gestão de eventos |
| Secretário de Setor | Iruka Umino | Média | Painel de acompanhamento, análise de pedidos |

### 2.2 Critérios de Recrutamento

- Preferencialmente estudantes, bolsistas ou docentes da UFCA (ou de outra instituição federal com rotina acadêmica semelhante).
- Diversidade de familiaridade com tecnologia: incluir pelo menos um participante com baixa familiaridade digital (evita viés de confirmação com usuários avançados).
- Nenhum participante deve ter trabalhado diretamente no desenvolvimento do protótipo ou dos artefatos de especificação.
- Participação voluntária, sem remuneração obrigatória (brinde ou lanche simbólico é opcional e não condicionante).
- Idade mínima de 18 anos ou, se menor, com autorização de responsável.

### 2.3 Número de Participantes e Distribuição

Seguindo a heurística clássica de teste de usabilidade qualitativo (cerca de 5 participantes por perfil já revelam a maioria dos problemas):

| Cenário | Nº de participantes | Distribuição sugerida |
|---|---|---|
| Mínimo viável | 5 voluntários | 2 Bolsista · 1 Orientador · 1 Estudante/Evento · 1 livre |
| Ideal | 8 a 10 voluntários | 2–3 Bolsista · 2 Orientador · 2 Estudante/Evento · 1–2 Organizador ou Secretário |

Se o número de voluntários for menor que o mínimo, priorize os perfis Bolsista e Orientador (cobrem o fluxo crítico de relatório mensal).

> **Revisão (1ª rodada):** a distribuição obtida foi 3 Bolsista, 1 Orientador e 6 Estudante/Participante de Evento — os perfis Organizador e Secretário não foram cobertos como primários. Na próxima rodada, recrutar ao menos 1 participante de cada um desses perfis (ver seções 6.4 e 6.5).

---

## 3. Técnicas Utilizadas

O teste é conduzido como um **teste de usabilidade moderado** (presencial ou remoto, com moderador presente em tempo real), combinando as seguintes técnicas:

### 3.1 Observação Direta

O moderador acompanha cada participante em tempo real, sem intervir na execução das tarefas, registrando na Ficha de Observação (seção 9) dados de tempo, erros, resultado e comportamento observado.

### 3.2 Think Aloud (Pensar em Voz Alta)

Cada participante é instruído a verbalizar o que está pensando, procurando e sentindo enquanto realiza as tarefas — o que revela modelos mentais, pontos de confusão e expectativas não atendidas.

### 3.3 Questionário Pós-Tarefa — SEQ (Single Ease Question)

Ao final de cada tarefa, o participante responde a uma única pergunta em escala de 1 (muito difícil) a 7 (muito fácil):

> *"Em uma escala de 1 a 7, sendo 1 muito difícil e 7 muito fácil, como você avalia essa tarefa?"*

### 3.4 Questionário Pós-Teste — SUS (System Usability Scale)

Ao final da sessão, aplica-se o SUS — questionário padronizado de 10 itens (escala Likert de 1 a 5) que gera uma pontuação de 0 a 100. Referências: ≥ 70 = aceitável; ≥ 85 = bom; ≥ 90,9 = excelente (Sauro & Lewis, 2016).

### 3.5 Entrevista Semiestruturada Pós-Teste

Após o questionário, uma conversa breve (5–10 min) explora impressões gerais, pontos de maior frustração, funcionalidades ausentes e sugestões de melhoria (perguntas-guia na seção 8, Passo 6).

---

## 4. Métricas de Avaliação

As métricas seguem os três pilares clássicos de usabilidade (ISO 9241-11): efetividade, eficiência e satisfação.

### 4.1 Efetividade

| Métrica | Como é registrada |
|---|---|
| Taxa de conclusão da tarefa | Classificação em 3 níveis por tarefa: Sucesso / Sucesso com ajuda / Falha |
| Taxa de erro | Nº de cliques em elementos que não levam ao objetivo (anotado na ficha) |
| Taxa de recuperação de erro | Quando o participante erra, ele percebe e corrige sem ajuda do moderador? |

### 4.2 Eficiência

| Métrica | Como é registrada |
|---|---|
| Tempo de tarefa | Cronometrado do início do enunciado até a conclusão (em segundos) |
| Nº de passos/cliques | Comparado ao caminho mínimo possível no protótipo |
| Nº de vezes que pediu ajuda | Quantas vezes o participante perguntou "e agora?" ou "onde fica?" |

> **Revisão (1ª rodada):** o campo de tempo foi preenchido em todas as fichas com a própria faixa-meta (ex.: "até 30s"), em vez do tempo real cronometrado. Na próxima rodada, o moderador deve registrar o valor em segundos (ex.: "18") e preencher a ficha durante a execução de cada tarefa, não ao final da sessão.

### 4.3 Satisfação

| Métrica | Como é registrada |
|---|---|
| SEQ por tarefa | Escala 1–7 aplicada logo após cada tarefa |
| SUS geral | Pontuação 0–100 ao final da sessão (seção 10) |
| Comentários espontâneos (Think Aloud) | Frequência e natureza dos comentários positivos e negativos |

### 4.4 Metas de Referência por Tarefa

As metas abaixo são referências de bom desempenho, não critérios de aprovação/reprovação — servem para destacar tarefas que destoem do esperado.

| Tarefa | Tempo-alvo | Erros-alvo |
|---|---|---|
| T1 — Login | até 30 s | 0 |
| T2 — Consultar prazo no Assistente | até 60 s | 0–1 |
| T3 — Atualizar atividade no Kanban | até 45 s | 0–1 |
| T4 — Redigir e enviar relatório mensal | até 3 min | 0–2 |
| T5 — Revisar e decidir sobre relatório (Orientador) | até 2 min | 0–1 |
| T6 — Inscrever-se em evento | até 90 s | 0–1 |
| T7 — Localizar edital urgente | até 60 s | 0–1 |
| T8 — Ajustar preferências de notificação | até 30 s | 0 |
| T9 — Criar evento (Organizador) | até 2 min | 0–2 |
| T10 — Analisar pedido pendente (Secretário) | até 90 s | 0–1 |

---

## 5. Equipamentos e Materiais Necessários

### 5.1 Equipamentos

- Notebook ou computador com navegador atualizado (Chrome, Firefox, Edge ou Safari).
- Mouse externo — reduz ruído motor nas medições de tempo/erro.
- Segundo monitor ou compartilhamento de tela, para o moderador acompanhar sem "olhar por cima do ombro" do participante.
- Software de gravação de tela e áudio (ex.: OBS Studio, ou gravação nativa do Zoom/Google Meet), mediante consentimento do participante.
- **[Revisado]** Cronômetro dedicado (físico, embutido na ferramenta de gravação, ou de celular) para medir o tempo real de cada tarefa.
- Conexão de internet estável, se o protótipo estiver hospedado online.
- Sala silenciosa e reservada (presencial) ou ambiente remoto tranquilo.

### 5.2 Materiais e Documentos

- Termo de Consentimento Livre e Esclarecido (TCLE) — modelo na seção 11.
- Questionário de perfil pré-teste (idade, curso/função na UFCA, familiaridade com tecnologia e com o SIGAA).
- Roteiro impresso ou digital do moderador (este documento).
- Cartões de tarefa (um por tarefa), com o cenário e o enunciado.
- Ficha de observação (uma por participante) — modelo na seção 9.
- Questionário pós-tarefa (SEQ) — cartão físico com a escala de 1 a 7.
- Questionário pós-teste SUS — modelo na seção 10.
- Guia de perguntas da entrevista pós-teste — seção 8, Passo 6.
- Credenciais de acesso rápido do protótipo (botões "Demo rápido": Sakura, Naruto, Kakashi, Iruka, Tenten).
- Brinde ou lanche simbólico para os voluntários (opcional).

---

## 6. Tarefas do Teste

As tarefas estão organizadas em um bloco comum (aplicado a todos os participantes) e blocos específicos por perfil. Cada participante recebe o bloco comum + o bloco do seu perfil primário. Se houver tempo, pode executar um bloco de perfil secundário.

> **Revisão (1ª rodada):** na próxima rodada, o bloco opcional de segundo perfil deve ser usado preferencialmente para cobrir Organizador e Secretário, que não foram testados como primários.

### 6.0 Bloco Comum — Login (todos os perfis)

| # | Cenário / Contexto | Enunciado | Critério de sucesso |
|---|---|---|---|
| T1 | Você acabou de ouvir falar do UFCA Connect e tem as credenciais de acesso em mãos. | "Acesse a plataforma com os dados fornecidos pelo moderador e chegue ao painel principal." | Chega ao Dashboard sem pedir ajuda; não mais de 1 tentativa de login. |

### 6.1 Bloco Bolsista / Estagiário / Extensionista (persona Sakura)

| # | Cenário / Contexto | Enunciado | Critério de sucesso |
|---|---|---|---|
| T2 | Você está com dúvida sobre até quando pode entregar seu relatório mensal. | "Use o Assistente com IA para descobrir o prazo de entrega do relatório mensal de julho." | Encontra a informação de prazo usando o assistente; SEQ ≥ 5. |
| T3 | Você concluiu a atividade "Análise comparativa dos dados de participação" e precisa atualizar o quadro de tarefas. | "Atualize essa atividade no quadro de tarefas para a coluna Concluído." | Move o card correto para a coluna de concluídas via drag-and-drop; SEQ ≥ 5. |
| T4 | É o fim do mês e seu orientador está esperando seu relatório mensal. | "Redija e envie seu relatório mensal de julho." | Preenche o relato (mín. 20 caracteres), confirma o envio e chega à tela de confirmação. |

> **Revisão (1ª rodada):** os 3 participantes bolsistas que testaram T3 precisaram de dica do moderador para concluir a tarefa — o drag-and-drop do Kanban não foi descoberto espontaneamente. Isso confirma a inconsistência H06 registrada na inspeção. Resultado classificado como "sucesso com ajuda"; SEQ = 6.

### 6.2 Bloco Orientador / Supervisor (persona Kakashi)

| # | Cenário / Contexto | Enunciado | Critério de sucesso |
|---|---|---|---|
| T5 | Você tem orientandos com relatórios pendentes de revisão. | "Revise o relatório da Sakura Haruno e decida se aprova ou devolve para correção." | Chega à tela de revisão do orientando correto, lê o relatório e executa uma ação (aprovar ou devolver). |

### 6.3 Bloco Estudante / Participante de Evento (persona Naruto)

| # | Cenário / Contexto | Enunciado | Critério de sucesso |
|---|---|---|---|
| T6 | Você quer participar de um workshop sobre escrita científica. | "Encontre o Workshop de Escrita Científica no feed de eventos e faça sua inscrição." | Localiza o evento certo (dentre os disponíveis no feed) e conclui a inscrição. |
| T7 | Você quer saber se existe algum edital de bolsa urgente. | "No Noticiário, encontre o edital com prazo mais próximo e verifique seus requisitos." | Identifica corretamente o edital marcado como URGENTE (prazo < 7 dias) sem precisar de ajuda. |
| T8 | Você recebe muitos e-mails do sistema e quer reduzir as notificações. | "Ajuste suas notificações para não receber e-mails sobre Comunicados Gerais." | Desativa exatamente o toggle de "Comunicados Gerais" nas preferências de notificação. |

### 6.4 Bloco Organizador de Eventos (persona Tenten)

> **[Revisado]** Deixa de ser opcional: recrutar ao menos 1 participante com este perfil como primário na próxima rodada.

| # | Cenário / Contexto | Enunciado | Critério de sucesso |
|---|---|---|---|
| T9 | Você precisa cadastrar um novo evento para o próximo mês. | "Crie um novo evento chamado 'Oficina de Dados Abertos', para o dia 20 do próximo mês, com 30 vagas." | Preenche o formulário de criação de evento com os dados corretos e publica o evento. |

### 6.5 Bloco Secretário de Setor (persona Iruka)

> **[Revisado]** Deixa de ser opcional: recrutar ao menos 1 participante com este perfil como primário na próxima rodada.

| # | Cenário / Contexto | Enunciado | Critério de sucesso |
|---|---|---|---|
| T10 | Você quer saber quantos bolsistas do seu setor estão com relatório em atraso. | "Veja quantos bolsistas estão com relatório atrasado no painel do secretário." | Localiza o indicador de bolsas em atraso no painel de acompanhamento. |

---

## 7. Cronograma Sugerido da Sessão (por participante)

| Etapa | Duração | Descrição |
|---|---|---|
| Boas-vindas e consentimento | 5 min | Apresentação, explicação do estudo, assinatura/aceite do TCLE |
| Questionário de perfil | 3 min | Perguntas rápidas sobre perfil e familiaridade tecnológica |
| Explicação do Think Aloud | 2 min | Instrução de como verbalizar pensamentos |
| Execução das tarefas (bloco comum + perfil) | 15–20 min | Tarefas com SEQ aplicado após cada uma |
| (Opcional) Bloco de segundo perfil | 10 min | Se houver tempo e interesse do participante |
| Questionário pós-teste (SUS) | 5 min | Preenchimento individual, sem interferência do moderador |
| Entrevista pós-teste | 8–10 min | Conversa semiestruturada sobre a experiência geral |
| Encerramento e agradecimento | 2 min | Agradecimento, entrega do brinde (se houver) |
| **Total estimado** | **~50–60 min** | Por participante |

---

## 8. Roteiro do Moderador (passo a passo)

### Passo 1 — Boas-vindas e consentimento

*"Olá, [nome]! Muito obrigado por participar. Eu sou [nome do moderador] e estou ajudando a testar um protótipo de um sistema para a universidade. Antes de começar, preciso que você leia e assine este termo de consentimento."*

Apresente o TCLE (seção 11), aguarde a assinatura/aceite, e só então inicie a gravação.

### Passo 2 — Questionário de perfil

Perguntas rápidas, faladas ou em formulário curto: idade, curso ou função na UFCA (ou instituição equivalente), se já usa o SIGAA e com que frequência, grau de familiaridade com tecnologia (baixo / médio / alto, autoavaliado).

### Passo 3 — Explicação do Think Aloud

*"Enquanto você realiza as tarefas, eu vou te pedir para pensar em voz alta — ou seja, ir falando o que você está vendo na tela, o que está tentando fazer e o que está sentindo. Não existe resposta certa ou errada — o que a gente quer avaliar é o sistema, não você."*

### Passo 4 — Execução das tarefas

- Entregue um cartão de tarefa por vez (não mostre as próximas).
- Leia o cenário e o enunciado em voz alta e pergunte se o participante entendeu antes de começar a cronometrar.
- **[Revisado]** Inicie o cronômetro no momento em que o participante começa a agir e pare exatamente quando a tarefa é concluída — registre o valor em segundos na ficha, não a faixa-meta.
- Durante a tarefa, não ajude nem corrija — apenas observe, anote e, se necessário, lembre: *"pode ir pensando em voz alta"*.
- **[Revisado]** Preencha a coluna "Observações / Think Aloud" durante a própria tarefa, não ao final da sessão.
- Se o participante travar por mais de ~1 minuto sem progresso, ofereça uma dica mínima (registre como "sucesso com ajuda" e SEQ ≤ 6).
- Ao final de cada tarefa, aplique o SEQ: *"Em uma escala de 1 a 7, sendo 1 muito difícil e 7 muito fácil, como você avalia essa tarefa?"*

### Passo 5 — Questionário pós-teste (SUS)

Entregue o questionário (seção 10) e peça para o participante responder sozinho, sem comentar em voz alta, para não influenciar as respostas dos demais.

### Passo 6 — Entrevista pós-teste (perguntas-guia)

1. De forma geral, o que você achou de usar o UFCA Connect?
2. Teve algum momento em que você ficou em dúvida sobre o que fazer? Qual?
3. Alguma coisa te surpreendeu, positiva ou negativamente?
4. Teve alguma funcionalidade que você esperava encontrar e não encontrou?
5. **[Revisado]** O que você achou da identidade visual do sistema (cores, tipografia, estilo geral)? Mudaria alguma coisa?
6. Comparando com as ferramentas que você usa hoje (SIGAA, WhatsApp, e-mail, planilhas), o UFCA Connect resolveria algum problema real seu?
7. Você tem alguma sugestão de melhoria?

> **Revisão (1ª rodada):** a pergunta sobre identidade visual foi adicionada ao roteiro porque, sem ser perguntado, 3 dos 10 participantes mencionaram espontaneamente as cores como algo a melhorar.

### Passo 7 — Encerramento

*"Muito obrigado pela sua participação, foi muito útil! Todas as informações que você compartilhou vão nos ajudar a melhorar o sistema."*

---

## 9. Ficha de Observação (modelo — uma por participante)

> **Revisão (1ª rodada):** o campo "Tempo (s)" deve receber o valor cronometrado real (ex.: `18`), não a faixa-meta (ex.: "até 30s"). Preencher durante a execução de cada tarefa, não ao final da sessão.

**Participante nº:** ______   **Perfil testado:** ____________________   **Data:** __ /__ /____   **Moderador:** ____________________

| Tarefa | Tempo (s) | Nº erros | Resultado | SEQ (1–7) | Incidente técnico? | Observações / Think Aloud |
|---|---|---|---|---|---|---|
| T1 | | | | | | |
| T2 | | | | | | |
| T3 | | | | | | |
| T4 | | | | | | |
| T5 | | | | | | |
| T6 | | | | | | |
| T7 | | | | | | |
| T8 | | | | | | |
| T9 | | | | | | |
| T10 | | | | | | |

**Legenda — Resultado:** Sucesso · Sucesso com ajuda · Falha

---

## 10. Questionário Pós-Teste — SUS (System Usability Scale)

Para cada afirmação, marque o quanto você concorda, numa escala de **1** (discordo totalmente) a **5** (concordo totalmente).

| Afirmação | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1. Eu acho que gostaria de usar este sistema com frequência. | ○ | ○ | ○ | ○ | ○ |
| 2. Eu achei o sistema desnecessariamente complexo. | ○ | ○ | ○ | ○ | ○ |
| 3. Eu achei o sistema fácil de usar. | ○ | ○ | ○ | ○ | ○ |
| 4. Eu acho que precisaria do apoio de um técnico para conseguir usar este sistema. | ○ | ○ | ○ | ○ | ○ |
| 5. Eu achei que as várias funções deste sistema estavam bem integradas. | ○ | ○ | ○ | ○ | ○ |
| 6. Eu achei que havia muita inconsistência neste sistema. | ○ | ○ | ○ | ○ | ○ |
| 7. Eu imagino que a maioria das pessoas aprenderia a usar este sistema rapidamente. | ○ | ○ | ○ | ○ | ○ |
| 8. Eu achei o sistema muito complicado de usar. | ○ | ○ | ○ | ○ | ○ |
| 9. Eu me senti muito confiante usando o sistema. | ○ | ○ | ○ | ○ | ○ |
| 10. Eu precisei aprender muitas coisas antes de conseguir usar o sistema. | ○ | ○ | ○ | ○ | ○ |

**Apuração:** para itens ímpares (Q1, Q3, Q5, Q7, Q9), pontuação = valor marcado − 1; para itens pares (Q2, Q4, Q6, Q8, Q10), pontuação = 5 − valor marcado. Some as 10 pontuações e multiplique por 2,5 → escore SUS de 0 a 100.

---

## 11. Termo de Consentimento Livre e Esclarecido (modelo resumido)

Você está sendo convidado(a) a participar, como voluntário(a), de um teste de usabilidade do protótipo **UFCA Connect**, desenvolvido como parte do Trabalho Prático Integrado (TPI) da disciplina de IHC da UFCA, 2026.

- Sua participação é voluntária e você pode desistir a qualquer momento, sem nenhum prejuízo.
- A sessão terá duração aproximada de 50 a 60 minutos e será gravada em áudio e tela para análise posterior pela equipe do projeto.
- As gravações e anotações serão usadas exclusivamente para fins acadêmicos deste TPI e não serão divulgadas publicamente sem sua autorização.
- Não há riscos previstos além do desconforto comum de realizar tarefas em um sistema desconhecido; você pode pausar ou encerrar a qualquer momento.
- Você não será avaliado(a) — o objetivo é avaliar o sistema, não o seu desempenho.

---

Declaro que li e entendi as informações acima e concordo em participar voluntariamente deste teste.

**Nome do(a) participante:** _______________________________________     **Data:** __ /__ /____

**Assinatura:** _______________________________________

---

*Referências: Rubin & Chisnell (2008) — Handbook of Usability Testing; Brooke (1996) — SUS: A Quick and Dirty Usability Scale; McGee (2004) — Single Ease Question; ISO 9241-11:2018 — Usability: Definitions and Concepts.*
