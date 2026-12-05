# Regras de Negócio e Requisitos Não Funcionais — UFCA Connect

> Promessa 03 — Entregável (v1.9.0)  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026

---

## 1. Regras de Negócio por Módulo

As regras de negócio expressam restrições e invariantes que o sistema deve garantir independentemente da camada técnica. Formato: `condição → consequência`. Cada regra está rastreada à US de origem.

### Módulo Assistente com IA

| ID | Regra | Condição | Consequência | US |
|---|---|---|---|---|
| RNI01 | Domínio restrito ao contexto UFCA | Pergunta fora dos domínios PRAE · PRPI · PROEX · PROCULT · PROGRAD | Assistente informa o limite, sugere o canal correto e registra a dúvida no painel do secretário | US01 · US05 |
| RNI02 | Escalonamento com protocolo automático | Assistente não consegue resolver a dúvida com confiança ≥ 80% | Cria protocolo com histórico completo da conversa para o setor responsável; usuário recebe número de protocolo | US05 |
| RNI03 | Resposta com fonte identificada | Toda resposta informativa | Deve citar setor, edital ou regulamento de origem; sem fonte identificável → escalonamento obrigatório | US01 · US04 |
| RNI04 | Ação exige vínculo ativo | Comandos de ação: criar tarefa, mover card, registrar horas | Executados somente com sessão válida e vínculo ativo; caso contrário: mensagem "Você não tem vínculo ativo para esta ação." | US02 · US03 · US29 |
| RNI05 | Sem notificações proativas | Qualquer evento no sistema | Assistente não envia mensagens sem solicitação do usuário; notificações são exclusivas do módulo de e-mail automático | US05 · US06 |

### Módulo Gestão de Projetos e Vínculos

| ID | Regra | Condição | Consequência | US |
|---|---|---|---|---|
| RNA01 | Período de vínculo obrigatório | Lançamento de atividade com data fora da vigência do vínculo | Rejeitado com mensagem "Data fora do período do vínculo" | US07 |
| RNA02 | Aprovação hierárquica obrigatória | Relatório mensal enviado pelo bolsista | Aguarda aprovação formal do orientador antes de computar horas no total do vínculo | US11 · US13 |
| RNA03 | Horas validadas antes do envio | Campo de horas **vazio**: envio bloqueado com mensagem "Preencha o total de horas antes de enviar" · Campo de horas **= 0**: bloqueado com mensagem "O total de horas não pode ser zero. Verifique os lançamentos do período." | US39 |
| RNA04 | PDF gerado somente após aprovação | Aprovação formal do relatório mensal pelo orientador | PDF consolidado gerado automaticamente; disponibilizado em até 5 min | US13 |
| RNA05 | Devolução exige observação mínima | Orientador tenta devolver relatório | Bloqueado se observação < 20 caracteres; campo de texto com contagem visível | US11 |
| RNA06 | Prorrogação exige protocolo | Orientador aciona prorrogação de relatório com prazo expirado | Sistema gera protocolo automático à ProEx; relatório permanece bloqueado até resposta institucional | US40 |
| RNA07 | Fallback de integração SIGAA | Integração SIGAA indisponível durante pré-preenchimento de perfil | Campos mantidos em branco para preenchimento manual; usuário informado da indisponibilidade; acesso ao sistema não bloqueado | US27 |
| RNA08 | Campos obrigatórios de tarefa no kanban | Criação de nova tarefa pelo orientador | Tarefa exige título, responsável, prazo e categoria — envio bloqueado com destaque dos campos ausentes | US09 |
| RNA09 | Retenção e notificação de mensagens do canal | Mensagem enviada no canal orientador–bolsista | Registrada com timestamp e remetente; retida pelo período do vínculo + 12 meses após encerramento; destinatário notificado por e-mail em até 5 min | US38 |

### Módulo Administração do Sistema

| ID | Regra | Condição | Consequência | UC |
|---|---|---|---|---|
| RNAdm01 | Alterações de perfil e permissão rastreadas | Administrador Geral cria, edita, desativa ou remove conta ou permissão | Registro imediato no log de auditoria com timestamp, ator, usuário afetado e estado anterior/posterior | UC26 |
| RNAdm02 | Retenção de logs de auditoria | Geração de qualquer entrada no log | Log retido por no mínimo 12 meses; não editável nem excluível pelo Administrador; backup automático | UC27 |
| RNAdm03 | Confirmação obrigatória para parâmetros críticos | Edição de parâmetros globais (SMTP, endpoint SIGAA, intervalos de notificação) | Modal exibe resumo das mudanças; alteração só salva após confirmação explícita; registrada no log | UC28 |

### Módulo Gestão de Eventos

| ID | Regra | Condição | Consequência | US |
|---|---|---|---|---|
| RNE01 | QR Code único por inscrição | Inscrição confirmada pelo participante | Sistema gera QR Code individual e intransferível; QR inativado automaticamente após leitura no check-in | US19 · US35 |
| RNE02 | Vagas controladas automaticamente | Inscrição em evento com capacidade máxima atingida | Inscrito vai para lista de espera com posição na fila exibida no painel | US18 · US36 |
| RNE03 | Prazo de 48h na lista de espera | Vaga liberada por desistência ou cancelamento | Notificação ao próximo da fila; sem confirmação em 48h → vaga passa ao seguinte automaticamente | US36 |
| RNE04 | Check-in obrigatório para certificado | Geração de certificado de participação | Somente após confirmação de presença por QR Code; sem check-in → certificado não gerado | US16 · US17 |
| RNE05 | Tipo de participação reflete no certificado | Tipo selecionado na inscrição (ouvinte · apresentador · voluntário) | Incluído no texto do certificado; bloqueado para alteração após confirmação de presença | US35 |

### Módulo Noticiário e Oportunidades

| ID | Regra | Condição | Consequência | US |
|---|---|---|---|---|
| RNN01 | Feed filtrado por perfil por padrão | Usuário acessa o feed | Publicações filtradas por perfil e vínculo ativo aplicados automaticamente | US21 · US22 |
| RNN02 | Prazo crítico em destaque | Edital com prazo < 7 dias da publicação no sistema | Banner "URGENTE" exibido no card; notificação por e-mail enviada a usuários elegíveis | US21 |
| RNN03 | Preferências salvas entre sessões | Usuário aplica filtros no feed | Preferências persistidas no perfil e reaplicadas automaticamente na próxima sessão | US22 · US26 |
| RNN04 | Alertas segmentados por área | Orientador com área de pesquisa ou extensão cadastrada | Editais relevantes entregues separados do informe geral institucional | US21 · US24 |
| RNN05 | Publicação restrita ao setor | Secretário tenta publicar no feed | Publicação permitida somente no feed do setor vinculado à sua conta; outros setores bloqueados | US24 |

---

## 2. Requisitos Não Funcionais

> Os RNF especificam restrições e expectativas de qualidade do sistema independentes de funcionalidades específicas. Prefixos: **SEG** (Segurança) · **DES** (Desempenho) · **CON** (Confiabilidade) · **USA** (Usabilidade) · **ACE** (Acessibilidade) · **POR** (Portabilidade).

### 2.1 Segurança

| ID | Requisito | Descrição / Critério |
|---|---|---|
| RNF-SEG-01 | Autenticação obrigatória | Todos os usuários devem autenticar-se via credenciais institucionais (e-mail/senha). O sistema deve suportar integração com SSO institucional, vedando o acesso a qualquer recurso sem sessão válida. |
| RNF-SEG-02 | Controle de acesso por perfil (RBAC) | O sistema deve implementar controle de acesso baseado em perfis: Estudante/Bolsista · Orientador · Servidor/Secretário · Organizador de Eventos · Administrador. Cada perfil acessa apenas os recursos pertinentes ao seu vínculo. |
| RNF-SEG-03 | Conformidade com a LGPD | O tratamento de dados pessoais deve estar em conformidade com a Lei 13.709/2018 (LGPD), incluindo finalidade, necessidade, consentimento e mecanismo de exclusão de dados a pedido do titular. |
| RNF-SEG-04 | Criptografia de dados | Toda comunicação entre cliente e servidor deve usar TLS 1.2 ou superior. Dados sensíveis armazenados (senhas, documentos de vínculo, relatórios) devem ser criptografados em repouso. |
| RNF-SEG-05 | Gerenciamento de sessão | Sessões inativas por mais de 30 minutos devem ser encerradas automaticamente, exigindo nova autenticação. Os tokens de sessão devem ser regenerados após login e ações privilegiadas. |
| RNF-SEG-06 | Log de auditoria | Todas as operações críticas (aprovação de relatórios · publicação de editais · alterações de vínculo · geração de certificados) devem ser registradas com identificação do usuário, data/hora e ação realizada. |
| RNF-SEG-07 | Segurança de API | Todos os endpoints da API devem exigir token de autenticação válido. O sistema deve implementar proteção contra ataques comuns: CSRF · SQL Injection · XSS · limitação de taxa de requisições (rate limiting). |

### 2.2 Desempenho

| ID | Requisito | Descrição / Critério |
|---|---|---|
| RNF-DES-01 | Tempo de resposta geral | Páginas, listagens e consultas ao banco de dados devem carregar em no máximo 2 segundos sob carga normal (até 200 usuários simultâneos). |
| RNF-DES-02 | Tempo de resposta do Assistente com IA | O assistente deve retornar a resposta em no máximo 5 segundos para consultas à base de conhecimento. Consultas informativas simples devem atingir ≤ 3 s (critério de US01). |
| RNF-DES-03 | Disponibilidade do sistema | O sistema deve manter disponibilidade de 99,5% no período de 07h às 22h em dias úteis, tolerando no máximo 2,5 horas de indisponibilidade mensal nesse intervalo. |
| RNF-DES-04 | Escalabilidade de usuários | A arquitetura deve suportar no mínimo 500 usuários simultâneos sem degradação perceptível de desempenho, com capacidade de escalonamento horizontal quando necessário. |
| RNF-DES-05 | Geração de arquivos PDF | A geração automática de PDFs (relatórios de atividades e certificados de eventos) deve ser concluída em no máximo 10 segundos após a solicitação. |
| RNF-DES-06 | Leitura e registro via QR Code | O fluxo completo de leitura do QR Code e registro de presença deve ser concluído em no máximo 3 segundos. |

### 2.3 Confiabilidade

| ID | Requisito | Descrição / Critério |
|---|---|---|
| RNF-CON-01 | Recuperação de falhas | Em caso de falha crítica, o sistema deve ser restaurado em no máximo 4 horas. Deve existir mecanismo de failover que preserve operações em andamento (relatórios em preenchimento, inscrições em processamento). |
| RNF-CON-02 | Backup automático de dados | O sistema deve realizar cópias de segurança diárias de forma automática. A tolerância máxima à perda de dados é de 24 horas (RPO ≤ 24h). |
| RNF-CON-03 | Isolamento de módulos | Falha ou indisponibilidade do módulo de Assistente com IA não deve impactar o funcionamento dos módulos de Gestão de Vínculos e de Eventos. Os módulos devem ser independentes entre si. |

### 2.4 Usabilidade

| ID | Requisito | Descrição / Critério |
|---|---|---|
| RNF-USA-01 | Curva de aprendizado reduzida | Um usuário novo deve concluir a tarefa principal do seu perfil (registrar atividade, realizar inscrição em evento) em no máximo 15 minutos, sem treinamento prévio ou manual. |
| RNF-USA-02 | Consistência visual da interface | A interface deve seguir um sistema de design único com paleta de cores, tipografia e componentes padronizados, garantindo coerência visual em todos os módulos e telas. |
| RNF-USA-03 | Feedback imediato de ações | Toda ação do usuário deve gerar resposta visual em no máximo 1 segundo: confirmações de sucesso, mensagens de erro descritivas e indicadores de carregamento para operações assíncronas. |

### 2.5 Acessibilidade

| ID | Requisito | Descrição / Critério |
|---|---|---|
| RNF-ACE-01 | Conformidade com WCAG 2.1 Nível AA | A interface deve atender às diretrizes WCAG 2.1 no nível AA, garantindo acessibilidade para usuários com deficiências visuais, motoras ou cognitivas. |
| RNF-ACE-02 | Compatibilidade com leitores de tela | Todos os elementos interativos e informativos devem estar corretamente marcados com atributos ARIA (roles · labels · descriptions), garantindo navegação adequada por leitores de tela. |
| RNF-ACE-03 | Contraste mínimo de cores | Relação de contraste entre texto e plano de fundo: mínimo 4,5:1 para texto regular e 3:1 para texto grande (acima de 18pt), conforme critérios WCAG 2.1. |

### 2.6 Portabilidade

| ID | Requisito | Descrição / Critério |
|---|---|---|
| RNF-POR-01 | Compatibilidade com navegadores | O sistema deve funcionar corretamente nas duas versões mais recentes de Chrome · Firefox · Safari · Microsoft Edge, sem exigir configurações ou extensões adicionais. |
| RNF-POR-02 | Design responsivo | A interface deve se adaptar a smartphones, tablets e desktops de forma funcional e esteticamente adequada, sem perda de funcionalidade entre tamanhos de tela. |
| RNF-POR-03 | Acesso exclusivo via navegador | O sistema não deve exigir instalação de software, plugin ou aplicativo nativo. Todo acesso realizado via navegador web padrão. |

---

## 3. Mapeamento RF × RNF

A tabela cruza cada User Story com os RNFs que a impactam diretamente. A relação é bidirecional: cada RNF restringe ou amplia a implementação do RF, e cada RF pode demandar garantias específicas para ser considerado completo.

> US01–US06 e US28–US29 pertencem ao módulo **Assistente com IA**  
> US07–US15 e US30–US33 e US38–US40 pertencem a **Gestão de Vínculos**  
> US16–US20 e US34–US37 pertencem a **Gestão de Eventos**  
> US21–US25 pertencem a **Noticiário e Oportunidades**  
> US26–US27 pertencem a **Perfil e Autenticação**

### Assistente com IA

| US | User Story (síntese) | RNFs Relacionados |
|---|---|---|
| US01 | Estudante consulta assistente sobre processos institucionais | RNF-SEG-01 · RNF-SEG-02 · RNF-DES-01 · RNF-DES-02 · RNF-USA-01 · RNF-ACE-01 |
| US02 | Bolsista cria tarefa no kanban por comando de texto | RNF-SEG-01 · RNF-SEG-02 · RNF-DES-01 · RNF-DES-02 · RNF-CON-03 · RNF-USA-03 |
| US03 | Bolsista move card no kanban por comando de texto | RNF-SEG-01 · RNF-SEG-02 · RNF-DES-01 · RNF-DES-02 · RNF-CON-03 · RNF-USA-03 |
| US04 | Orientador consulta bolsistas sem relatório via assistente | RNF-SEG-01 · RNF-SEG-02 · RNF-DES-01 · RNF-DES-02 · RNF-CON-01 · RNF-USA-03 |
| US05 | Assistente encaminha dúvida não respondida ao setor | RNF-SEG-02 · RNF-DES-02 · RNF-DES-03 · RNF-CON-03 · RNF-USA-03 |
| US06 | Servidor obtém relatório de dúvidas frequentes do assistente | RNF-SEG-02 · RNF-DES-01 · RNF-USA-02 · RNF-CON-01 |
| US28 | Estudante vê tutorial contextual no primeiro acesso ao assistente | RNF-USA-01 · RNF-USA-02 · RNF-ACE-01 · RNF-ACE-02 · RNF-POR-02 |
| US29 | Bolsista registra horas no relatório por comando ao assistente | RNF-SEG-01 · RNF-SEG-03 · RNF-DES-01 · RNF-DES-02 · RNF-USA-03 · RNF-CON-03 |

### Gestão de Projetos e Vínculos

| US | User Story (síntese) | RNFs Relacionados |
|---|---|---|
| US07 | Bolsista registra atividades de dias anteriores (retroativo) | RNF-SEG-01 · RNF-SEG-03 · RNF-CON-01 · RNF-CON-02 · RNF-USA-01 |
| US08 | Bolsista recebe e-mail quando relatório é devolvido com observação | RNF-DES-03 · RNF-CON-01 · RNF-SEG-02 · RNF-USA-03 |
| US09 | Bolsista recebe notificação quando nova tarefa é atribuída | RNF-DES-03 · RNF-CON-01 · RNF-SEG-02 · RNF-USA-03 |
| US10 | Alerta automático ao orientador quando bolsista fica 7 dias sem lançamento | RNF-DES-03 · RNF-CON-01 · RNF-CON-02 · RNF-SEG-02 |
| US11 | Orientador aprova ou devolve relatório com observação obrigatória | RNF-SEG-01 · RNF-SEG-02 · RNF-SEG-06 · RNF-DES-01 · RNF-CON-01 · RNF-USA-03 |
| US12 | Orientador cria tarefas no kanban com título, prazo e responsável | RNF-SEG-01 · RNF-SEG-02 · RNF-DES-01 · RNF-USA-02 · RNF-USA-03 · RNF-CON-01 |
| US13 | Relatório final gerado automaticamente a partir dos mensais aprovados | RNF-DES-05 · RNF-CON-01 · RNF-CON-02 · RNF-SEG-03 · RNF-SEG-06 |
| US14 | Servidor PROCULT vê dashboard com status de todos os bolsistas do setor | RNF-SEG-02 · RNF-DES-01 · RNF-USA-01 · RNF-USA-02 · RNF-POR-02 · RNF-ACE-01 |
| US15 | Servidor PROCULT filtra bolsistas por status de relatório | RNF-SEG-02 · RNF-DES-01 · RNF-USA-02 · RNF-USA-03 · RNF-POR-02 |
| US30 | Bolsista recebe e-mail 3 dias antes do prazo do relatório mensal | RNF-DES-03 · RNF-CON-01 · RNF-SEG-02 · RNF-USA-03 |
| US31 | Bolsista visualiza dashboard com horas, tarefas abertas e próximos prazos | RNF-DES-01 · RNF-USA-01 · RNF-USA-02 · RNF-ACE-01 · RNF-POR-02 |
| US32 | Orientador visualiza dashboard com todos os orientandos e alertas de atraso | RNF-SEG-02 · RNF-DES-01 · RNF-USA-01 · RNF-USA-02 · RNF-CON-01 · RNF-POR-02 |
| US33 | Bolsista comenta em cards do kanban para registrar progresso | RNF-SEG-01 · RNF-SEG-06 · RNF-DES-01 · RNF-USA-03 · RNF-CON-01 |
| US38 | Bolsista envia mensagens ao orientador dentro do sistema | RNF-SEG-01 · RNF-SEG-03 · RNF-SEG-06 · RNF-DES-03 · RNF-CON-02 |
| US39 | Sistema avisa bolsista quando campo de horas não foi preenchido antes do envio | RNF-SEG-01 · RNF-USA-03 · RNF-CON-01 · RNF-DES-01 |
| US40 | Orientador aciona prorrogação de relatório expirado pelo sistema | RNF-SEG-01 · RNF-SEG-02 · RNF-SEG-06 · RNF-DES-03 · RNF-CON-01 |

### Gestão de Eventos

| US | User Story (síntese) | RNFs Relacionados |
|---|---|---|
| US16 | Participante recebe certificado automático após presença confirmada | RNF-DES-05 · RNF-CON-01 · RNF-SEG-03 · RNF-SEG-06 · RNF-USA-03 |
| US17 | Participante baixa certificado em PDF com QR Code de validação | RNF-DES-05 · RNF-SEG-03 · RNF-POR-01 · RNF-POR-02 · RNF-CON-02 |
| US18 | Organizador tem controle automático de vagas e lista de espera | RNF-DES-01 · RNF-DES-04 · RNF-CON-01 · RNF-USA-03 · RNF-CON-03 |
| US19 | Organizador realiza check-in por QR Code | RNF-DES-06 · RNF-DES-04 · RNF-SEG-01 · RNF-POR-02 · RNF-ACE-01 |
| US20 | Organizador vê contador de check-ins por trilha em tempo real | RNF-DES-01 · RNF-DES-04 · RNF-USA-02 · RNF-USA-03 · RNF-POR-02 |
| US34 | Organizador cria evento com múltiplas trilhas simultâneas | RNF-SEG-02 · RNF-DES-01 · RNF-USA-01 · RNF-USA-02 · RNF-CON-03 |
| US35 | Participante se inscreve com tipo específico de participação | RNF-SEG-01 · RNF-SEG-03 · RNF-DES-01 · RNF-USA-02 · RNF-CON-01 |
| US36 | Participante entra na lista de espera e é notificado quando vaga abre | RNF-DES-03 · RNF-CON-01 · RNF-SEG-02 · RNF-USA-03 |
| US37 | Organizador acessa painel estratégico com taxa de presença e exportação CSV | RNF-DES-01 · RNF-DES-04 · RNF-USA-02 · RNF-USA-03 · RNF-POR-02 · RNF-ACE-01 |

### Noticiário e Oportunidades

| US | User Story (síntese) | RNFs Relacionados |
|---|---|---|
| US21 | Estudante recebe notificação por e-mail de editais compatíveis com seu perfil | RNF-SEG-02 · RNF-SEG-03 · RNF-DES-03 · RNF-CON-02 |
| US22 | Estudante filtra o feed por categoria e salva preferências | RNF-DES-01 · RNF-USA-02 · RNF-USA-03 · RNF-SEG-02 |
| US23 | Estudante calouro recebe orientações passo a passo sobre processos acadêmicos | RNF-DES-02 · RNF-USA-01 · RNF-USA-02 · RNF-ACE-01 · RNF-ACE-02 · RNF-POR-02 |
| US24 | Servidor de setor publica editais e notícias no feed do seu setor | RNF-SEG-01 · RNF-SEG-02 · RNF-SEG-06 · RNF-USA-02 · RNF-POR-02 · RNF-DES-01 |
| US25 | Estudante se inscreve em evento pelo card do feed sem sair da tela | RNF-SEG-01 · RNF-DES-01 · RNF-USA-03 · RNF-POR-02 · RNF-ACE-01 |

### Perfil e Autenticação

| US | User Story (síntese) | RNFs Relacionados |
|---|---|---|
| US26 | Usuário controla quais categorias de notificações recebe por e-mail | RNF-SEG-02 · RNF-SEG-03 · RNF-USA-02 · RNF-CON-01 |
| US27 | Perfil pré-preenchido com dados do vínculo institucional do SIGAA | RNF-SEG-01 · RNF-SEG-03 · RNF-SEG-04 · RNF-USA-01 · RNF-CON-01 |

---

## Legenda de Prefixos

| Prefixo | Categoria | Abrangência |
|---|---|---|
| RNF-SEG | Segurança | Autenticação · autorização · criptografia · proteção de dados · logs de auditoria |
| RNF-DES | Desempenho | Tempo de resposta · disponibilidade · escalabilidade · eficiência de operações |
| RNF-CON | Confiabilidade | Recuperação de falhas · backup · isolamento de módulos |
| RNF-USA | Usabilidade | Curva de aprendizado · consistência visual · feedback de ações |
| RNF-ACE | Acessibilidade | WCAG 2.1 AA · leitores de tela · contraste de cores |
| RNF-POR | Portabilidade | Compatibilidade de navegadores · responsividade · acesso sem instalação |
