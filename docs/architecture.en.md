# System Architecture

This document describes the 2nd proof of concept, which evolved from the [initial flow](../README.md#evolução-da-prova-de-conceito).

The solution is structured around a multi-agent architecture, in which each Artificial Intelligence agent has its own responsibilities and tools. Agents were created and configured via an automation platform.

## Architecture Components

| Component | Responsibility |
|---|---|
| Interface agent | Talks to the customer, guides them through the form, sends the data via API and communicates the resolution |
| Qualification AI | Classifies the case as incident, request or missing reservation |
| Case platform | Receives the qualified case |
| Router agent | Looks up the contact list, chooses the channel and responsible party, writes the message and starts the conversation |
| Specialist agents | One per case type (incident, request and missing reservation), responsible for handling and resolving it |

## Tools and Integrations

Each agent had its own tools to collect, structure and provide information according to the context of the interaction. API calls connected the stages of the process, using text templates with dynamic variables that were filled in automatically.

## Multichannel Communication

Communication could take place by email, WhatsApp, chat, phone and other channels, depending on the company or service provider responsible for the case.

## Solution Principles

1. Separation of responsibilities among agents.
2. Execution of tasks via intelligent tools.
3. Contextualized collection of information.
4. Integration between stages through API calls.
5. Communication across multiple channels.
6. Tracking of issues until their resolution.

*Proprietary information and internal implementation details have been omitted for confidentiality reasons.*
