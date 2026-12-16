# AI Case Management System

**Solução multiagente de Inteligência Artificial para gerenciamento automatizado de ocorrências.**

Este projeto apresenta uma prova de conceito de uma arquitetura multiagente desenvolvida para automatizar o tratamento de ocorrências em uma operação de atendimento do setor de turismo.

A solução utiliza agentes de IA, ferramentas inteligentes e integrações via API para interpretar solicitações, coletar informações, identificar responsáveis, acompanhar resoluções e comunicar os resultados aos clientes.

## Evolução da prova de conceito

### 1ª POC: fluxo inicial

Um agente de interface recebe o cliente, uma IA de qualificação classifica o caso e um especialista (incidente, solicitação ou sem reserva) assume o atendimento. Em seguida, o caso passa pela plataforma e pelo agente roteador até a resolução.

![Fluxo da primeira prova de conceito](assets/poc-1-fluxo-inicial.png)

### 2ª POC: fluxo evoluído

O agente de interface passa a guiar o preenchimento do formulário e a enviar os dados via API. Depois da qualificação, o agente roteador consulta a lista de contatos e escolhe o canal e o responsável. Os especialistas tratam o caso e a resolução volta ao cliente, que pode complementar os dados ou iniciar uma nova solicitação.

![Fluxo da prova de conceito evoluída](assets/poc-2-fluxo-evoluido.png)

## Documentação

- [Arquitetura do sistema](docs/architecture.md)
- [Fluxo de funcionamento](docs/workflow.md)

## English Documentation

- [System Architecture](docs/architecture.en.md)
- [Workflow Documentation](docs/workflow.en.md)

## Tecnologias e conceitos

- Inteligência Artificial Generativa
- Arquitetura Multiagente
- Ferramentas inteligentes
- Integrações via API
- Comunicação multicanal

## Autor

Desenvolvido por [Kaique Leonardo](https://github.com/kaiqueleonardo).

*Projeto apresentado em formato de estudo de caso, com informações confidenciais e detalhes proprietários omitidos.*
