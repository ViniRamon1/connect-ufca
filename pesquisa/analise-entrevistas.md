# Análise das Entrevistas e Benchmarking

> Promessa 02 — Entregável 1  
> Equipe 11 · Antônio Lô · Vinicius Ramon · Engenharia de Requisitos · 2026

---

## Perfil dos Entrevistados

| Entrevista | Perfil | Vínculo | Ferramentas | Avaliação da IA |
|---|---|---|---|---|
| E1 | Estudante de Graduação | Geral / Calouro | 3–4 ferramentas | Impacto Moderado |
| E2 | Aluno Bolsista | FUNCAP (PIBIC-AF) | 5+ ferramentas | Impacto Altíssimo |
| E3 | Servidor PROCULT | Gestor de Bolsistas | 3–4 ferramentas | Impacto Altíssimo |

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

## Padrões Recorrentes

| Padrão identificado | E1 | E2 | E3 | Impacto |
|---|:---:|:---:|:---:|---|
| Fragmentação de ferramentas (3+ canais) | Sim | Sim | Sim | Alto |
| Descoberta tardia de editais e prazos | Sim | Sim | — | Alto |
| Comunicação informal sem rastreamento (WhatsApp) | — | Sim | Sim | Alto |
| Ausência de histórico organizado de atividades | — | Sim | Sim | Alto |
| Processos burocráticos sem orientação passo a passo | Sim | — | — | Médio |
| Pendências institucionais não registradas gerando bloqueios | — | Sim | Sim | Alto |

---

## Validação Quantitativa

| Indicador | Resultado |
|---|---|
| Dificuldade para localizar informações institucionais | Grau médio (3/5) nos 3 perfis |
| Ferramentas utilizadas rotineiramente | 67% usam 3–4; 33% usam 5 ou mais |
| Impacto percebido do assistente com IA | 67% Altíssimo · 33% Moderado · 0% Baixo |
| Situações mais vivenciadas | Descoberta tardia de editais (67%) · Atrasos em certificados (67%) |

---

## Síntese do Benchmarking

| Funcionalidade | Referência | Padrão identificado | Diferencial UFCA Connect |
|---|---|---|---|
| Assistente com IA | Intercom · Notion AI | Contexto + execução de ações | Domínio acadêmico nativo |
| Gestão de tarefas | Linear · Asana | Criação por linguagem natural | Aprovação hierárquica orientador |
| Relatório de atividades | Clockify · Harvest | Retroativo + aprovação em fluxo | Descrição livre, não timesheet |
| Gestão de eventos | Sympla · Eventbrite | Inscrição + check-in integrado | Certificado automático pós-check-in |
| Feed institucional | LinkedIn · Slack | Feed filtrado por interesse | Personalizado por vínculo ativo |
| Hub de Inovação | Product Hunt · F6S | Vitrine pública + processo de incubação | Radar FINEP/CNPq/SEBRAE + rede de mentores regional |

---

## Insumos para os Próximos Artefatos

### Personas prioritárias
1. **Calouro desorientado** — sem saber a quem recorrer, perde prazos críticos
2. **Bolsista com múltiplas ferramentas** — eficiente, sobrecarregado pela dispersão
3. **Servidor gestor de bolsistas** — depende de cobranças manuais, sem visibilidade

### Requisitos emergentes de alta prioridade

**Módulo Assistente com IA (→ US01, US23, US28, US29)**
- O sistema deve orientar o estudante passo a passo em processos burocráticos com etapas e prazos em sequência
- O assistente deve responder dúvidas institucionais com próximas etapas e prazos vigentes, cobrindo PRAE, PRPI, PROEX, PROCULT e PROGRAD
- O assistente deve exibir tutorial contextual no primeiro acesso para reduzir a barreira de adoção
- O assistente deve aceitar registros de horas por comando de texto, eliminando navegação manual

**Módulo Gestão de Vínculos (→ US07, US10, US13, US30, US31, US32)**
- O sistema deve notificar sobre editais compatíveis com antecedência mínima de 7 dias
- O sistema deve alertar o gestor quando bolsista não registra atividades por mais de 7 dias corridos
- O relatório final deve ser gerado automaticamente a partir dos relatórios mensais aprovados
- O sistema deve alertar o bolsista com 3 dias de antecedência antes do prazo de envio do relatório mensal
- O sistema deve prover dashboard consolidado para bolsista (horas, tarefas, prazos) e orientador (todos os orientandos, indicadores visuais)

**Módulo Gestão de Eventos (→ US16, US18, US34, US35, US36)**
- O sistema deve gerar certificados automaticamente após confirmação de presença por QR Code
- O sistema deve suportar múltiplas trilhas simultâneas com controle de vagas independente por trilha
- O sistema deve registrar o tipo de participação (ouvinte, apresentador, voluntário) e refletir no certificado

**Módulo Hub de Inovação (→ US38, US39, US40, US41)**
- O sistema deve centralizar a candidatura à incubação com formulário e canvas de negócio online
- O sistema deve notificar empreendedores sobre editais de inovação compatíveis com a área do projeto
- O sistema deve viabilizar agendamento de mentoria sem troca de e-mails ou WhatsApp
