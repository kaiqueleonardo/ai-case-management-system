# Arquitetura do Sistema

Este documento descreve a 2ª prova de conceito, que evoluiu o [fluxo inicial](../README.md#evolução-da-prova-de-conceito).

A solução foi estruturada com base em uma arquitetura multiagente, na qual cada agente de Inteligência Artificial possui responsabilidades e ferramentas próprias. Os agentes eram criados e configurados por meio de uma plataforma de automação.

## Componentes da arquitetura

| Componente | Responsabilidade |
|---|---|
| Agente de interface | Conversa com o cliente, guia o preenchimento do formulário, envia os dados via API e comunica a resolução |
| IA de qualificação | Classifica o caso como incidente, solicitação ou sem reserva |
| Plataforma de casos | Recebe o caso já qualificado |
| Agente roteador | Consulta a lista de contatos, escolhe o canal e o responsável, monta a mensagem e inicia a conversa |
| Agentes especialistas | Um para cada tipo de caso (incidente, solicitação e sem reserva), responsáveis pelo tratamento e pela resolução |

## Ferramentas e integrações

Cada agente possuía suas próprias ferramentas, utilizadas para coletar, estruturar e disponibilizar informações de acordo com o contexto da interação. As chamadas de API conectavam as etapas do processo, com modelos de texto e variáveis dinâmicas preenchidas automaticamente.

## Comunicação multicanal

A comunicação podia acontecer por e-mail, WhatsApp, chat, telefone e outros canais, conforme a empresa ou o prestador responsável pelo caso.

## Princípios da solução

1. Separação de responsabilidades entre agentes.
2. Execução de tarefas por meio de ferramentas inteligentes.
3. Coleta contextualizada de informações.
4. Integração entre etapas por chamadas de API.
5. Comunicação por múltiplos canais.
6. Acompanhamento das ocorrências até sua resolução.

*Informações proprietárias e detalhes internos de implementação foram omitidos por questões de confidencialidade.*
