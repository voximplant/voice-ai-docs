<!-- vox.description: Learn how to create an ElevenLabs realtime API client with Voximplant. -->
<!-- vox.rank: 3 -->

# Agents Client

ElevenLabs provides customized, conversational voice agents, that can be easily integrated into your Voximplant applications via the WebSocket protocol. It offers a custom TTS and STT modules, several LLMs, such as Google Gemini, Claude, OpenAI and more, and a turn talking model, which can scale to thousands of calls per day.

In this article, you will learn how to integrate ElevenLabs Agents Client into your application.

## Usage

1. Require the `Modules.ElevenLabs` module in your VoxEngine [scenario](/docs/getting-started/basic-concepts/scenarios).
2. Create an `ElevenLabs.createAgentsClient` instance and provide your parameters.
3. Send media between a `Call` and `ElevenLabs.createAgentsClient` via the  `*.sendMedia` or `VoxEngine.sendMediaBetween` methods.
4. Listen to the `ElevenLabs.createAgentsClient` events and implement you application business logic.

> :info: **Bot audio settings**: You need to specify the 16000 Hz PCM audio format on the ElevenLabs side of the bot.

Here is the complete scenario example for your reference:

```vox.multicode
env: voxengine
title: Conversational AI client
description: 
sdk: 
====
highlight: 
link: elevenlabs.agents.js
name: 
----
```

You can specify a custom ElevenLabs-compatible API endpoint in the [baseUrl](https://voximplant.com/docs/references/voxengine/openai/chatcompletionsapiclientparameters#baseurl) parameter of [ElevenLabs.AgentsClientParameters](https://voximplant.com/docs/references/voxengine/elevenlabs/agentsclientparameters). The parameter is optional, and exists in the example.

If you want to use the ElevenLabs.conversationInitiationClientData method, you should allow the override functionality:

```vox.multicode
env: voxengine.partial
title: conversationInitiationClientData usage example
description: 
sdk: 
====
highlight: 
link: 
name: 
----
```
```javascript
const conversationInitiationClientDataContent = {
  conversation_config_override: {
    agent: {
      prompt: {
        prompt: 'You are a helpful customer support agent named Alexis.'
      },
      first_message: "Hi, I'm Alexis from ElevenLabs support. How can I help you today?",
      language: 'en'
    }
  }
};
conversationalAIClient.conversationInitiationClientData(conversationInitiationClientDataContent);

```
