<!-- vox.description: Integrating Google Gemini with Voximplant. -->
<!-- vox.rank: 1 -->

# Gemini Developer API

The Google Gemini Flash model is a lightweight, efficient AI model optimized for speed and scalability, ideal for real-time data processing and chat applications. It can seamlessly integrate into Voximplant applications through the Gemini module.

> :info: **Note**: The current version of the article is based on the **Google Preview API** which can be changed.

This module offers a client interface that enables real-time communication with Gemini models over WebSockets. It can generate both audio and text transcriptions.

For more information, refer to the [Gemini Live API](https://ai.google.dev/gemini-api/docs/live).

## Usage

To use Gemini, require the module as it is shown in the code example. Create a `geminiLiveAPIClient` instance (via the `Gemini.createLiveAPIClient` method) and provide your authentication Multimodal Live API key.

> :info: **Gemini API key**: You can acquire a Gemini API key from the [Google AI studio](https://aistudio.google.com).

To send media between the `Call` and the `geminiLiveAPIClient`, use the `VoxEngine.sendMediaBetween` method. Listen to the `geminiLiveAPIClient` events, (see the `Gemini.LiveAPIEvents` event list) and implement your application's business logic.

The following code example shows in detail how to connect incoming calls to Google Gemini Live API:

```vox.multicode
env: voxengine
title: Connecting to Gemini Live API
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
    let geminiLiveAPIClient = undefined;
  
    call.answer();
    const callBaseHandler = () => {
        if (geminiLiveAPIClient) geminiLiveAPIClient.close();
        VoxEngine.terminate();
    };
    call.addEventListener(CallEvents.Disconnected, callBaseHandler);
    call.addEventListener(CallEvents.Failed, callBaseHandler);
  
    const onWebSocketClose = (event) => {
        Logger.write('===ON_WEB_SOCKET_CLOSE==');
        Logger.write(JSON.stringify(event));
        VoxEngine.terminate();
    };
  
    const GEMINI_API_KEY = 'YOUR-API-KEY-HERE';
    const GEMINI_MODEL = 'gemini-live-2.5-flash-preview';
  
    const GEMINI_CONNECT_CONFIG = {
        responseModalities: ['AUDIO'],
        speechConfig: {
            voiceConfig: {
                prebuiltVoiceConfig: {
                    voiceName: 'Aoede',
                }
            }
        },
        systemInstruction: {
            parts: [
                { text: 'You are a useful virtual assistant' }
            ],
        }
    };
  
    const geminiLiveAPIClientParameters = {
        apiKey: GEMINI_API_KEY,
        model: GEMINI_MODEL,
        connectConfig: GEMINI_CONNECT_CONFIG,
        backend: Gemini.Backend.GEMINI_API,
        onWebSocketClose,
    };
  
    try {
        geminiLiveAPIClient = await Gemini.createLiveAPIClient(geminiLiveAPIClientParameters);
        VoxEngine.sendMediaBetween(call, geminiLiveAPIClient);
  
        const msg = {
            turns: [{
                role: 'user',
                parts: [{ text: 'Hi!' }]
            }],
            turnComplete: true
        };
        geminiLiveAPIClient.sendClientContent(msg);
  
        geminiLiveAPIClient.addEventListener(Gemini.LiveAPIEvents.Unknown, (event) => {
            Logger.write('===Gemini.LiveAPIEvents.Unknown===');
            Logger.write(JSON.stringify(event));
        });
  
        geminiLiveAPIClient.addEventListener(Gemini.LiveAPIEvents.ServerContent, (event) => {
            Logger.write('===Gemini.LiveAPIEvents.ServerContent===');
            Logger.write(JSON.stringify(event));
            if (event.data.payload.interrupted != undefined) {
                Logger.write('The agent has been interrupted');
                geminiLiveAPIClient.clearMediaBuffer();
            }
        });
  
        geminiLiveAPIClient.addEventListener(Gemini.Events.WebSocketMediaStarted, (event) => {
            Logger.write('===Gemini.Events.WebSocketMediaStarted===');
            Logger.write(JSON.stringify(event));
        });
  
        geminiLiveAPIClient.addEventListener(Gemini.Events.WebSocketMediaEnded, (event) => {
            Logger.write('===Gemini.Events.WebSocketMediaEnded===');
            Logger.write(JSON.stringify(event));
        });
  
    } catch (error) {
        Logger.write('===SOMETHING_WENT_WRONG===');
        Logger.write(error);
        VoxEngine.terminate();
    }
});
```

To connect Gemini Live API models to a 3rd-party application, Google uses a feature called *Function calling*. Instead of generating text, the model understands when to call functions and provides parameters to execute real-world actions. It acts as a bridge between natural language and real-world actions and data.

This example shows how to process function calling in a VoxEngine scenario:

```vox.multicode
env: voxengine
title: Function calling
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
    let geminiLiveAPIClient = undefined;
  
    call.answer();
    const callBaseHandler = () => {
        if (geminiLiveAPIClient) geminiLiveAPIClient.close();
        VoxEngine.terminate();
    };
    call.addEventListener(CallEvents.Disconnected, callBaseHandler);
    call.addEventListener(CallEvents.Failed, callBaseHandler);
  
    const onWebSocketClose = (event) => {
        Logger.write('===ON_WEB_SOCKET_CLOSE==');
        Logger.write(JSON.stringify(event));
        VoxEngine.terminate();
    };
  
    const GEMINI_API_KEY = 'YOUR-API-KEY-HERE';
    const GEMINI_MODEL = 'gemini-live-2.5-flash-preview';
  
    const GEMINI_CONNECT_CONFIG = {
        responseModalities: ['AUDIO'],
        speechConfig: {
            voiceConfig: {
                prebuiltVoiceConfig: {
                    voiceName: 'Aoede',
                }
            }
        },
        systemInstruction: {
            parts: [
                {text: 'You are a useful virtual assistant'}             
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
                                    description: 'City and country e.g. Bogotá, Colombia'
                                }
                            },
                            required: [
                                'location'
                            ],
                            additionalProperties: false
                        },
                    }
                ]
            }
        ],
    };
  
    const geminiLiveAPIClientParameters = {
        apiKey: GEMINI_API_KEY,
        model: GEMINI_MODEL,
        connectConfig: GEMINI_CONNECT_CONFIG,
        backend: Gemini.Backend.GEMINI_API,
        onWebSocketClose,
    };
  
    try {
        geminiLiveAPIClient = await Gemini.createLiveAPIClient(geminiLiveAPIClientParameters);
        VoxEngine.sendMediaBetween(call, geminiLiveAPIClient);     
        //call.record({hd_audio: true, stereo: true});   
  
        const msg = {
            turns: [{
                role: 'user',
                parts: [{ text: 'Hi!' }]
            }],
            turnComplete: true
        };
        geminiLiveAPIClient.sendClientContent(msg);
  
        geminiLiveAPIClient.addEventListener(Gemini.LiveAPIEvents.Unknown, (event) => {
            Logger.write('===Gemini.LiveAPIEvents.Unknown===');
            Logger.write(JSON.stringify(event));
        });
  
        geminiLiveAPIClient.addEventListener(Gemini.LiveAPIEvents.SetupComplete, (event) => {
            Logger.write('===Gemini.LiveAPIEvents.SetupComplete===');
            Logger.write(JSON.stringify(event));            
        });
  
        geminiLiveAPIClient.addEventListener(Gemini.LiveAPIEvents.ToolCall, (event) => {
            Logger.write('===Gemini.LiveAPIEvents.ToolCall===');
            Logger.write(JSON.stringify(event));  
            // Check the function name and act accordingly  
            if (event.data.payload.functionCalls[0].name == 'get_weather') {
                let call_id = event.data.payload.functionCalls[0].id
                geminiLiveAPIClient.sendToolResponse({
                    functionResponses: [
                        {        
                            id: call_id,
                            name: 'get_weather',
                            response: {
                                output: '+25 degrees celsius'
                            }
                        }
                    ]
                });
            }
            if (event.data.payload.functionCalls[0].name == 'forward_to_agent') {
                Logger.write('FORWARDING THE CALL TO AN AGENT');
                call.stopMediaTo(geminiLiveAPIClient);
                // Forward the call ...
            }
        });
  
        geminiLiveAPIClient.addEventListener(Gemini.LiveAPIEvents.ServerContent, (event) => {
            Logger.write('===Gemini.LiveAPIEvents.ServerContent===');
            Logger.write(JSON.stringify(event));
            if (event.data.payload.interrupted != undefined) {
                Logger.write('The agent has been interrupted');
                geminiLiveAPIClient.clearMediaBuffer();
            }
        });
  
        geminiLiveAPIClient.addEventListener(Gemini.Events.WebSocketMediaStarted, (event) => {
            Logger.write('===Gemini.Events.WebSocketMediaStarted===');
            Logger.write(JSON.stringify(event));
        });

        geminiLiveAPIClient.addEventListener(Gemini.Events.WebSocketMediaEnded, (event) => {
            Logger.write('===Gemini.Events.WebSocketMediaEnded===');
            Logger.write(JSON.stringify(event));
        });
  
    } catch (error) {
        Logger.write('===SOMETHING_WENT_WRONG===');
        Logger.write(error);
        VoxEngine.terminate();
    }
});
```

In addition to the described functionality, you can use a 3rd-party speech synthesis providers with Gemini Live API. You can find more information in the [Speech synthesis](/docs/speech/tts) and [Realtime speech synthesis](/docs/speech/realtime-tts) articles in our documentation.

In this scenario example, we show how to use the realtime TTS from the ElevenLabs provider in combination with Gemini Live API. It can synthesise speech in a streaming manner, as the source text is continuously updated.

```vox.multicode
env: voxengine
title: Custom TTS (ElevenLabs provider)
description: 
sdk: 
====
highlight: 
link: 
name: 
lang: javascript
----
require(Modules.Gemini);
require(Modules.ElevenLabs);
  
VoxEngine.addEventListener(AppEvents.CallAlerting, async ({ call }) => {
    let geminiLiveAPIClient = undefined;
    let player = undefined;
    const pathParameters = {
        voice_id: 'Xb7hH8MSUJpSbSDYk0k2', // Alice
    };
    const queryParameters = {
        model_id: 'eleven_flash_v2_5',
    };
    const ttsParameters = {
        pathParameters,
        queryParameters,
        keepAlive: true,
    };
  
    call.answer();
    const callBaseHandler = () => {
        if (geminiLiveAPIClient) geminiLiveAPIClient.close();
        VoxEngine.terminate();
    };
    call.addEventListener(CallEvents.Disconnected, callBaseHandler);
    call.addEventListener(CallEvents.Failed, callBaseHandler);
  
    const onWebSocketClose = (event) => {
        Logger.write('===ON_WEB_SOCKET_CLOSE==');
        Logger.write(JSON.stringify(event));
        VoxEngine.terminate();
    };
  
    const GEMINI_API_KEY = 'YOUR-API-KEY-HERE';
    const GEMINI_MODEL = 'gemini-live-2.5-flash-preview';
  
    const GEMINI_CONNECT_CONFIG = {
        responseModalities: ['TEXT'],
        systemInstruction: {
            parts: [
                { text: 'You are a useful virtual assistant' }
            ],
        }
    };
  
    const geminiLiveAPIClientParameters = {
        apiKey: GEMINI_API_KEY,
        model: GEMINI_MODEL,
        connectConfig: GEMINI_CONNECT_CONFIG,
        backend: Gemini.Backend.GEMINI_API,
        onWebSocketClose,
    };
  
    try {
        geminiLiveAPIClient = await Gemini.createLiveAPIClient(geminiLiveAPIClientParameters);
        call.sendMediaTo(geminiLiveAPIClient);
  
        const msg = {
            turns: [{
                role: 'user',
                parts: [{ text: 'Hi!' }]
            }],
            turnComplete: true
        };
        geminiLiveAPIClient.sendClientContent(msg);
  
        geminiLiveAPIClient.addEventListener(Gemini.LiveAPIEvents.Unknown, (event) => {
            Logger.write('===Gemini.LiveAPIEvents.Unknown===');
            Logger.write(JSON.stringify(event));
        });
  
        geminiLiveAPIClient.addEventListener(Gemini.LiveAPIEvents.ServerContent, (event) => {
            Logger.write('===Gemini.LiveAPIEvents.ServerContent===');
            Logger.write(JSON.stringify(event));
            if (event.data.payload.interrupted !== undefined) {
                // Stop TTS playback if input speech has been detected
                if (player != undefined) player.clearBuffer();
            }
            if (event.data.payload.turnComplete === undefined) {
                // text delta arrived
                if (player == undefined) {
                    // Create real-time TTS player using ElevenLabs as the provider
                    player = ElevenLabs.createRealtimeTTSPlayer(event.data.payload.modelTurn.parts[0].text, ttsParameters);
                    player.sendMediaTo(call);
                } else player.append(event.data.payload.modelTurn.parts[0].text);
            } else {
                // turn complete
                // Flush ElevenLabs buffer to playback what's left in it
                if (player != undefined) player.append(' ', true);
            }
        });
  
    } catch (error) {
        Logger.write('===SOMETHING_WENT_WRONG===');
        Logger.write(error);
        VoxEngine.terminate();
    }
});
```