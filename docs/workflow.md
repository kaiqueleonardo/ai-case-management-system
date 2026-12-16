# Fluxo de Funcionamento

Fluxo da 2ª prova de conceito, criada para automatizar etapas que antes dependiam de análise e encaminhamento manual por operadores humanos.

## Etapas do processo

### 1. Atendimento e formulário
O agente de interface conversa com o cliente e guia o preenchimento do formulário: nome, e-mail, hotel ou unidade, tipo de ocorrência, descrição e anexos. O agente também pode obter dados de um formulário web por meio das ferramentas inteligentes.

### 2. Coleta e envio via API
O mesmo agente organiza os dados do cliente, os dados da ocorrência, o contexto da conversa e os anexos, e os envia via API.

### 3. Qualificação do caso
A IA de qualificação classifica o caso:

- **Incidente:** problema que impacta a operação ou a experiência;
- **Solicitação:** pedido de informação, serviço ou ação;
- **Sem reserva:** cliente sem reserva associada.

### 4. Registro na plataforma
O caso qualificado é enviado automaticamente para a plataforma de casos.

### 5. Roteamento
O agente roteador analisa a qualificação, consulta a lista de contatos, define o canal e o responsável, monta a mensagem e inicia a conversa.

### 6. Tratamento pelo especialista
O agente especialista no tipo de caso trata a ocorrência no canal escolhido. Se faltarem informações, o agente de interface as solicita ao cliente.

### 7. Envio da resolução
Antes do envio, o [Validador de Pendências Operacionais](examples/operational-pending-validator.md) analisa a resposta recebida. Se houver pendência, o caso permanece aberto. Com a resolução confirmada, o especialista envia as informações ao agente de interface.

### 8. Retorno ao cliente
O agente de interface comunica a resolução e o caso é encerrado. Se o cliente informar novos dados ou fizer outra solicitação, o fluxo recomeça.

## Resultado esperado

O fluxo automatiza a comunicação entre as partes envolvidas no atendimento, reduz atividades manuais e o tempo de atendimento, já que etapas antes executadas manualmente, e sujeitas a falhas, passam a ser automatizadas.
