<!-- vox.description: Learn how to create an ElevenLabs realtime API client with Voximplant. -->
<!-- vox.rank: 3 -->

# Realtime client

ElevenLabs provides customized, conversational voice agents, that can be easily integrated into your Voxipmlant applications via the WebSocket protocol. It offers a custom TTS and ASR modules, several LLMs, such as Google Gemini, Claude, OpenAI and more, and a turn talking model, which can scale to thousands of calls per day.

In this article, you will learn how to integrate ElevenLabs realtime client into your application.

## Usage

1. Require the `Modules.ElevenLabs` module in your VoxEngine [scenario](/docs/getting-started/basic-concepts/scenarios).
2. Create an `ElevenLabs.ConversationalAIClient` instance and provide your parameters.
3. Send media between a `Call` and `ElevenLabs.ConversationalAIClient` via the  `*.sendMedia` or `VoxEngine.sendMediaBetween` methods.
4. Listen to the `ElevenLabs.ConversationalAIClient` events and implement you application business logic.

> :info: **Bot audio settings**: You need to specify the 16000 Hz PCM audio format on the ElevenLabs side of the bot.

Here is the complete scenario example for your reference:

```vox.multicode
env: voxengine
title: Conversational AI client 
description: 
sdk: 
====
highlight: 
link: 
name: 
lang: javascript
----
require(Modules.ElevenLabs);

VoxEngine.addEventListener(AppEvents.CallAlerting, async ({ call }) => {
  let conversationalAIClient = undefined;

  call.answer();
  const callBaseHandler = () => {
    if (conversationalAIClient) conversationalAIClient.close();
    VoxEngine.terminate();
  };
  call.addEventListener(CallEvents.Disconnected, callBaseHandler);
  call.addEventListener(CallEvents.Failed, callBaseHandler);

  const onWebSocketClose = (event) => {
    Logger.write('===ON_WEB_SOCKET_CLOSE==');
    Logger.write(JSON.stringify(event));
    VoxEngine.terminate();
  };

  const ELEVENLABS_API_KEY = 'YOUR_SECRET_ELEVENLABS_API_KEY';
  const ELEVENLABS_AGENT_ID = 'YOUR_ELEVENLABS_AGENT_ID';

  const conversationalAIClientParameters = {
    xiApiKey: ELEVENLABS_API_KEY,
    agentId: ELEVENLABS_AGENT_ID,
    onWebSocketClose,
  };

  try {
    conversationalAIClient = await ElevenLabs.createConversationalAIClient(conversationalAIClientParameters);
    VoxEngine.sendMediaBetween(call, conversationalAIClient);

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.Unknown, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.Unknown===');
      Logger.write(JSON.stringify(event));
    });

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.HTTPResponse, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.HTTPResponse===');
      Logger.write(JSON.stringify(event));
    });

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.ConversationInitiationMetadata, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.ConversationInitiationMetadata===');
      Logger.write(JSON.stringify(event));
    });

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.Ping, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.Ping===');
      Logger.write(JSON.stringify(event));
    });

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.UserTranscript, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.UserTranscript===');
      Logger.write(JSON.stringify(event));
    });

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.AgentResponse, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.AgentResponse===');
      Logger.write(JSON.stringify(event));
    });

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.AgentResponseCorrection, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.AgentResponseCorrection===');
      Logger.write(JSON.stringify(event));
    });

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.Interruption, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.Interruption===');
      Logger.write(JSON.stringify(event));
      if (conversationalAIClient) conversationalAIClient.clearMediaBuffer();
    });

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.ClientToolCall, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.ClientToolCall===');
      Logger.write(JSON.stringify(event));
    });

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.ContextualUpdate, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.ContextualUpdate===');
      Logger.write(JSON.stringify(event));
    });

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.VadScore, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.VadScore===');
      Logger.write(JSON.stringify(event));
    });

    conversationalAIClient.addEventListener(ElevenLabs.ConversationalAIEvents.InternalTentativeAgentResponse, (event) => {
      Logger.write('===ElevenLabs.ConversationalAIEvents.InternalTentativeAgentResponse===');
      Logger.write(JSON.stringify(event));
    });

    // If you want to send text messages to the agent, use this:
    // conversationalAIClient.userMessage({
    //   text: 'What is the weather like today?',
    // });

  } catch (error) {
    Logger.write('===SOMETHING_WENT_WRONG===');
    Logger.write(error);
    VoxEngine.terminate();
  }
});
```

If you want to use the ElevenLabs.conversationInitiationClientData method, you should allow the override functionality:

```vox.multicode
env: voxengine
title: conversationInitiationClientData usage example 
description: 
sdk: 
====
highlight: 
link: 
name: 
lang: javascript
----
const conversationInitiationClientDataContent = {
      conversation_config_override: {
        agent: {
          prompt: {
            prompt: "You are a helpful customer support agent named Alexis."
          },
          first_message: "Hi, I'm Alexis from ElevenLabs support. How can I help you today?",
          language: "en"
        },
      },
    };
conversationalAIClient.conversationInitiationClientData(conversationInitiationClientDataContent);
```