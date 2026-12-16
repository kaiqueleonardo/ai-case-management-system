# Workflow Documentation

Workflow of the 2nd proof of concept, designed to automate steps that previously depended on manual analysis and routing by human operators.

## Process Stages

### 1. Customer service and form
The interface agent talks to the customer and guides them through the form: name, email, hotel or unit, case type, description and attachments. The agent can also retrieve data from a web form through its intelligent tools.

### 2. Collection and API transmission
The same agent organizes the customer data, case data, conversation context and attachments, and sends them via API.

### 3. Case qualification
The qualification AI classifies the case:

- **Incident:** a problem affecting operations or the customer experience;
- **Request:** a request for information, a service or an action;
- **Missing reservation:** the customer has no associated reservation.

### 4. Platform registration
The qualified case is automatically sent to the case platform.

### 5. Routing
The router agent analyzes the qualification, looks up the contact list, defines the channel and responsible party, writes the message and starts the conversation.

### 6. Specialist handling
The agent specialized in that case type handles it through the chosen channel. If information is missing, the interface agent asks the customer for it.

### 7. Resolution handoff
Before the handoff, the [Operational Pending Validator](examples/operational-pending-validator.md) (in Portuguese) analyzes the response received. If anything is pending, the case stays open. Once the resolution is confirmed, the specialist sends the details to the interface agent.

### 8. Customer notification
The interface agent communicates the resolution and the case is closed. If the customer provides new data or makes another request, the flow starts again.

## Expected Outcome

The workflow automates communication between the parties involved in the service process and reduces manual activities and handling time, since steps previously performed by hand, and prone to human error, are now automated.
