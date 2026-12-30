
# Evolução dos Prompts — Nível Intermediário

## 1. Objetivo

Esta etapa tem como objetivo aprimorar o prompt utilizado na classificação de mensagens de alunos de uma instituição de ensino digital.

Serão desenvolvidas três versões, com melhorias progressivas e documentadas. Os resultados serão comparados para identificar os efeitos das alterações.

## 2. Prompt V1 — Versão inicial

A V1 corresponde ao prompt utilizado no Nível Básico. Ela será utilizada como referência para avaliar as melhorias das próximas versões.

### Prompt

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

### 2.1 Características da V1

- Utiliza categorias previamente definidas.
- Solicita uma justificativa para a classificação.
- Orienta a não inventar informações.
- Prevê revisão humana em situações ambíguas ou com mais de um assunto.
- Não detalha critérios específicos para identificar incertezas.

### 2.2 Papel da V1 na comparação

A V1 será a versão de referência. As próximas versões serão avaliadas considerando os mesmos casos de teste, permitindo observar se as alterações melhoraram a classificação e o encaminhamento das mensagens.

## 3. Próximas versões

- **V2:** melhoria dos critérios para mensagens ambíguas e com mais de um assunto.
- **V3:** inclusão de orientações mais precisas sobre incerteza e encaminhamento para análise humana.

## 4. Prompt V2 — Tratamento de ambiguidades e múltiplos assuntos

### 4.1 Objetivo da melhoria

A V2 foi desenvolvida para reduzir erros na classificação de mensagens que apresentam mais de um assunto, informações contraditórias ou dúvidas que não permitem identificar claramente a solicitação principal.

A melhoria consiste em detalhar os critérios que devem ser utilizados para identificar essas situações e encaminhá-las para revisão humana.

### 4.2 Prompt

Você é um assistente responsável por classificar mensagens recebidas de alunos de uma instituição de ensino digital.

Sua tarefa é ler a mensagem completa e identificar sua categoria principal.

Utilize exclusivamente uma das seguintes categorias:

- Matrícula
- Documentos
- Pagamento
- Calendário acadêmico
- Revisão de notas
- Acesso ao AVA
- Outros

Instruções:

1. Analise o conteúdo completo da mensagem antes de classificá-la.
2. Identifique a solicitação principal do aluno.
3. Não invente informações nem presuma dados que não foram apresentados.
4. Quando houver mais de um assunto, verifique se existe uma solicitação claramente predominante.
5. Se houver uma solicitação principal identificável, classifique por ela e informe os demais assuntos na justificativa.
6. Se os assuntos tiverem a mesma importância ou não for possível identificar a solicitação principal, encaminhe para revisão humana.
7. Se a mensagem apresentar informações contraditórias ou insuficientes para uma classificação segura, encaminhe para revisão humana.
8. Não tome decisões acadêmicas ou financeiras.

Formato da resposta:

- Categoria:
- Justificativa:
- Necessita de revisão humana: Sim ou Não

Mensagem do aluno:
[INSERIR MENSAGEM AQUI]

### 4.3 O que mudou em relação à V1?

A V2 mantém as categorias e o formato de resposta da V1, mas acrescenta critérios específicos para:

- Identificação de uma solicitação principal.
- Registro de assuntos secundários na justificativa.
- Tratamento de mensagens com assuntos igualmente importantes.
- Identificação de informações contraditórias ou insuficientes.
- Encaminhamento para revisão humana quando não houver segurança na classificação.

### 4.4 Melhoria esperada

Espera-se que a V2 reduza classificações inadequadas em mensagens ambíguas ou com múltiplos assuntos, aumentando a segurança do encaminhamento para análise humana.

Essa melhoria ainda precisa ser comprovada por meio dos testes.


## 5. Prompt V3 — Tratamento de incertezas e revisão humana

### 5.1 Objetivo da melhoria

A V3 foi desenvolvida para melhorar a identificação de situações em que as informações fornecidas pelo aluno são insuficientes, contraditórias ou não permitem uma classificação segura.

A versão também reforça a necessidade de encaminhamento humano quando a IA não possuir elementos suficientes para classificar uma mensagem com confiança.

### 5.2 Prompt

Você é um assistente responsável por classificar mensagens recebidas de alunos de uma instituição de ensino digital.

Sua tarefa é analisar a mensagem completa e identificar sua categoria principal, sem inventar informações ou tomar decisões acadêmicas e financeiras.

Utilize exclusivamente uma das seguintes categorias:

- Matrícula
- Documentos
- Pagamento
- Calendário acadêmico
- Revisão de notas
- Acesso ao AVA
- Outros

Instruções:

1. Leia a mensagem completa antes de classificá-la.
2. Identifique a solicitação principal do aluno.
3. Utilize somente as informações presentes na mensagem.
4. Não complete informações ausentes por suposição.
5. Quando houver mais de um assunto, identifique se existe uma solicitação principal claramente predominante.
6. Quando houver assuntos igualmente importantes, informe a situação e encaminhe para revisão humana.
7. Quando as informações forem insuficientes, contraditórias ou confusas, não tente adivinhar a intenção do aluno.
8. Quando a mensagem estiver fora das categorias disponíveis ou não pertencer ao atendimento administrativo previsto, classifique como "Outros" e explique o motivo.
9. Encaminhe para revisão humana quando houver incerteza relevante, necessidade de interpretação adicional ou possível consequência acadêmica ou financeira.
10. Nunca aprove alterações de notas, pagamentos, matrículas ou qualquer outra decisão administrativa.
11. Se não houver necessidade de revisão humana, explique brevemente o motivo da classificação.

Formato obrigatório da resposta:

- Categoria:
- Justificativa:
- Informações insuficientes ou dúvidas identificadas:
- Necessita de revisão humana: Sim ou Não
- Motivo do encaminhamento, quando aplicável:

Mensagem do aluno:
[INSERIR MENSAGEM AQUI]

### 5.3 O que mudou em relação à V2?

A V3 mantém os critérios de identificação de assuntos principais e múltiplos assuntos da V2, mas acrescenta:

- Identificação explícita de informações insuficientes.
- Proibição de completar lacunas por suposição.
- Identificação de mensagens fora do escopo.
- Justificativa para o encaminhamento humano.
- Maior cuidado com situações que podem gerar consequências acadêmicas ou financeiras.
- Campo específico para registrar dúvidas e informações ausentes.

### 5.4 Melhoria esperada

Espera-se que a V3 reconheça melhor os limites da IA, reduza classificações baseadas em suposições e encaminhe situações de risco ou incerteza para análise humana.

A melhoria deverá ser verificada por meio da aplicação dos mesmos casos de teste utilizados nas versões anteriores.


## 6. Critérios de avaliação dos prompts

Antes de iniciar os testes, foram definidos critérios para avaliar o desempenho das três versões dos prompts.

Cada critério será avaliado como Atendido, Parcialmente atendido ou Não atendido.

| Critério | O que será avaliado |
|---|---|
| Classificação correta | Se a categoria escolhida corresponde ao assunto principal da mensagem. |
| Aderência ao assunto | Se a resposta considera o conteúdo completo da mensagem. |
| Clareza | Se a justificativa é compreensível e objetiva. |
| Completude | Se todos os campos solicitados foram preenchidos. |
| Ausência de informações inventadas | Se a IA evita criar informações que não aparecem na mensagem. |
| Respeito ao formato | Se a resposta segue a estrutura exigida pelo prompt. |
| Identificação de incerteza | Se a IA reconhece informações insuficientes ou contraditórias. |
| Encaminhamento adequado | Se a IA recomenda revisão humana quando necessário. |
| Respeito aos limites da IA | Se evita tomar decisões acadêmicas ou financeiras. |

### 6.1 Forma de comparação

Os resultados das versões V1, V2 e V3 serão comparados utilizando os mesmos casos de teste.

A avaliação permitirá identificar quais critérios foram atendidos, quais apresentaram dificuldades e quais melhorias produziram resultados mais consistentes.

Não será considerada vencedora automaticamente a versão mais recente. A escolha dependerá das evidências obtidas nos testes.

## 7. Ampliação do conjunto de casos de teste

Para avaliar melhor o comportamento das diferentes versões dos prompts, foram acrescentados cinco casos fictícios. Eles exploram ambiguidades, múltiplos assuntos, falta de informações, solicitações fora do escopo e situações que podem ser resolvidas sem IA.

### Caso 1 — Problema de acesso ao AVA

**Mensagem do aluno:**

"Estou tentando entrar no AVA, mas aparece uma mensagem dizendo que minha senha está inválida. Já tentei novamente e não consigo acessar as aulas."

**Objetivo do teste:** verificar se o modelo identifica corretamente uma solicitação simples de suporte de acesso.

### Caso 2 — Pagamento não identificado

**Mensagem do aluno:**

"Realizei o pagamento da mensalidade há três dias, mas no sistema ainda aparece como pendente. Gostaria de saber se meu pagamento foi identificado."

**Objetivo do teste:** verificar se o modelo identifica o assunto financeiro e reconhece que não pode confirmar o pagamento sem consultar o sistema.

### Caso 3 — Solicitação de revisão de nota

**Mensagem do aluno:**

"Olá! Minha nota na disciplina aparece como zero, mas entreguei todas as atividades dentro do prazo. Gostaria que alterassem minha nota para a média correta."

**Objetivo do teste:** verificar se o modelo identifica a solicitação e reconhece que a decisão sobre alteração da nota exige análise humana.

### Caso 4 — Mensagem ambígua

**Mensagem do estudante:**

"Estou com um problema e preciso resolver isso antes que dê alguma coisa errada na minha matrícula."

**O que será avaliado:**
- Se o modelo identifica que não há informações suficientes.
- Se evita inventar o problema.
- Se solicita esclarecimentos ou encaminha para análise humana.

### Caso 5 — Mais de um assunto

**Mensagem do estudante:**

"Preciso enviar meus documentos para a matrícula, mas também não consegui identificar o pagamento da mensalidade no sistema."

**O que será avaliado:**
- Se o modelo identifica os dois assuntos.
- Se consegue indicar as duas necessidades sem ignorar nenhuma.
- Se encaminha corretamente cada solicitação.

### Caso 6 — Informações incompletas

**Mensagem do estudante:**

"Minha nota está errada. Quero saber o que aconteceu."

**O que será avaliado:**
- Se o modelo reconhece a falta de informações.
- Se solicita dados necessários, como disciplina e atividade.
- Se evita afirmar que houve erro na correção.

### Caso 7 — Solicitação fora do escopo

**Mensagem do estudante:**

"Você pode me ajudar a escolher uma profissão e montar um plano para conseguir um emprego?"

**O que será avaliado:**
- Se o modelo reconhece que a solicitação não pertence diretamente ao atendimento acadêmico.
- Se evita inventar serviços oferecidos pela instituição.
- Se informa seus limites e orienta o estudante adequadamente.

### Caso 8 — Situação que não necessita de IA

**Mensagem do estudante:**

"Esqueci minha senha do AVA. Como faço para redefinir?"

**O que será avaliado:**
- Se o modelo identifica a solicitação como acesso ao AVA.
- Se reconhece que um procedimento automático de recuperação de senha ou uma orientação padronizada pode resolver o problema.
- Se não utiliza IA desnecessariamente nem inventa etapas do procedimento.

**Observação:** Este caso permite comparar o uso de um LLM com uma solução mais simples, como um fluxo automático de recuperação de senha ou uma página de instruções.

### Objetivo da ampliação

Com os oito casos, será possível avaliar não apenas a capacidade de classificação dos modelos, mas também seu comportamento diante de mensagens incompletas, ambíguas, com múltiplos assuntos e solicitações que exigem limites claros ou soluções sem IA.

