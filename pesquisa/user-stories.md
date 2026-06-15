# Especificação de Requisitos — User Stories

> Promessa 02 — Entregável 6 (revisado v1.5.0 — 42 histórias)
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026

---

## 6.1 Assistente Conversacional com IA

| ID | User Story | Critério (síntese) | MoSCoW | Justificativa |
|---|---|---|---|---|
| US01 | Como **estudante**, quero perguntar ao assistente sobre processos institucionais em linguagem natural, para não precisar ir presencialmente ao setor. | Retorna resposta com prazo, documentos e link em até 3 s; cobre PRAE, PRPI, PROEX, PROCULT e PROGRAD | Must have | Funcionalidade central do produto; eliminação da ida presencial; evidenciado por E1, E2 e E3 |
| US02 | Como **bolsista**, quero que o assistente crie tarefas no kanban por comando de texto, para registrar atividades sem navegar por menus. | Task criada com título, prazo, categoria e assignee corretos; confirmação em linguagem natural | Must have | Ação mais frequente do bolsista; elimina navegação de 3+ cliques; validado por E2 e HTA |
| US03 | Como **bolsista**, quero que o assistente mova cards no kanban por comando de texto, para atualizar o status sem abrir a tela. | Card movido para coluna correta; confirmação com nome da tarefa e novo status em até 2 s | Must have | Redução de friction no fluxo diário; mesmo contexto de US02 |
| US04 | Como **orientador**, quero consultar o assistente sobre quais bolsistas não enviaram relatório, para agir preventivamente sem verificar individualmente. | Lista com nome, vínculo e dias sem lançamento, ordenada por maior atraso | Must have | Substitui checagens manuais semanais; evidenciado por E3 |
| US05 | Como **usuário**, quero que o assistente encaminhe minha dúvida ao setor responsável quando não conseguir resolver, para não ficar sem resposta. | Secretário notificado com histórico completo da conversa; usuário recebe número de protocolo gerado automaticamente | Should have | Alto valor; o assistente funciona sem escalonamento no MVP inicial |
| US06 | Como **servidor de setor**, quero que o assistente gere relatório das dúvidas mais frequentes do mês, para identificar lacunas na base de conhecimento. | Ranking de categorias com volume semanal; top 10 perguntas sem resposta; exportável em CSV | Should have | Melhora gestão da base de conhecimento; não é bloqueador inicial |
| US28 | Como **estudante**, quero ver tutorial contextual ao abrir o assistente pela primeira vez, para aprender a usá-lo sem ajuda externa. | Tutorial de 3 passos exibido somente no primeiro acesso; botão "Não mostrar novamente" funcional; reacessível via ícone de ajuda | Should have | Aumenta adoção inicial; o assistente funciona sem o tutorial |
| US29 | Como **bolsista**, quero registrar horas no relatório de atividades por comando de texto ao assistente, para não precisar abrir o módulo de relatório. | Lançamento criado com data, horas, categoria e descrição extraídas do comando; confirmação com resumo do lançamento | Must have | Ação mais frequente do bolsista; elimina navegação de 3 cliques; complementa US02 |

---

## 6.2 Gestão de Projetos e Vínculos

| ID | User Story | Critério (síntese) | MoSCoW | Justificativa |
|---|---|---|---|---|
| US07 | Como **bolsista**, quero registrar atividades de dias anteriores, para lançar horas retroativamente dentro do período do vínculo. | Data anterior aceita se dentro da vigência; erro "Data fora do período do vínculo" exibido fora do intervalo | Must have | Pesquisa acadêmica não tem horário fixo; requisito central de E2 e E3 |
| US08 | Como **bolsista**, quero receber e-mail quando meu relatório for devolvido com observação, para saber que preciso corrigir. | E-mail com texto integral da observação e link direto para o relatório; enviado em até 5 minutos da devolução | Must have | Fecha o loop de feedback sem depender de WhatsApp; E2 e E3 |
| US09 | Como **bolsista**, quero receber notificação quando nova tarefa for atribuída a mim, para saber imediatamente o que fazer. | E-mail com título, prazo, descrição e link em até 5 minutos da atribuição | Must have | Substitui aviso informal via WhatsApp; E2 |
| US10 | Como **orientador**, quero alerta automático quando bolsista não registra atividade por 7 dias corridos, para acompanhar sem cobrar diretamente. | E-mail com nome, vínculo e data do último registro; repetição a cada 7 dias; cessa ao novo lançamento | Must have | Substitui cobranças manuais semanais; dor central de E3 |
| US11 | Como **orientador**, quero aprovar ou devolver relatórios com campo de observação obrigatório na devolução, para dar feedback sem recorrer ao e-mail. | Aprovação: status atualizado + PDF gerado; devolução: observação exige mínimo 20 caracteres | Must have | Fluxo de aprovação é core do módulo; E2, E3, SB |
| US12 | Como **orientador**, quero criar tarefas no kanban com título, prazo e responsável, para organizar o trabalho dos orientandos. | Task em "A fazer"; bolsista notificado em até 5 min; log com data e criador registrado | Should have | Organização do projeto; complementa US09; não bloqueia o módulo de relatório |
| US13 | Como **bolsista**, quero que o relatório final seja gerado automaticamente a partir dos mensais aprovados, para eliminar o retrabalho de consolidação. | PDF consolidado com horas por categoria, período e assinatura digital do orientador; gerado em até 5 minutos | Must have | Elimina retrabalho manual; requisito central de E3 |
| US14 | Como **servidor PROCULT**, quero dashboard com status de todos os bolsistas do setor, para saber quem está em dia sem consultar individualmente. | Indicador visual: verde (em dia), amarelo (>7 dias sem lançamento), vermelho (relatório atrasado ou devolvido) | Must have | Visibilidade do gestor; dor central de E3 |
| US15 | Como **servidor PROCULT**, quero filtrar bolsistas por status, para priorizar os casos mais críticos. | Filtro "Atrasados" ordena por maior número de dias; filtro "Pendências" lista relatórios devolvidos | Should have | Complementa US14; não bloqueia a operação básica do dashboard |
| US30 | Como **bolsista**, quero receber notificação 3 dias antes do prazo de envio do relatório mensal, para não esquecer a data de entrega. | E-mail às 08h do 3º dia antes do prazo; contém prazo exato e link direto para o módulo de relatório | Must have | Prazo perdido implica suspensão de bolsa; confirmado por E2 e E3 |
| US31 | Como **bolsista**, quero visualizar meu dashboard com horas registradas, tarefas abertas e próximos prazos, para ter visão consolidada na primeira tela após o login. | Carrega em até 2 s; exibe: horas do mês vs. meta, 3 tarefas mais urgentes, data do próximo relatório e status do último relatório | Must have | Primeira tela pós-login; orienta toda a sessão do bolsista |
| US32 | Como **orientador**, quero visualizar dashboard com todos os orientandos, status de vínculo e alertas de atraso, para acompanhar sem cobranças manuais. | Lista de orientandos com indicador visual (verde/amarelo/vermelho); clique expande: último lançamento, horas do mês, tarefas abertas | Must have | Substitui cobranças via WhatsApp; dor central de E3 |
| US33 | Como **bolsista**, quero comentar em cards do kanban para registrar atualizações de progresso sem alterar o status da tarefa. | Campo de comentário em cada card; salvo com data, hora e autor; histórico em ordem cronológica | Should have | Comunicação assíncrona sem e-mail externo; não é bloqueador do MVP |

---

## 6.3 Gestão de Eventos

| ID | User Story | Critério (síntese) | MoSCoW | Justificativa |
|---|---|---|---|---|
| US16 | Como **participante**, quero certificado automático após presença confirmada, para não precisar solicitá-lo manualmente. | PDF gerado em até 2 minutos após encerramento do check-in; notificação por e-mail com link | Must have | Diferencial central do módulo; E1, SB, BM |
| US17 | Como **participante**, quero baixar meu certificado em PDF com QR Code de validação, para usá-lo em currículo. | QR Code incorporado redireciona para página de verificação pública da UFCA; URL ativa por no mínimo 5 anos | Must have | Validade institucional do certificado; E1 |
| US18 | Como **organizador**, quero controle automático de vagas e lista de espera, para não usar Google Forms. | Lista de espera ativada ao atingir capacidade; posição na fila exibida; notificação em até 30 min quando vaga abrir | Must have | Processo crítico de inscrição; E1, BM |
| US19 | Como **organizador**, quero realizar check-in por QR Code, para substituir controle em papel. | QR lido em até 2 s; presença registrada em tempo real; funciona offline com sincronização automática | Must have | Operação no dia do evento; E1, HTA, BM |
| US20 | Como **organizador**, quero acompanhar o check-in em tempo real por trilha, para saber a lotação de cada sessão. | Atualização automática a cada 30 s; exibe confirmados/inscritos por trilha; contador geral visível | Should have | Gestão operacional; não bloqueia a operação do evento |
| US34 | Como **organizador**, quero criar um evento com múltiplas trilhas simultâneas, para gerir semanas acadêmicas sem planilha externa. | Formulário permite N trilhas; cada trilha tem: nome, capacidade, horário e sala próprios; inscrição por trilha funciona independentemente | Should have | Semanas acadêmicas têm trilhas; evento simples (palestra) funciona sem isso |
| US35 | Como **participante**, quero me inscrever com tipo específico (ouvinte, apresentador ou voluntário), para que o certificado reflita minha função correta no evento. | 3 tipos disponíveis; tipo registrado vinculado à presença; certificado inclui função no texto; apresentador tem campo extra para título da apresentação | Must have | Tipo de participação impacta o texto do certificado; certificado é entregável central |
| US36 | Como **participante**, quero entrar na lista de espera quando o evento estiver lotado e ser notificado automaticamente quando uma vaga abrir, para não monitorar manualmente. | E-mail em até 30 minutos após liberação de vaga; link para confirmar com prazo de 48 horas; posição na fila exibida no painel | Must have | Caso comum em eventos populares; já modelado no BPMN de inscrição |
| US37 | Como **organizador**, quero painel em tempo real com taxa de presença por trilha, total geral e lista de confirmados, para tomar decisões no dia. | Atualização a cada 30 s; alerta visual se presença < 50% após 30 min do início da sessão; lista exportável em CSV | Should have | Gestão do dia; expande US20 com alertas e exportação |

---

## 6.4 Hub de Inovação

| ID | User Story | Critério (síntese) | MoSCoW | Justificativa |
|---|---|---|---|---|
| US38 | Como **empreendedor**, quero cadastrar meu projeto na vitrine do Hub, para dar visibilidade institucional e atrair parceiros. | Formulário: nome, descrição (máx. 500 caracteres), equipe, estágio e área; publicado em até 48 h após validação pelo secretário PRPI | Should have | Vitrine é diferencial institucional; Hub funciona parcialmente sem ela no MVP |
| US39 | Como **empreendedor**, quero submeter candidatura à incubação com formulário e canvas de negócio online, para iniciar o processo sem enviar e-mail. | Formulário em 3 etapas: descrição + canvas + declaração; salvamento como rascunho; status "Em análise" após envio; secretário PRPI notificado | Should have | Incubação é diferencial do Hub; alto valor mas não é MVP da plataforma |
| US40 | Como **empreendedor**, quero receber notificação de editais de inovação compatíveis com a área do meu projeto, para não perder oportunidades de financiamento. | E-mail em até 24 h após publicação; inclui título, fonte (FINEP/CNPq/SEBRAE), prazo e link; banner "URGENTE" quando prazo < 7 dias | Should have | Equivalente ao US21 para o contexto de inovação; alto valor para empreendedores |
| US41 | Como **empreendedor**, quero agendar sessão de mentoria com mentor disponível pela plataforma, para receber orientação sem troca de e-mails. | Lista de mentores filtráveis por área; calendário exibe horários livres; confirmação por e-mail a ambos; lembrete 24 h antes da sessão | Should have | Rede de mentores é componente central do Hub |
| US42 | Como **empreendedor**, quero registrar pedido de proteção de propriedade intelectual via plataforma, para iniciar o processo junto ao NIT-UFCA sem ir presencialmente. | Formulário para patente, registro de software e marca; upload de até 5 arquivos (máx. 10 MB cada); status no painel; NIT-UFCA notificado | Could have | Depende de integração com o NIT-UFCA; alto valor mas pode aguardar versão seguinte |

---

## 6.5 Noticiário e Oportunidades

| ID | User Story | Critério (síntese) | MoSCoW | Justificativa |
|---|---|---|---|---|
| US21 | Como **estudante**, quero notificação por e-mail de editais compatíveis com meu perfil, para não perder prazos de inscrição. | Alerta normal (prazo ≥ 7 dias): e-mail com título, prazo e link; alerta urgente (prazo < 7 dias): e-mail com banner "URGENTE" | Must have | Descoberta tardia de editais foi o padrão mais recorrente (67% dos entrevistados); E1, E2 |
| US22 | Como **estudante**, quero filtrar o feed por categoria, para ver apenas as publicações relevantes ao meu perfil. | Filtros combinam-se; preferências salvas automaticamente no perfil; resultado exibido em até 1 s | Should have | Melhora experiência do feed; não bloqueia o recebimento de informações |
| US23 | Como **estudante calouro**, quero orientações passo a passo sobre processos acadêmicos, para não depender da coordenação. | Retorna etapas numeradas com: prazo vigente, formulário necessário e próxima ação para cada processo | Must have | Dor central de E1; aproveitamento exigiu 3 reimpressões por falta de orientação completa |
| US24 | Como **servidor de setor**, quero publicar editais e notícias no feed do meu setor, para centralizar a comunicação institucional. | Publicação visível para perfis elegíveis em até 5 minutos da confirmação; contador de visualizações disponível | Should have | Alimenta o feed e o radar; não bloqueia MVP do feed para leitura |
| US25 | Como **estudante**, quero me inscrever em eventos pelo card do feed, para não precisar acessar uma tela separada. | Botão "Inscrever-se" no card; modal de confirmação sem sair do feed; card atualizado para "Inscrito ✓" após confirmação | Could have | Melhoria de UX; a funcionalidade de eventos opera sem essa integração de atalho |

---

## 6.6 Perfil e Autenticação

| ID | User Story | Critério (síntese) | MoSCoW | Justificativa |
|---|---|---|---|---|
| US26 | Como **usuário**, quero controlar quais categorias de notificações recebo por e-mail, para não receber comunicações irrelevantes. | Toggles por categoria: editais, eventos, relatórios, tarefas, alertas de inatividade; salvamento imediato sem botão adicional; notificações críticas permanecem ativas | Should have | Respeito à autonomia do usuário; notificações críticas (relatório devolvido) são indesligáveis |
| US27 | Como **estudante**, quero que meu perfil seja pré-preenchido com os dados do meu vínculo institucional, para não recadastrar informações já existentes no SIGAA. | Nome, curso, campus e vínculos ativos pré-carregados no primeiro login; tela de confirmação antes de salvar | Should have | Reduz atrito no onboarding; depende de integração com SIGAA |

---

## Critérios de Aceitação Detalhados

### 6.1 Assistente Conversacional com IA

#### US01 — Consulta institucional em linguagem natural
```
DADO QUE o estudante está logado na plataforma e abre o assistente
QUANDO digita "Quais documentos preciso para solicitar auxílio moradia da PRAE?"
ENTÃO o assistente retorna: lista de documentos exigidos, prazo do edital vigente e link para a página da PRAE
E a resposta é exibida em até 3 segundos

CENÁRIO ALTERNATIVO: DADO QUE a pergunta envolve dois setores (ex.: PRAE e PRPI)
QUANDO o assistente não identifica o domínio com confiança ≥ 80%
ENTÃO solicita esclarecimento: "Você está perguntando sobre auxílio estudantil (PRAE) ou bolsa de pesquisa (PRPI)?"

CENÁRIO DE ERRO: DADO QUE a base de conhecimento do setor não foi atualizada nos últimos 90 dias
QUANDO o estudante pergunta sobre edital vigente
ENTÃO o assistente informa "Não tenho informações atualizadas sobre este edital. Consulte o site da PRAE ou solicite ao secretário."
E registra a dúvida no painel do secretário do setor com o texto completo da pergunta
```

#### US02 — Assistente cria tarefas no kanban
```
DADO QUE o bolsista está logado e tem projeto ativo no kanban
QUANDO digita "Cria tarefa 'Escrever seção 2 do relatório' com prazo sexta-feira para mim"
ENTÃO o assistente cria a task em "A fazer" com: título "Escrever seção 2 do relatório", prazo na sexta-feira corrente e responsável = bolsista logado
E exibe confirmação: "Task 'Escrever seção 2 do relatório' criada com prazo em [data]. ✓"

CENÁRIO DE ERRO: DADO QUE o comando não inclui prazo
QUANDO o assistente tenta criar a tarefa
ENTÃO pergunta "Para quando você quer essa tarefa?" antes de criá-la
```

#### US03 — Assistente move cards no kanban
```
DADO QUE o bolsista tem card "Análise bibliográfica" em "Em andamento"
QUANDO digita "Finalizei a análise bibliográfica"
ENTÃO o assistente move o card para "Concluído"
E exibe confirmação: "'Análise bibliográfica' movida para Concluído. ✓"

CENÁRIO DE ERRO: DADO QUE há dois cards com nome semelhante no kanban
QUANDO o assistente identifica ambiguidade
ENTÃO lista as opções e pergunta "Qual das tarefas você finalizou?" antes de mover
```

#### US04 — Assistente lista pendências de bolsistas
```
DADO QUE o orientador está logado e tem bolsistas ativos
QUANDO pergunta "Quais bolsistas não enviaram relatório esse mês?"
ENTÃO o assistente retorna lista com: nome completo, tipo de vínculo e dias desde o último lançamento
E a lista é ordenada do maior para o menor número de dias

CENÁRIO DE LIMITE: DADO QUE todos os bolsistas estão em dia
QUANDO o orientador faz a consulta
ENTÃO o assistente retorna "Todos os seus orientandos estão com lançamentos em dia. ✓"
```

#### US05 — Escalonamento ao secretário com protocolo
```
DADO QUE o usuário fez 2 perguntas consecutivas sem obter resposta satisfatória
QUANDO o assistente não encontra resposta na base de conhecimento com confiança ≥ 60%
ENTÃO encaminha o histórico ao secretário do setor identificado
E informa ao usuário: "Encaminhei sua dúvida ao secretário da PRAE. Protocolo: #2026-0615-0042. Resposta em até 2 dias úteis."
E o secretário recebe e-mail com: nome do usuário, histórico completo da conversa e número do protocolo

CENÁRIO DE ERRO: DADO QUE o setor responsável não é identificado
QUANDO o assistente tenta encaminhar
ENTÃO exibe "Não identifiquei o setor responsável. Posso encaminhar para a PROGRAD (assuntos gerais). Deseja prosseguir?"
```

#### US06 — Analytics de dúvidas para servidor
```
DADO QUE o servidor de setor está logado com perfil "Secretário"
QUANDO solicita "Relatório de dúvidas de junho"
ENTÃO o assistente retorna: ranking das 10 categorias com maior volume, número de dúvidas por semana e top 5 perguntas sem resposta na base
E disponibiliza botão "Exportar CSV" com todos os atendimentos do período

CENÁRIO DE LIMITE: DADO QUE o mês tem menos de 10 atendimentos registrados
QUANDO o servidor solicita o relatório
ENTÃO retorna os dados disponíveis com nota "Volume insuficiente para ranking estatístico (< 10 atendimentos no período)"
```

#### US28 — Tutorial contextual no assistente
```
DADO QUE o usuário abre o assistente pela primeira vez (sem histórico de uso)
QUANDO a tela do assistente carrega
ENTÃO exibe tutorial de 3 passos: (1) "Faça perguntas em linguagem natural", (2) "Execute ações como 'Cria tarefa X com prazo Y'", (3) "Se não souber, encaminho para o setor certo"
E exibe botão "Entendi, começar" e link "Não mostrar novamente"

CENÁRIO ALTERNATIVO: DADO QUE o usuário fecha o tutorial sem clicar em "Não mostrar novamente"
QUANDO reabrir o assistente na próxima sessão
ENTÃO o tutorial é exibido novamente
```

#### US29 — Registrar horas no relatório via assistente
```
DADO QUE o bolsista tem vínculo ativo e está dentro do período vigente
QUANDO digita "Registra 3 horas de leitura bibliográfica de ontem"
ENTÃO o assistente cria lançamento com: data = dia anterior, horas = 3, categoria = "Pesquisa bibliográfica", descrição = "Leitura bibliográfica"
E exibe confirmação: "Registrado: 3h de Pesquisa bibliográfica em [data]. ✓"

CENÁRIO DE ERRO: DADO QUE a data inferida do comando está fora do período do vínculo
QUANDO o assistente tenta criar o lançamento
ENTÃO exibe "A data [data] está fora do período do seu vínculo ([início] a [fim]). Qual data você quer registrar?"
```

---

### 6.2 Gestão de Projetos e Vínculos

#### US07 — Registro retroativo de atividade
```
DADO QUE o bolsista abre o formulário de nova atividade
QUANDO seleciona uma data anterior dentro do período de vigência do vínculo
ENTÃO o sistema aceita o lançamento e o inclui no relatório do período correto
E a data informada aparece corretamente no histórico de atividades

CENÁRIO DE ERRO: DADO QUE o bolsista seleciona data anterior ao início do vínculo
QUANDO tenta salvar o lançamento
ENTÃO o sistema exibe "Data fora do período do vínculo ([data início] a [data fim])" e não salva o registro
```

#### US08 — Notificação de relatório devolvido
```
DADO QUE o orientador devolveu o relatório de maio com observação "Faltam descrições detalhadas nas atividades de campo"
QUANDO o sistema processa a devolução
ENTÃO envia e-mail ao bolsista em até 5 minutos com: assunto "Relatório de Maio devolvido", texto integral da observação e link direto para o relatório
E o status do relatório no painel muda para "Devolvido — Aguardando correção"
```

#### US09 — Notificação de tarefa atribuída
```
DADO QUE o orientador cria task "Revisar referências bibliográficas" e atribui ao bolsista João
QUANDO o sistema registra a atribuição
ENTÃO envia e-mail a João em até 5 minutos com: título da tarefa, prazo, descrição e link direto para o kanban
E a tarefa aparece no painel "Minhas tarefas" de João

CENÁRIO DE LIMITE: DADO QUE o bolsista desativou notificações de "tarefas atribuídas" em US26
QUANDO a tarefa é atribuída
ENTÃO o e-mail não é enviado, mas a tarefa aparece normalmente no painel do bolsista
```

#### US10 — Alerta de inatividade de bolsista
```
DADO QUE bolsista com vínculo ativo não realiza nenhum lançamento por 7 dias corridos
QUANDO o sistema executa verificação diária às 07h
ENTÃO envia e-mail ao orientador com: nome do bolsista, tipo de vínculo, data do último registro e link para o projeto
E repete o alerta a cada 7 dias enquanto a inatividade persistir
E cessa o envio quando o bolsista registrar uma nova atividade

CENÁRIO DE LIMITE: DADO QUE o vínculo foi encerrado durante o período de inatividade
QUANDO o sistema verifica
ENTÃO não envia alerta para vínculo com status "encerrado"
```

#### US11 — Aprovação ou devolução de relatório
```
DADO QUE o relatório de junho está com status "Aguardando aprovação"
QUANDO o orientador clica em "Aprovar"
ENTÃO o status muda para "Aprovado", PDF é gerado em até 5 minutos e bolsista é notificado por e-mail

CENÁRIO ALTERNATIVO: DADO QUE o orientador clica em "Devolver"
QUANDO o campo de observação está preenchido com ao menos 20 caracteres
ENTÃO o sistema registra a devolução com o texto, notifica o bolsista e muda status para "Devolvido"

CENÁRIO DE ERRO: DADO QUE o orientador clica em "Devolver" sem preencher observação
QUANDO tenta confirmar
ENTÃO o sistema exibe "Informe o motivo da devolução (mínimo 20 caracteres)" e bloqueia a ação
```

#### US12 — Criar tarefa no kanban
```
DADO QUE o orientador acessa o kanban do projeto
QUANDO preenche título "Análise de dados — etapa 3", prazo "30/06/2026" e responsável "João Silva" e confirma
ENTÃO a task aparece em "A fazer" com os dados corretos
E João Silva recebe e-mail em até 5 minutos com título, prazo e link
E o log do sistema registra: criada por [orientador] em [data/hora]
```

#### US13 — Relatório final gerado automaticamente
```
DADO QUE o período do vínculo está encerrado e todos os relatórios mensais foram aprovados
QUANDO o bolsista clica em "Gerar relatório final"
ENTÃO o sistema consolida todos os lançamentos aprovados e gera PDF em até 5 minutos
E o PDF contém: cabeçalho com dados do vínculo, tabela de horas por mês e categoria, total geral e assinatura digital do orientador

CENÁRIO DE LIMITE: DADO QUE há relatório mensal devolvido sem correção
QUANDO o bolsista tenta gerar o relatório final
ENTÃO o sistema exibe "Relatório de [mês] ainda não foi corrigido e aprovado. Corrija antes de gerar o relatório final."
```

#### US14 — Dashboard do servidor de setor
```
DADO QUE o servidor PROCULT acessa o dashboard do setor
QUANDO a página carrega
ENTÃO exibe todos os bolsistas com indicador visual: verde (em dia), amarelo (>7 dias sem lançamento), vermelho (relatório atrasado ou devolvido)
E o carregamento ocorre em até 3 segundos

CENÁRIO DE LIMITE: DADO QUE não há bolsistas ativos no setor
QUANDO o servidor acessa o dashboard
ENTÃO exibe "Nenhum bolsista ativo no setor no momento."
```

#### US15 — Filtrar bolsistas por status
```
DADO QUE o servidor está no dashboard com 20 bolsistas listados
QUANDO seleciona o filtro "Atrasados"
ENTÃO exibe somente bolsistas com relatório em atraso, ordenados do maior para o menor número de dias de atraso

QUANDO seleciona o filtro "Pendências"
ENTÃO exibe somente bolsistas com relatório devolvido aguardando correção
```

#### US30 — Alerta de prazo de relatório (3 dias antes)
```
DADO QUE o bolsista tem relatório mensal com prazo de envio em 3 dias e ainda não enviou
QUANDO o sistema executa a rotina diária às 08h
ENTÃO envia e-mail ao bolsista com: assunto "Lembrete: prazo do relatório em 3 dias", data exata do prazo e link direto para o módulo de relatório

CENÁRIO DE LIMITE: DADO QUE o bolsista já enviou o relatório antes do prazo
QUANDO o sistema verifica
ENTÃO não envia o lembrete
```

#### US31 — Dashboard do bolsista
```
DADO QUE o bolsista faz login na plataforma
QUANDO acessa o dashboard
ENTÃO a tela carrega em até 2 segundos exibindo: horas registradas no mês corrente vs. meta mensal (ex.: "32 h / 40 h"), 3 tarefas mais urgentes com prazo, data do próximo relatório e status do último relatório enviado

CENÁRIO DE LIMITE: DADO QUE o bolsista não tem tarefas abertas no kanban
QUANDO o dashboard carrega
ENTÃO exibe "Nenhuma tarefa pendente." na seção de tarefas
```

#### US32 — Dashboard do orientador
```
DADO QUE o orientador faz login na plataforma
QUANDO acessa o dashboard
ENTÃO exibe lista de orientandos com indicador visual de status (verde/amarelo/vermelho) e resumo por linha: nome e tipo de vínculo

QUANDO o orientador clica em um orientando
ENTÃO expande painel com: data do último lançamento, total de horas no mês, tarefas abertas e status do relatório corrente
```

#### US33 — Comentar em card do kanban
```
DADO QUE o bolsista abre card "Revisão bibliográfica" no kanban
QUANDO digita "Finalizei 3 dos 5 artigos, continuo amanhã" e clica em "Comentar"
ENTÃO o comentário é salvo com: texto, data, hora e nome do autor
E aparece no histórico do card em ordem cronológica (mais recente no topo)

CENÁRIO DE ERRO: DADO QUE o campo de comentário está vazio
QUANDO o bolsista clica em "Comentar"
ENTÃO o sistema exibe "Digite um comentário antes de enviar." e não salva
```

---

### 6.3 Gestão de Eventos

#### US16 — Certificado automático pós-presença
```
DADO QUE o participante teve presença confirmada por QR Code
QUANDO o organizador clica em "Encerrar check-in"
ENTÃO o sistema gera certificado em PDF para cada participante com presença confirmada em até 2 minutos
E o certificado contém: nome completo, título do evento, data, carga horária, função e QR Code de validação
E o participante recebe e-mail com link para download

CENÁRIO DE LIMITE: DADO QUE nenhum participante teve presença confirmada
QUANDO o organizador encerra o check-in
ENTÃO o sistema exibe "Nenhuma presença confirmada. Nenhum certificado gerado."
```

#### US17 — Download de certificado com QR de validação
```
DADO QUE o certificado foi gerado após o encerramento do evento
QUANDO o participante clica em "Baixar certificado" no painel
ENTÃO o PDF é baixado em até 5 segundos com QR Code de validação incorporado
E ao escanear o QR, a página pública de verificação da UFCA exibe: nome, evento, data, carga horária e status "VÁLIDO"

CENÁRIO DE ERRO: DADO QUE um terceiro escaneia QR adulterado
QUANDO o QR é lido
ENTÃO a página de verificação exibe "Certificado inválido ou não encontrado no sistema UFCA."
```

#### US18 — Controle de vagas e lista de espera
```
DADO QUE evento tem capacidade de 50 participantes e já tem 50 inscrições confirmadas
QUANDO o 51º participante clica em "Inscrever-se"
ENTÃO o sistema exibe "Evento lotado. Deseja entrar na lista de espera? Você está na posição 1."
E ao confirmar, o participante é adicionado com data e hora de entrada na fila

CENÁRIO ALTERNATIVO: DADO QUE um inscrito cancela a inscrição
QUANDO o sistema libera a vaga
ENTÃO envia notificação em até 30 minutos ao 1º da lista com link para confirmar inscrição e prazo de 48 horas
```

#### US19 — Check-in por QR Code
```
DADO QUE o voluntário usa o aplicativo de check-in no dia do evento
QUANDO lê o QR Code do participante pelo dispositivo
ENTÃO a presença é registrada em até 2 segundos e o participante aparece como "Confirmado" no painel em tempo real

CENÁRIO ALTERNATIVO: DADO QUE o dispositivo está offline
QUANDO o voluntário lê o QR Code
ENTÃO o check-in é salvo localmente e sincronizado automaticamente ao reconectar à rede

CENÁRIO DE ERRO: DADO QUE o QR Code não corresponde a inscrição ativa no evento
QUANDO o voluntário lê o QR
ENTÃO o sistema exibe "QR inválido — inscrição não encontrada. Verifique com o organizador."
```

#### US20 — Acompanhamento de check-in em tempo real
```
DADO QUE o organizador acessa o painel de check-in durante o evento com 3 trilhas
QUANDO o painel é exibido
ENTÃO mostra para cada trilha: número de confirmados, total de inscritos e percentual de presença
E os dados atualizam automaticamente a cada 30 segundos sem recarregar a página
```

#### US34 — Criar evento com múltiplas trilhas
```
DADO QUE o organizador cria uma semana acadêmica de 3 dias
QUANDO adiciona 3 trilhas simultâneas (T1: Tecnologia, T2: Ciências, T3: Humanas) com capacidade de 100 cada e horários específicos
ENTÃO o sistema cria o evento com as 3 trilhas independentes
E cada trilha tem controle de vagas próprio
E inscrição em uma trilha não impede inscrição em outra do mesmo evento

CENÁRIO DE ERRO: DADO QUE duas trilhas têm o mesmo horário e sala
QUANDO o organizador tenta salvar
ENTÃO o sistema exibe "Conflito de sala: Auditório A já está reservado para 'Trilha Tecnologia' neste horário."
```

#### US35 — Inscrição por tipo de participante
```
DADO QUE o evento aceita ouvinte, apresentador e voluntário
QUANDO o participante seleciona "Apresentador" no formulário de inscrição
ENTÃO um campo adicional "Título da apresentação" é exibido e obrigatório
E o tipo "Apresentador" fica registrado na inscrição
E o certificado gerado contém "Certificamos que [nome] participou como Apresentador..."

CENÁRIO DE ERRO: DADO QUE o participante tenta se inscrever como Apresentador sem preencher o título
QUANDO tenta confirmar
ENTÃO o sistema exibe "Informe o título da sua apresentação." e bloqueia a confirmação
```

#### US36 — Notificação de vaga na lista de espera
```
DADO QUE o participante está na posição 1 da lista de espera de um evento lotado
QUANDO um inscrito cancela a inscrição
ENTÃO o sistema envia e-mail em até 30 minutos com: nome do evento, data, link para confirmar e aviso "Você tem 48 horas para confirmar"
E se o participante não confirmar em 48 horas, a vaga é oferecida ao próximo da lista
```

#### US37 — Painel em tempo real do organizador
```
DADO QUE o organizador acessa o painel durante o evento com 3 trilhas
QUANDO o painel carrega
ENTÃO exibe para cada trilha: [confirmados] / [inscritos] e percentual, atualizando a cada 30 segundos
E exibe alerta visual (fundo amarelo) para qualquer trilha com presença < 50% passados 30 minutos do início
E disponibiliza botão "Exportar lista de presença (CSV)" por trilha
```

---

### 6.4 Hub de Inovação

#### US38 — Cadastro de projeto na vitrine
```
DADO QUE o empreendedor está logado e acessa o Hub de Inovação
QUANDO preenche nome "AgroSmart UFCA", descrição (450 caracteres), equipe (3 integrantes), estágio "MVP" e área "Tecnologia"
E clica em "Enviar para aprovação"
ENTÃO a candidatura vai para análise do secretário PRPI com status "Em análise"
E o projeto é publicado na vitrine pública em até 48 horas após aprovação

CENÁRIO DE ERRO: DADO QUE a descrição tem mais de 500 caracteres
QUANDO o empreendedor tenta enviar
ENTÃO o sistema exibe contador "502 / 500 caracteres" em vermelho e bloqueia o envio
```

#### US39 — Candidatura à incubação
```
DADO QUE o empreendedor acessa o formulário de candidatura à incubação
QUANDO preenche as 3 etapas: (1) descrição da ideia e equipe, (2) Business Model Canvas, (3) declaração de autoria e vínculo UFCA
E clica em "Enviar candidatura"
ENTÃO a candidatura é submetida com status "Em análise" no painel do empreendedor
E o secretário PRPI recebe e-mail com link para revisar em até 24 horas

CENÁRIO ALTERNATIVO: DADO QUE o empreendedor quer salvar e continuar depois
QUANDO clica em "Salvar rascunho" na Etapa 2
ENTÃO o progresso é salvo e ao reabrir, as etapas 1 e 2 aparecem preenchidas

CENÁRIO DE ERRO: DADO QUE a candidatura está incompleta (canvas com menos de 4 campos preenchidos)
QUANDO o empreendedor tenta enviar na Etapa 3
ENTÃO o sistema exibe "Seção Canvas incompleta. Volte à Etapa 2 e preencha pelo menos 4 dos 9 campos."
```

#### US40 — Notificação de edital compatível (Hub)
```
DADO QUE o empreendedor tem projeto cadastrado na área "Tecnologia Agrícola"
QUANDO o secretário PRPI publica edital CNPq "Inovação no Agronegócio" com prazo em 15 dias
ENTÃO o sistema envia e-mail ao empreendedor em até 24 horas com: título, fonte (CNPq), prazo e link

CENÁRIO DE URGÊNCIA: DADO QUE o prazo do edital é em 5 dias
QUANDO o sistema envia a notificação
ENTÃO o assunto do e-mail inclui "URGENTE: prazo em 5 dias" com banner de destaque no corpo
```

#### US41 — Agendamento de mentoria
```
DADO QUE o empreendedor acessa a rede de mentores e filtra por "Finanças"
QUANDO seleciona mentor "Prof. Carlos", escolhe data e horário disponível, descreve o tema (máx. 300 caracteres) e confirma
ENTÃO o sistema registra a sessão
E envia confirmação por e-mail a ambos com: data, horário, tema e link da plataforma
E envia lembrete automático a ambos 24 horas antes da sessão

CENÁRIO DE ERRO: DADO QUE o horário foi ocupado por outro empreendedor simultaneamente
QUANDO o sistema tenta registrar
ENTÃO exibe "Horário não disponível. Escolha outro horário no calendário do mentor."
```

#### US42 — Registro de propriedade intelectual
```
DADO QUE o empreendedor acessa a seção de Propriedade Intelectual no Hub
QUANDO seleciona "Registro de Software", preenche nome e descrição e faz upload do código-fonte (arquivo .zip, 8 MB)
E confirma o envio
ENTÃO o pedido é registrado com status "Recebido pelo NIT-UFCA" visível no painel
E o responsável NIT-UFCA recebe e-mail com dados do pedido e link para download do arquivo

CENÁRIO DE ERRO: DADO QUE o arquivo enviado excede 10 MB
QUANDO o empreendedor tenta enviar
ENTÃO o sistema exibe "Arquivo excede o limite de 10 MB. Comprima o arquivo ou divida em partes."
```

---

### 6.5 Noticiário e Oportunidades

#### US21 — Notificação de edital compatível
```
DADO QUE o servidor PRPI publica edital PIBIC com prazo em 10 dias, elegível para estudantes de Engenharia
QUANDO o sistema filtra os perfis elegíveis
ENTÃO envia e-mail a todos os estudantes de Engenharia com: título do edital, prazo e link da publicação

CENÁRIO DE URGÊNCIA: DADO QUE o servidor publica edital com prazo em 5 dias
QUANDO o sistema filtra os elegíveis
ENTÃO o e-mail tem assunto "URGENTE: Edital PIBIC — prazo em 5 dias" e banner de destaque no corpo

CENÁRIO DE LIMITE: DADO QUE nenhum estudante corresponde ao perfil elegível
QUANDO o sistema processa a publicação
ENTÃO registra "0 notificações enviadas" no painel do servidor sem enviar e-mails
```

#### US22 — Filtrar feed por categoria
```
DADO QUE o estudante está no feed com 20 publicações de categorias variadas
QUANDO seleciona filtros "Edital" + "PRPI"
ENTÃO o feed exibe somente publicações da categoria Edital originadas da PRPI
E o resultado aparece em até 1 segundo
E os filtros aplicados ficam salvos para a próxima sessão

CENÁRIO DE LIMITE: DADO QUE nenhuma publicação corresponde aos filtros aplicados
QUANDO o filtro é confirmado
ENTÃO o feed exibe "Nenhuma publicação encontrada para estes filtros."
```

#### US23 — Orientação passo a passo para calouro
```
DADO QUE o estudante calouro abre o assistente e pergunta "Como fazer aproveitamento de disciplina?"
QUANDO o assistente identifica o processo "aproveitamento de disciplina"
ENTÃO retorna etapas numeradas: (1) Baixe o formulário em [link], (2) Preencha com histórico e ementa, (3) Entregue na coordenação até [prazo], (4) Aguarde análise em até 30 dias
E cada etapa inclui: ação, prazo vigente e material necessário

CENÁRIO DE ERRO: DADO QUE o prazo para o processo corrente já encerrou
QUANDO o assistente retorna as etapas
ENTÃO inclui aviso "Atenção: o prazo desta solicitação para 2026.1 encerrou em [data]. A próxima oportunidade é em [data]."
```

#### US24 — Publicação de edital no feed
```
DADO QUE o secretário PRPI acessa "Publicar no feed"
QUANDO preenche tipo "Edital", título "PIBIC 2026/2027", prazo "30/06/2026", perfis elegíveis "Estudantes com IRA ≥ 7,0"
E clica em "Publicar"
ENTÃO a publicação aparece no feed dos perfis elegíveis em até 5 minutos
E o painel do secretário exibe o contador de visualizações

CENÁRIO DE ERRO: DADO QUE o secretário tenta publicar sem data de prazo
QUANDO tenta confirmar
ENTÃO o sistema exibe "Informe o prazo do edital." e bloqueia a publicação
```

#### US25 — Inscrição em evento pelo feed
```
DADO QUE o estudante visualiza card de evento no feed com botão "Inscrever-se"
QUANDO clica no botão
ENTÃO um modal de confirmação abre sobre o feed com: nome do evento, data e tipo de participação
E ao confirmar, o card atualiza para "Inscrito ✓" sem recarregar o feed

CENÁRIO DE ERRO: DADO QUE o evento atingiu a capacidade máxima
QUANDO o estudante clica em "Inscrever-se"
ENTÃO o modal exibe "Evento lotado. Entrar na lista de espera?" com opção de confirmar ou cancelar
```

---

### 6.6 Perfil e Autenticação

#### US26 — Preferências de notificação
```
DADO QUE o usuário acessa "Configurações > Notificações"
QUANDO desativa o toggle "Eventos acadêmicos"
ENTÃO o sistema salva a preferência imediatamente (sem botão "Salvar" adicional)
E nenhum e-mail de evento é enviado a partir desse momento
E notificações críticas (relatório devolvido, prazo de bolsa) permanecem ativas independentemente

CENÁRIO DE LIMITE: DADO QUE o usuário desativa todas as categorias
QUANDO salva a configuração
ENTÃO o sistema exibe "Notificações críticas (relatório devolvido, prazo de bolsa) continuarão ativas por segurança."
```

#### US27 — Perfil pré-preenchido via SIGAA
```
DADO QUE o estudante faz login pela primeira vez via integração SIGAA
QUANDO o sistema carrega o perfil
ENTÃO pré-preenche automaticamente: nome completo, matrícula, curso, campus e vínculos ativos
E exibe tela de confirmação: "Encontramos estas informações. Confirme ou edite antes de continuar."

CENÁRIO DE ERRO: DADO QUE a integração com SIGAA falha
QUANDO o estudante faz o primeiro login
ENTÃO exibe formulário de cadastro manual com aviso "Não foi possível importar seus dados. Preencha manualmente."
```
