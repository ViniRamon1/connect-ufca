# Análise das Entrevistas e Benchmarking

> Promessa 02 — Entregável 1 (atualizado v1.7.0 — 4 entrevistas)  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026

---

## Perfil dos Entrevistados

| Entrevista | Perfil | Vínculo | Ferramentas | Avaliação da IA |
|---|---|---|---|---|
| E1 | Estudante de Graduação | Geral / Calouro | 3–4 ferramentas | Impacto Moderado |
| E2 | Aluno Bolsista | FUNCAP (PIBIC-AF) | 5+ ferramentas | Impacto Altíssimo |
| E3 | Servidor PROCULT | Gestor de Bolsistas | 3–4 ferramentas | Impacto Altíssimo |
| E4 | Professor / Orientador Acadêmico | 3 projetos de extensão (UFCA) | 3–4 ferramentas | Impacto Moderado |

---

## Análise Individual

### E1 — Estudante de Graduação (Calouro)

**Pontos de dor:**
- Aproveitamento de disciplinas sem orientação: coordenação informava um erro por vez, exigindo impressão do formulário mais de 3 vezes
- Prazo de matrícula não comunicado — perda de um período letivo
- Para resolver dúvidas: site → amigos → presencial — processo longo e informal
- Informação sobre eventos chega apenas por Instagram ou divulgação em sala

**Necessidades:**
- Mapa interativo da faculdade
- Textos curtos e pontuados sobre trâmites e processos
- Aba centralizada com formulários (aproveitamento, extensão, etc.)
- Informações sobre auxílios e grade curricular

> *"A coordenação não me ajudou em nada, pelo contrário, todas as vezes que eu ia entregar o formulário eles explicavam apenas um dos erros."*

---

### E2 — Aluno Bolsista (FUNCAP)

**Pontos de dor:**
- Pendências na PRPI não registradas corretamente bloqueiam o pagamento da bolsa — problema recorrente
- Comunicação com orientadora via WhatsApp — sem histórico organizado
- Uso de Trello e bloco de notas sem contexto institucional
- Descoberta tardia de editais relevantes

**Necessidades:**
- Centralização de ferramentas com contexto acadêmico nativo
- Alertas automáticos sobre editais compatíveis com o perfil
- Canal formal de comunicação com orientador no sistema

> *"O estresse burocrático é só para quando tem um BO na PRPI, porque você só recebe bolsa se não tiver nenhuma pendência. Só que às vezes essas pendências ocorrem porque eles não registram no sistema."*

---

### E3 — Servidor PROCULT (Gestor de Bolsistas)

**Pontos de dor:**
- Sem sistema centralizado para relatórios semanais, histórico e relatório final
- Dependência de cobranças manuais pelo WhatsApp para evitar atrasos
- Impossibilidade de reconstruir histórico quando relatório final diverge do semestre
- Checagens manuais de matrícula ativa e pendências no SIGAA

**Necessidades:**
- Histórico de atividades com alerta automático de atraso
- Geração automática do relatório final a partir dos semanais aprovados
- Dashboard centralizado com status de cada bolsista

> *"Se o sistema me avisasse automaticamente quando um bolsista não entregou o relatório semanal, eu já conseguiria agir antes de virar um problema maior."*

---

### E4 — Professor / Orientador Acadêmico

**Dados do survey (quantitativo):**

| Indicador | Resposta |
|---|---|
| Dificuldade de localizar informações (1=Muito Difícil a 5=Muito Fácil) | **1 / 5 — Muito Difícil** |
| Ferramentas utilizadas | 3–4 ferramentas |
| Situações problemáticas vivenciadas | Edital com prazo muito próximo · Projeto sem visibilidade ou conexão com mentores |
| Impacto percebido do assistente com IA | Moderado |

**Pontos de dor (entrevista qualitativa):**
- Editais dispersos em páginas específicas de cada setor; canal informe UFCA sobrecarregado — alta chance de perder informação crítica
- Acompanhamento de 20+ voluntários de extensão sem sistema: delega a estudante líder como workaround frágil e não rastreável
- Aprovação de relatórios no SIGAA é inteiramente manual: precisa lembrar de entrar periodicamente ou ser lembrado pelo próprio aluno
- Campo de horas frequentemente esquecido pelos alunos no SIGAA — sem validação automática ou lembrete antes do envio
- Relatório com prazo expirado fica bloqueado no sistema — requer contato manual com ProEx para correção retroativa

**Necessidades:**
- Feed unificado de editais (ensino, pesquisa, extensão) com filtro por área e perfil do orientador
- Dashboard de orientandos com status de relatórios, horas e alertas automáticos de atraso
- Notificações automáticas para prazos críticos, retirando sobrecarga de atenção para rotinas automatizáveis
- Delegação de tarefas por linguagem natural ao assistente com histórico rastreável
- Consulta consolidada de desempenho por estudante em texto estruturado

> *"Seria ótimo, porque a grande dificuldade que a gente tem hoje é filtrar a informação. Você tem uma base distribuída, cheia de informação, com vários locais, mas não é nada integrado."*

---

## Padrões Recorrentes

| Padrão identificado | E1 | E2 | E3 | E4 | Impacto |
|---|:---:|:---:|:---:|:---:|---|
| Fragmentação de ferramentas (3+ canais) | Sim | Sim | Sim | Sim | Alto |
| Descoberta tardia de editais e prazos | Sim | Sim | — | Sim | Alto |
| Comunicação informal sem rastreamento (WhatsApp) | — | Sim | Sim | — | Alto |
| Ausência de histórico organizado de atividades | — | Sim | Sim | Sim | Alto |
| Processos burocráticos sem orientação passo a passo | Sim | — | — | — | Médio |
| Pendências institucionais não registradas gerando bloqueios | — | Sim | Sim | Sim | Alto |
| Sobrecarga do canal de notificação institucional (informe UFCA) | — | Sim | — | Sim | Alto |

---

## Validação Quantitativa

| Indicador | Resultado |
|---|---|
| Dificuldade para localizar informações institucionais | Grau 1–3/5 nos 4 perfis; E4 reportou grau máximo de dificuldade (1/5 — Muito Difícil) |
| Ferramentas utilizadas rotineiramente | 75% usam 3–4; 25% usam 5 ou mais |
| Impacto percebido do assistente com IA | 50% Altíssimo · 50% Moderado · 0% Baixo |
| Situações mais vivenciadas | Descoberta tardia de editais (75% — E1, E2, E4) · Atrasos em certificados (25% — E1) |

---

## Síntese do Benchmarking

| Funcionalidade | Referência | Padrão identificado | Diferencial UFCA Connect |
|---|---|---|---|
| Assistente com IA | Intercom · Notion AI | Contexto + execução de ações | Domínio acadêmico nativo |
| Gestão de tarefas | Linear · Asana | Criação por linguagem natural | Aprovação hierárquica orientador |
| Relatório de atividades | Clockify · Harvest | Retroativo + aprovação em fluxo | Descrição livre, não timesheet |
| Gestão de eventos | Sympla · Eventbrite | Inscrição + check-in integrado | Certificado automático pós-check-in |
| Feed institucional | LinkedIn · Slack | Feed filtrado por interesse | Personalizado por vínculo ativo |

---

## Insumos para os Próximos Artefatos

### Personas prioritárias
1. **Calouro desorientado** — sem saber a quem recorrer, perde prazos críticos (E1)
2. **Bolsista com múltiplas ferramentas** — eficiente, sobrecarregado pela dispersão (E2)
3. **Servidor gestor de bolsistas** — depende de cobranças manuais, sem visibilidade (E3)
4. **Professor orientador com muitos orientandos** — delega acompanhamento informalmente, perde informação em sobrecarga de e-mails (E4)

### Requisitos emergentes de alta prioridade

**Módulo Assistente com IA (→ US01, US02, US04, US23, US28, US29)**
- O sistema deve orientar o estudante passo a passo em processos burocráticos com etapas e prazos em sequência
- O assistente deve responder dúvidas institucionais com próximas etapas e prazos vigentes, cobrindo PRAE, PRPI, PROEX, PROCULT e PROGRAD
- O assistente deve exibir tutorial contextual no primeiro acesso para reduzir a barreira de adoção
- O assistente deve aceitar registros de horas por comando de texto, eliminando navegação manual
- O assistente deve aceitar consultas de desempenho consolidado por orientando, retornando dados estruturados em texto (E4)

**Módulo Gestão de Vínculos (→ US07, US10, US11, US13, US30, US31, US32)**
- O sistema deve notificar sobre editais compatíveis com antecedência mínima de 7 dias
- O sistema deve alertar o gestor quando bolsista não registra atividades por mais de 7 dias corridos
- O relatório final deve ser gerado automaticamente a partir dos relatórios mensais aprovados
- O sistema deve alertar o bolsista com 3 dias de antecedência antes do prazo de envio do relatório mensal
- O sistema deve prover dashboard consolidado para bolsista (horas, tarefas, prazos) e orientador (todos os orientandos, indicadores visuais)
- O sistema deve validar se o campo de horas está preenchido antes de permitir envio do relatório, exibindo alerta ao aluno (E4)

**Módulo Gestão de Eventos (→ US16, US18, US34, US35, US36)**
- O sistema deve gerar certificados automaticamente após confirmação de presença por QR Code
- O sistema deve suportar múltiplas trilhas simultâneas com controle de vagas independente por trilha
- O sistema deve registrar o tipo de participação (ouvinte, apresentador, voluntário) e refletir no certificado

**Módulo Noticiário e Oportunidades (→ US21, US22, US24)**
- O sistema deve unificar editais de todas as pró-reitorias em um único feed filtrado por área e perfil do usuário (E4)
- O sistema deve permitir que orientadores recebam alertas segmentados de editais de pesquisa e extensão, separados dos editais gerais (E4)

