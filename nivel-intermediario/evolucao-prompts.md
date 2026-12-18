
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

