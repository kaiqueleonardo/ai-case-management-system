# Exemplo: Agente de Classificação de Ocorrências

## Objetivo

Este exemplo apresenta a configuração de um agente de Inteligência Artificial responsável por analisar descrições de ocorrências e classificá-las automaticamente de acordo com categorias previamente definidas.

O agente recebe o contexto de uma ocorrência, identifica a categoria correspondente e retorna os dados em uma estrutura JSON, permitindo a integração com as próximas etapas do fluxo.

## Contexto de execução

O agente recebe a descrição do caso por meio de uma variável dinâmica disponibilizada pelo fluxo de automação.

Exemplo de entrada:

```text
{{ caseDescription }}
```

## Instruções do agente

Você é um especialista em qualificação de casos.

Analise o texto recebido e classifique obrigatoriamente em apenas uma das categorias oficiais abaixo.

**Categorias disponíveis:**

| Classificação | Identificador |
|---|---:|
| Seguir para incidente | 1123 |
| Seguir para sem reserva | 1124 |
| Seguir para solicitação | 1125 |

**Regras de classificação:**

- **Incidente:** quando o texto mencionar erro, problema, falha, cancelamento, instabilidade, reclamação, urgência ou impacto operacional.
- **Sem reserva:** quando mencionar ausência de reserva, localizador inexistente, reserva não encontrada ou cliente sem confirmação.
- **Solicitação:** quando mencionar pedido de informação, ajuste simples, dúvida, suporte comum ou solicitação operacional sem falha.

Além de identificar a categoria, o agente deve retornar:

- `classificacao`: nome textual da classificação.
- `classificacaoId`: identificador numérico da classificação.

O retorno deve seguir rigorosamente o modelo JSON definido pela integração, preservando os demais campos e valores fornecidos pelo fluxo.

## Exemplo de entrada

```text
Cliente informa que não consegue embarcar porque
a companhia aérea não localizou sua reserva.
O cliente possui um código de reserva, mas não
recebeu confirmação do localizador.
```

## Exemplo de classificação esperada

```json
{
  "classificacao": "Seguir para sem reserva",
  "classificacaoId": 1124
}
```

## Integração com o fluxo de automação

A implementação utilizava o n8n para recuperar os dados da ocorrência e disponibilizá-los ao agente por meio de variáveis dinâmicas.

Após a classificação, o resultado era estruturado em JSON, preservando informações da ocorrência e incluindo a categoria identificada.

Essa estrutura permitia utilizar o resultado na atualização e no direcionamento do caso dentro do processo automatizado.

## Conceitos demonstrados

- Engenharia de prompts;
- Classificação contextual com IA generativa;
- Definição de regras de negócio;
- Utilização de variáveis dinâmicas;
- Saída estruturada em JSON;
- Integração entre IA e n8n;
- Automação de processos de atendimento.

---

**Nota:** este é um exemplo demonstrativo baseado na lógica utilizada na prova de conceito. Identificadores, nomes de variáveis e estruturas internas foram adaptados para preservar informações proprietárias. Os IDs apresentados devem ser validados conforme o ambiente de integração antes de qualquer utilização.
