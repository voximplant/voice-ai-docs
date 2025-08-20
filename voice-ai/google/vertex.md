<!-- vox.description: Integrating Google Cloud Vertex AI with Voximplant. -->
<!-- vox.rank: 2 -->

# Vertex AI

In addition to the consumer-oriented [Gemini API](/docs/voice-ai/google/gemini), Google provides an **enterprise-grade** machine learning platform called **Vertex AI**, which offers managed access to the Gemini models along with enhanced security, governance, and a full suite of MLOps tools.

The difference between Vertex and Gemini is that **Gemini** is a suite of advanced AI models designed to handle complex multimodal tasks like text, images, audio, and video, that **is easy and fast to deploy**. While **Vertex AI** focuses on **big companies' infrastructure** and tools for custom model development, Gemini delivers cutting-edge, pre-trained AI capabilities for various applications.

## Usage

To use Vertex AI, require the `Modules.Gemini` module as it is shown in the code example. Create a `Gemini.LiveAPIClient` instance via the `Gemini.createLiveAPIClient` method and provide your parameters.

Prepare the `GEMINI_VERTEX_PROJECT`, `GEMINI_VERTEX_LOCATION`, and `GEMINI_VERTEX_CREDENTIALS` parameters for the Vertex AI model.

To send media between the `Call` and the `Gemini.LiveAPIClient`, use the `*.sendMedia` or `VoxEngine.sendMediaBetween` methods. Listen to the `Gemini.LiveAPIClient` events, (see the `Gemini.LiveAPIEvents` event list) and implement your application's business logic.

The following code example shows in detail how to connect incoming calls to Vertex AI:

```vox.multicode
env: voxengine
title: Vertex AI model
description: 
sdk: 
====
highlight: 
link: 
name: 
lang: javascript
----
require(Modules.Gemini);

VoxEngine.addEventListener(AppEvents.CallAlerting, async ({ call }) => {
  let liveAPIClient = undefined;

  call.answer();
  const callBaseHandler = () => {
    if (liveAPIClient) liveAPIClient.close();
    VoxEngine.terminate();
  };
  call.addEventListener(CallEvents.Disconnected, callBaseHandler);
  call.addEventListener(CallEvents.Failed, callBaseHandler);

  const onWebSocketClose = (event) => {
    Logger.write('===ON_WEB_SOCKET_CLOSE==');
    Logger.write(JSON.stringify(event));
    VoxEngine.terminate();
  };

  const GEMINI_API_KEY = 'YOUR_GEMINI_API_KEY';  // for Gemini.Backend.GEMINI_API

  const GEMINI_MODEL = 'gemini-2.0-flash-live-001';

  const GEMINI_VERTEX_PROJECT = 'YOUR_GCP_PROJECT_ID';
  const GEMINI_VERTEX_LOCATION = 'YOUR_GCP_LOCATION_OR_REGION';
  const GEMINI_VERTEX_CREDENTIALS = JSON.stringify(yourGoogleCredentialsFileContent);

  const GEMINI_CONNECT_CONFIG = {
    responseModalities: ['AUDIO'],
    speechConfig: {
      voiceConfig: {
        prebuiltVoiceConfig: {
          voiceName: 'Aoede',
        },
      },
    },
    systemInstruction: {
      parts: [
        { text: 'You are a useful virtual assistant' },
      ],
    },
    tools: [
      {
        functionDeclarations: [
          {
            name: 'forward_to_agent',
            description: 'Forward the user to a live agent if he asked to talk with an agent or an operator. Confirm the action with the user one time. Respond to the user after the confirmation before calling the tool.',
          },
          {
            name: 'get_weather',
            description: 'Get current temperature for a given location.',
            parameters: {
              type: 'object',
              properties: {
                location: {
                  type: 'string',
                  description: 'City and country e.g. Bogotá, Colombia',
                },
              },
              required: [
                'location',
              ],
              additionalProperties: false,
            },
          },
        ],
      },
    ],
    toolConfig: {
      functionCallingConfig: {
        mode: 'ANY',
        allowedFunctionNames: ['forward_to_agent', 'get_weather'],
      },
    },
  };

  const liveAPIClientParameters = {
    model: GEMINI_MODEL,
    
    backend: Gemini.Backend.VERTEX_AI, // or 'Gemini.Backend.GEMINI_API' for classic Gemini
    
    project: GEMINI_VERTEX_PROJECT, // for Gemini.Backend.VERTEX_AI
    location: GEMINI_VERTEX_LOCATION, // for Gemini.Backend.VERTEX_AI
    credentials: GEMINI_VERTEX_CREDENTIALS, // for Gemini.Backend.VERTEX_AI

    // apiKey: GEMINI_API_KEY, // for Gemini.Backend.GEMINI_API
    
    connectConfig: GEMINI_CONNECT_CONFIG,
    onWebSocketClose,
  };

  try {
    liveAPIClient = await Gemini.createLiveAPIClient(liveAPIClientParameters);
    VoxEngine.sendMediaBetween(call, liveAPIClient);

    liveAPIClient.addEventListener(Gemini.LiveAPIEvents.ConnectorInformation, (event) => {
      Logger.write('===Gemini.Events.ConnectorInformation===');
      Logger.write(JSON.stringify(event));
    });

    liveAPIClient.addEventListener(Gemini.LiveAPIEvents.Unknown, (event) => {
      Logger.write('===Gemini.LiveAPIEvents.Unknown===');
      Logger.write(JSON.stringify(event));
    });

    liveAPIClient.addEventListener(Gemini.LiveAPIEvents.ServerContent, (event) => {
      Logger.write('===Gemini.LiveAPIEvents.ServerContent===');
      Logger.write(JSON.stringify(event));
    });

    liveAPIClient.addEventListener(Gemini.LiveAPIEvents.ToolCall, (event) => {
      Logger.write('===Gemini.LiveAPIEvents.ToolCall===');
      Logger.write(JSON.stringify(event));
      if (event.data.payload.functionCalls[0].name == 'get_weather') {
        let call_id = event.data.payload.functionCalls[0].id;
        liveAPIClient.sendToolResponse({
          functionResponses: [
            {
              'id': call_id,
              'name': 'get_weather',
              'response': {
                'output': '+13 degrees celsius',
              },
            },
          ],
        });
      }
    });
    
    liveAPIClient.addEventListener(Gemini.Events.WebSocketMediaStarted, (event) => {
      Logger.write('===Gemini.Events.WebSocketMediaStarted===');
      Logger.write(JSON.stringify(event));
    });

    liveAPIClient.addEventListener(Gemini.Events.WebSocketMediaEnded, (event) => {
      Logger.write('===Gemini.Events.WebSocketMediaEnded===');
      Logger.write(JSON.stringify(event));
    });

    const clientContentMessage = {
      turns: [{
        role: 'user',
        parts: [{ text: 'Hi!' }],
      }],
      turnComplete: true,
    };
    liveAPIClient.sendClientContent(clientContentMessage);
  } catch (error) {
    Logger.write('===SOMETHING_WENT_WRONG===');
    Logger.write(error);
    VoxEngine.terminate();
  }
});
```