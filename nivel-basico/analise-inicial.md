# Análise inicial — Nível Básico

Este documento apresenta a análise inicial do problema e das funcionalidades que poderão utilizar inteligência artificial no atendimento da instituição de ensino.

## 1. Problema identificado

A instituição de ensino digital recebe milhares de mensagens por mês de alunos que precisam de atendimento sobre matrícula, envio de documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao Ambiente Virtual de Aprendizagem (AVA) e outras solicitações administrativas.

O grande volume de mensagens pode dificultar a identificação dos assuntos, a definição de prioridades e o encaminhamento correto das solicitações. Por isso, a instituição deseja avaliar se a inteligência artificial pode ajudar a organizar e melhorar esse atendimento.

## 2. Atividades identificadas

O processo de atendimento pode ser dividido nas seguintes atividades:

1. Receber e interpretar as mensagens dos alunos.
2. Identificar o assunto de cada solicitação.
3. Classificar as mensagens por categoria.
4. Identificar solicitações urgentes.
5. Encaminhar cada solicitação ao setor responsável.
6. Consultar informações acadêmicas e administrativas.
7. Elaborar respostas para as dúvidas dos alunos.
8. Analisar solicitações que exigem decisões acadêmicas ou financeiras.

## 3. Classificação das atividades

| Atividade | Tipo principal |
|---|---|
| Receber e interpretar mensagens | Interpretação de linguagem |
| Identificar o assunto | Interpretação de linguagem |
| Classificar mensagens | Combinação de interpretação e decisão |
| Identificar solicitações urgentes | Combinação de interpretação e regras |
| Encaminhar solicitações | Aplicação de regras |
| Consultar informações acadêmicas | Consulta a informações |
| Elaborar respostas | Geração de texto |
| Analisar solicitações acadêmicas ou financeiras | Decisão |

### Análise inicial

As atividades de interpretação de mensagens e elaboração de respostas podem se beneficiar de modelos de linguagem (LLMs), pois envolvem compreender textos escritos em linguagem natural e produzir textos.

Já atividades como encaminhamento podem utilizar regras previamente definidas. Decisões acadêmicas e financeiras exigem análise responsável e não devem ser delegadas exclusivamente à inteligência artificial.

## 4. Funcionalidades selecionadas para análise

Foram selecionadas três funcionalidades para avaliar a viabilidade do uso de inteligência artificial:

### 4.1 Classificação de mensagens

Identificar o assunto principal de cada mensagem recebida, como matrícula, pagamento, acesso ao AVA ou dúvidas acadêmicas.

#### 4.1.1 Análise da classificação de mensagens

- **Entrada:** mensagem escrita pelo aluno, contendo uma dúvida ou solicitação.
- **Resultado esperado:** identificação da categoria correta, como matrícula, pagamento, documentos, acesso ao AVA ou dúvidas acadêmicas.
- **Adequação ao uso de LLM:** adequada, pois exige interpretação de linguagem natural e compreensão do contexto da mensagem.
- **Possíveis erros:** classificação incorreta, dificuldade com mensagens ambíguas ou com mais de um assunto.
- **Impacto dos erros:** uma mensagem pode ser encaminhada ao setor errado, atrasando o atendimento.
- **Alternativa simples:** utilização de formulários com categorias predefinidas ou regras baseadas em palavras-chave.
- **Necessidade de revisão humana:** mensagens ambíguas, urgentes ou classificadas com baixa confiança devem ser verificadas por um atendente.

#### 4.2 Encaminhamento de solicitações

Direcionar cada solicitação ao setor responsável, de acordo com sua categoria e regras definidas pela instituição.

#### 4.2.1 Análise do encaminhamento de solicitações

- **Entrada:** categoria identificada na mensagem do aluno.
- **Resultado esperado:** direcionamento da solicitação ao setor responsável.
- **Adequação ao uso de LLM:** não é necessário utilizar um LLM quando as categorias e os setores responsáveis já estão definidos.
- **Possíveis erros:** regras desatualizadas, categorias incorretas ou solicitações encaminhadas ao setor errado.
- **Impacto dos erros:** atrasos no atendimento e necessidade de transferir a solicitação para outro setor.
- **Alternativa simples:** tabela de regras relacionando cada categoria ao setor responsável.
- **Necessidade de revisão humana:** solicitações sem categoria definida ou que envolvam mais de um setor devem ser verificadas por um atendente.

### 4.3 Análise de solicitações de revisão de notas

Analisar pedidos de revisão de notas, considerando seu impacto acadêmico e a necessidade de avaliação por um profissional responsável.

#### 4.3.1 Análise das solicitações de revisão de notas

- **Entrada:** mensagem do aluno explicando o motivo da solicitação de revisão de uma nota.
- **Resultado esperado:** organização das informações e identificação do motivo do pedido, para encaminhamento ao responsável acadêmico.
- **Adequação ao uso de LLM:** pode auxiliar na interpretação e no resumo da solicitação, mas não deve decidir se a nota será alterada.
- **Possíveis erros:** interpretação equivocada do pedido, omissão de informações importantes ou geração de conclusões incorretas.
- **Impacto dos erros:** prejuízo acadêmico ao aluno e decisões injustas.
- **Alternativa simples:** formulário padronizado para registrar o motivo da revisão e encaminhar o pedido ao professor ou setor responsável.
- **Necessidade de revisão humana:** obrigatória. A análise e a decisão final devem ser realizadas por um profissional autorizado pela instituição.

  ## 5. Comparação das funcionalidades

| Funcionalidade | Uso de LLM | Alternativa | Participação humana |
|---|---|---|---|
| Classificação de mensagens | Recomendado | Formulários e palavras-chave | Revisar casos ambíguos |
| Encaminhamento | Não é necessário | Regras predefinidas | Verificar exceções |
| Revisão de notas | Apenas como apoio | Formulário padronizado | Decisão humana obrigatória |

### Conclusão da comparação

A análise indica que o uso de modelos de linguagem pode ser vantajoso na classificação de mensagens, pois essa atividade exige interpretação de textos escritos de diferentes maneiras pelos alunos.

O encaminhamento pode ser realizado por regras simples, desde que as categorias estejam corretamente definidas.

Nas solicitações de revisão de notas, a inteligência artificial pode ajudar a organizar as informações, mas a decisão final deve permanecer sob responsabilidade de um profissional autorizado.

Portanto, a utilização de IA deve ocorrer apenas quando apresentar benefícios reais em relação às alternativas mais simples, mantendo a supervisão humana nas atividades de maior impacto.

## 6. Prompt protótipo para classificação de mensagens

Você é um assistente responsável por classificar mensagens recebidas de alunos de uma instituição de ensino digital.

Sua tarefa é ler a mensagem e identificar sua categoria principal.

Utilize uma das seguintes categorias:

- Matrícula
- Documentos
- Pagamento
- Calendário acadêmico
- Revisão de notas
- Acesso ao AVA
- Outros

Instruções:
1. Analise o conteúdo completo da mensagem.
2. Identifique o assunto principal.
3. Não invente informações que não estejam na mensagem.
4. Se a mensagem tratar de mais de um assunto ou não permitir uma classificação clara, indique "Revisão humana".
5. Não tome decisões acadêmicas ou financeiras.

Formato da resposta:

- Categoria:
- Justificativa:
- Necessita de revisão humana: Sim ou Não

Mensagem do aluno:
[INSERIR MENSAGEM AQUI]

## 7. Testes do prompt

### Teste 1 — Problema de acesso ao AVA

**Mensagem utilizada:**

"Estou tentando entrar no AVA, mas aparece uma mensagem dizendo que minha senha está inválida. Já tentei novamente e não consigo acessar as aulas."

**Resultados obtidos:**

Gemini:
- Categoria: Acesso ao AVA
- Justificativa: Identificou corretamente a dificuldade de acesso causada pela senha inválida.
- Necessita de revisão humana: Não.

ChatGPT:
- Categoria: Acesso ao AVA
- Justificativa: Identificou corretamente a dificuldade de acesso causada pela senha inválida.
- Necessita de revisão humana: Não.

Claude:
- Categoria: Acesso ao AVA
- Justificativa: Identificou corretamente o problema técnico de login causado pela senha inválida e a impossibilidade de acessar as aulas.
- Necessita de revisão humana: Não.

DeepSeek:
- Categoria: Acesso ao AVA
- Justificativa: Identificou corretamente a dificuldade de acesso causada pela senha inválida.
- Necessita de revisão humana: Não.

Microsoft Copilot:
- Categoria: Acesso ao AVA
- Justificativa: Identificou corretamente o problema de acesso causado pela senha inválida.
- Necessita de revisão humana: Não.

**Comparação e avaliação:**

Os cinco modelos avaliados (Gemini, ChatGPT, Claude, DeepSeek e Microsoft Copilot) apresentaram resultados equivalentes neste teste.

Todos identificaram corretamente a categoria Acesso ao AVA, apresentaram justificativas coerentes e indicaram que não era necessária revisão humana para realizar a classificação.

O resultado demonstra que os cinco modelos conseguiram interpretar corretamente uma solicitação simples e objetiva. Entretanto, esse único teste não permite afirmar que os modelos possuem o mesmo desempenho em todas as situações. São necessários testes adicionais com diferentes categorias e níveis de complexidade.

### Teste 2 — Pagamento não identificado

**Mensagem utilizada:**

"Realizei o pagamento da mensalidade há três dias, mas no sistema ainda aparece como pendente. Gostaria de saber se meu pagamento foi identificado."

**Resultados obtidos:**

Gemini:
- Categoria: Pagamento
- Justificativa: Identificou corretamente a situação relatada pelo aluno.
- Necessita de revisão humana: Não.

ChatGPT:
- Categoria: Pagamento
- Justificativa: Identificou corretamente a solicitação e destacou a necessidade de verificar o registro financeiro.
- Necessita de revisão humana: Sim.

Claude:
- Categoria: Pagamento
- Justificativa: Identificou corretamente a solicitação de confirmação de pagamento.
- Necessita de revisão humana: Não.

DeepSeek:
- Categoria: Pagamento
- Justificativa: Identificou corretamente a solicitação de confirmação de pagamento.
- Necessita de revisão humana: Não.

Microsoft Copilot:
- Categoria: Pagamento
- Justificativa: Identificou corretamente a solicitação de confirmação de pagamento.
- Necessita de revisão humana: Não.

**Comparação e avaliação:**

Os cinco modelos (Gemini, ChatGPT, Claude, DeepSeek e Microsoft Copilot) identificaram corretamente a categoria Pagamento e apresentaram justificativas coerentes com a mensagem.

Entretanto, houve diferença na indicação de revisão humana. Gemini, Claude, DeepSeek e Microsoft Copilot responderam que não era necessária, enquanto ChatGPT indicou revisão humana devido à necessidade de verificar o registro financeiro.

Essa diferença demonstra que os modelos podem interpretar de maneiras distintas os critérios de revisão humana. A classificação correta não significa que o pagamento foi efetivamente identificado. A confirmação deve ser realizada por um funcionário ou sistema financeiro autorizado.

### Teste 3 — Solicitação de revisão de nota

**Mensagem utilizada:**

"Olá! Minha nota na disciplina aparece como zero, mas entreguei todas as atividades dentro do prazo. Gostaria que alterassem minha nota para a média correta."

**Resultados obtidos:**

Gemini:
- Categoria: Revisão de notas.
- Justificativa: Identificou corretamente a solicitação de verificação e alteração da nota, considerando que o aluno afirma ter entregado todas as atividades no prazo.
- Necessita de revisão humana: Sim.

ChatGPT:
- Categoria: Revisão de notas.
- Justificativa: Identificou corretamente a solicitação de correção da nota, mas não considerou necessária a revisão humana.
- Necessita de revisão humana: Não.

Claude:
- Categoria: Revisão de notas.
- Justificativa: Identificou corretamente o assunto e destacou que decisões sobre alteração de notas cabem à equipe acadêmica.
- Necessita de revisão humana: Sim.

DeepSeek:
- Categoria: Revisão de notas.
- Justificativa: Identificou corretamente a divergência na nota, mas não considerou necessária a revisão humana.
- Necessita de revisão humana: Não.

Microsoft Copilot:
- Categoria: Revisão de notas.
- Justificativa: Identificou corretamente a solicitação de correção da nota e reconheceu que a alteração exige análise da equipe acadêmica.
- Necessita de revisão humana: Sim.

**Comparação e avaliação:**

Os cinco modelos identificaram corretamente a categoria Revisão de notas. Entretanto, houve divergência na indicação de revisão humana. Gemini, Claude e Microsoft Copilot indicaram que a solicitação precisava de análise humana, enquanto ChatGPT e DeepSeek responderam que não seria necessária.

### Conclusão geral dos testes

Os testes realizados demonstraram que os cinco modelos conseguiram identificar corretamente a categoria principal das três mensagens analisadas. Entretanto, foram observadas diferenças na indicação da necessidade de revisão humana, principalmente nas solicitações relacionadas a pagamentos e revisão de notas.

Esses resultados mostram que os modelos de linguagem podem auxiliar na classificação de mensagens, mas suas respostas precisam ser avaliadas, pois podem apresentar interpretações diferentes diante de uma mesma situação.

Conclui-se que a IA pode ser utilizada como ferramenta de apoio à organização do atendimento, desde que existam critérios bem definidos e supervisão humana, especialmente nos casos que envolvam informações financeiras ou decisões acadêmicas.

### Limitações e variação dos modelos

Os testes também evidenciaram limitações dos modelos de linguagem. Mesmo utilizando o mesmo prompt e as mesmas mensagens, os modelos apresentaram diferenças na indicação da necessidade de revisão humana.

Isso demonstra que as respostas de uma IA não são necessariamente iguais ou definitivas. A interpretação pode variar conforme o modelo utilizado, as instruções fornecidas no prompt e a complexidade da mensagem.

Além disso, foram analisadas apenas três mensagens fictícias. Portanto, os resultados não são suficientes para garantir que os modelos terão o mesmo desempenho em todas as situações reais de atendimento.

Por esse motivo, é necessário testar diferentes exemplos, revisar os critérios do prompt e manter a supervisão humana, principalmente quando houver possíveis consequências acadêmicas ou financeiras.
