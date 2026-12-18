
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


