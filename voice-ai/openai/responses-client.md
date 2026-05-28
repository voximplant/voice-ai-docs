<!-- vox.description: Learn how to create an OpenAI responses client with Voximplant. -->
<!-- vox.rank: 3 -->

# Responses API Client

The OpenAI Responses API Client lets developers integrate advanced AI into text-based applications. It can generate text and handle multi-turn conversations, enabling dynamic interactions that adapt to user input. By supporting function calls and external tool usage, it allows AI agents to reason, retrieve information, and perform tasks automatically.

This makes it ideal for building virtual assistants, chatbots, and automated workflows that interact naturally and intelligently with users. With streaming support, developers can deliver responses in real time, creating a more responsive and engaging experience for conversational applications.

Learn more about the [OpenAI Responses API](https://developers.openai.com/api/reference/responses/overview).

## Usage

To use the Responses API Client:

- Require the `Modules.OpenAI` module
- Create an `OpenAI.ResponsesClient` instance (via the `OpenAI.createResponsesClient` method) and provide your parameters
- Use the `*.createResponses` method to implement the [OpenAI Responses API](https://developers.openai.com/api/reference/responses/overview) functionality
- Listen to the `OpenAI.ResponsesClient` events (via the `OpenAI.ResponsesEvents` event list) and implement you application business logic

Here is the complete scenario example for your reference:

```vox.multicode
env: voxengine
title: OpenAI Responses API Client
description: 
sdk: 
====
highlight: 
link: open-ai.responses-api.js
name: 
----
```
