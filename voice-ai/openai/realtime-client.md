<!-- vox.description: Learn how to create an OpenAI realtime API client with Voximplant. -->
<!-- vox.rank: 1 -->

# Realtime client

In the rapidly evolving landscape of AI-driven applications, real-time communication and interactivity have become pivotal in delivering enhanced user experiences. Voximplant's OpenAI realtime API client bridges the gap between cutting-edge AI capabilities and real-time communication, empowering developers to seamlessly integrate OpenAI's advanced models into voice applications.

This guide serves as a comprehensive resource for developers, providing step-by-step instructions, practical use cases, and best practices for leveraging this powerful API client. Whether you are building conversational AI, automating customer interactions, or crafting innovative real-time solutions, this guide helps you unlock the full potential of Voximplant’s integration with OpenAI, enabling smarter, more engaging, and responsive applications.
Any Voximplant call can be connected to an OpenAI agent in a VoxEngine scenario; for that purpose, we have introduced the RealtimeAPIClient class. Your OpenAI API KEY is required to create its instance:

```js
createRealtimeAPIClient({apiKey: "PUT_YOUR_OPENAI_API_KEY_HERE", model: "gpt-4o-realtime-preview", onWebSocketClose: (event) => {}});
```

You can choose the model OpenAI Realtime API processing in the optional `model` parameter. At the moment, there are two model options: "gpt-4o-realtime-preview" and "gpt-4o-mini-realtime-preview". The mini version is much cheaper than the full version. Refer to the [OpenAI pricing article](https://openai.com/api/pricing/) for more information. The cost of the Voximplant's client does not depend on the chosen model.

The third parameter is a callback function that is called if the WebSocket connection to the OpenAI Realtime API endpoint is closed for some reason.

## Connecting incoming calls to the OpenAI realtime API

The basic version of a VoxEngine scenario that connects an incoming call to an OpenAI agent looks as follows:

```vox.multicode
env: voxengine
title: Connecting an incoming call to the OpenAI realtime API
description: 
sdk: 
====
highlight: 
link: 
name: 
lang: javascript
----
require(Modules.OpenAI);
  
VoxEngine.addEventListener(AppEvents.CallAlerting, async ({ call }) => {
    let realtimeAPIClient = undefined;
    let greetingPlayed = false;

    call.answer();
    const callBaseHandler = () => {
        if (realtimeAPIClient) realtimeAPIClient.close();
        VoxEngine.terminate();
    };
    call.addEventListener(CallEvents.Disconnected, callBaseHandler);
    call.addEventListener(CallEvents.Failed, callBaseHandler);
  
    const OPENAI_API_KEY = 'PUT_YOUR_OPENAI_API_KEY_HERE';
    const MODEL = "gpt-4o-realtime-preview";

    const ON_WEB_SOCKET_CLOSE = (event) => {
        // Connection to OpenAI has been closed 
        VoxEngine.terminate();
    };
  
    try {
        // Create realtime client instance
        realtimeAPIClient = await OpenAI.Beta.createRealtimeAPIClient({apiKey: OPENAI_API_KEY, model: MODEL , onWebSocketClose: ON_WEB_SOCKET_CLOSE });
        // Start sending media between to the call from an OpenAI agent   
        realtimeAPIClient.sendMediaTo(call);
  
        // Choose one of the OpenAI voices and enable input audio transcription
        const session_update = {
            // "instructions": "You are a helpful assistant.",
            "voice": "sage",
            "turn_detection": {
                "type": "server_vad",
                "threshold": 0.5,
                "prefix_padding_ms": 300,
                "silence_duration_ms": 500,
                "create_response": true
            },
            "tools": [
                {
                    "type": "function",
                    "name": "forward_to_agent",
                    "description": "Forward the user to a live agent if he asked to talk with an agent or an operator. Confirm the action with the user one time. Respond to the user after the confirmation before calling the tool.",
                    "parameters": {
                        "type": "object",
                        "properties": {},
                        "required": []
                    }
                },
            ],
            "tool_choice": "auto"
        };
        realtimeAPIClient.sessionUpdate(session_update);
  
        // Force the agent to start the conversation
        const response = {
            'instructions': 'Hello!'
        };
        realtimeAPIClient.responseCreate(response);
  
        // Provide the results of a function call to the model
        const call_id = call.id();
        const item = {
            type: "function_call_output",
            call_id,
            output: JSON.stringify({ available }) //output is a JSON string containing the results of our function call
        };
        realtimeAPIClient.conversationItemCreate(response);
  
        // Start sending media to an OpenAI agent from the call after playback
        realtimeAPIClient.addEventListener(OpenAI.Beta.Events.WebSocketMediaEnded, (event) => {
            if (!greetingPlayed) {
                greetingPlayed = true;
                VoxEngine.sendMediaBetween(call, realtimeAPIClient);
            }
        });
  
    } catch (error) {
        // Something went wrong
        Logger.write(error);
        VoxEngine.terminate();
    }
});
```

An outgoing call can be connected to an OpenAI agent in the same way, just the call itself is created in the scenario via VoxEngine.callPSTN, VoxEngine.callSIP, or VoxEngine.callUser function.

## Using a 3rd party TTS with the OpenAI realtime API

In case audio generated by the OpenAI model does not work for your use case (for example, you do not like any of the available voices), there is an easy way to disable audio generation on the OpenAI side and use one of many Voximplant TTS integrations. We have created a code example that shows how to use ElevenLabs for speech synthesis together with the realtime API Client that generates text responses.

```vox.multicode
env: voxengine
title: 3rd party speech synthesis
description: 
sdk: 
====
highlight: 
link: 
name: 
lang: javascript
----
require(Modules.OpenAI);
require(Modules.ElevenLabs);
  
VoxEngine.addEventListener(AppEvents.CallAlerting, async ({ call }) => {
    let realtimeAPIClient = undefined;
    let greetingPlayed = false;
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
        if (realtimeAPIClient) realtimeAPIClient.close();
        VoxEngine.terminate();
    };
    call.addEventListener(CallEvents.Disconnected, callBaseHandler);
    call.addEventListener(CallEvents.Failed, callBaseHandler);

    const OPENAI_API_KEY = 'PUT_YOUR_OPENAI_API_KEY_HERE';
    const MODEL = "gpt-4o-realtime-preview";

    const ON_WEB_SOCKET_CLOSE = (event) => {
        // Connection to OpenAI has been closed 
        VoxEngine.terminate();
    };

    try {
        // Create realtime client instance
        realtimeAPIClient = await OpenAI.Beta.createRealtimeAPIClient({ apiKey: OPENAI_API_KEY, model: MODEL, onWebSocketClose: ON_WEB_SOCKET_CLOSE });

        // Disable audio generation by specifying modalities
        const session_update = {
            // "instructions": "You are a helpful assistant.",
            "modalities": ["text"],
            "input_audio_transcription": {
                "model": "whisper-1"
            }
        };
        realtimeAPIClient.sessionUpdate(session_update);

        // Force the agent to start the conversation
        const response = {
            'instructions': 'Hello!'
        };
        realtimeAPIClient.responseCreate(response);

        // Full response text has been received
        realtimeAPIClient.addEventListener(OpenAI.Beta.RealtimeAPIEvents.ResponseTextDone, (event) => {
            // Flush ElevenLabs buffer to playback what's left in it
            player.append(" ", true);
            if (!greetingPlayed) {
                greetingPlayed = true;
                // Start sending media to OpenAI
                call.sendMediaTo(realtimeAPIClient);
            }
        });

        realtimeAPIClient.addEventListener(OpenAI.Beta.RealtimeAPIEvents.ResponseTextDelta, (event) => {
            if (player == undefined) {
                // Create real-time TTS player using ElevenLabs as the provider
                player = ElevenLabs.createRealtimeTTSPlayer(event.data.delta, ttsParameters);
                player.sendMediaTo(call);
            } else player.append(event.data.delta);
        });

        // VAD on OpenAI's side has detected input speech 
        realtimeAPIClient.addEventListener(OpenAI.Beta.RealtimeAPIEvents.InputAudioBufferSpeechStarted, (event) => {
            // Stop TTS playback if input speech has been detected
            if (player != undefined) player.clearBuffer();
        });

    } catch (error) {
        // Something went wrong
        Logger.write(error);
        VoxEngine.terminate();
    }
});
```

## Function calling

The great benefit of Voximplant’s serverless architecture is that you can do function calling right in the VoxEngine scenario and return parameters back to the model right there too. That simplifies and speeds up the development process, what most developers would appreciate.

```vox.multicode
env: voxengine
title: Function calling example
description: 
sdk: 
====
highlight: 
link: 
name: 
lang: javascript
----
require(Modules.OpenAI);

VoxEngine.addEventListener(AppEvents.CallAlerting, async ({ call }) => {
    let realtimeAPIClient = undefined;
    let greetingPlayed = false;

    call.answer();
    const callBaseHandler = () => {
        if (realtimeAPIClient) realtimeAPIClient.close();
        VoxEngine.terminate();
    };
    call.addEventListener(CallEvents.Disconnected, callBaseHandler);
    call.addEventListener(CallEvents.Failed, callBaseHandler);

    const OPENAI_API_KEY = 'PUT_YOUR_OPENAI_API_KEY_HERE';
    const MODEL = "gpt-4o-realtime-preview";

    const ON_WEB_SOCKET_CLOSE = (event) => {
        // Connection to OpenAI has been closed 
        VoxEngine.terminate();
    };

    try {
        // Create realtime client instance
        realtimeAPIClient = await OpenAI.Beta.createRealtimeAPIClient({apiKey: OPENAI_API_KEY, model: MODEL , onWebSocketClose: ON_WEB_SOCKET_CLOSE });
        // Start sending media between to the call from an OpenAI agent   
        realtimeAPIClient.sendMediaTo(call);

        // Specify tools info to enable function calling capabilities
        const session_update = {
            // "instructions": "You are a helpful assistant.",
            "voice": "sage",
            "tools": [
                {
                    "type": "function",
                    "name": "forward_to_agent",
                    "description": "Forward the user to a live agent if he asked to talk with an agent or an operator. Confirm the action with the user one time. Respond to the user after the confirmation before calling the tool.",
                    "parameters": {
                        "type": "object",
                        "properties": {},
                        "required": []
                    }
                },
            ],
            "tool_choice": "auto"
        };
        realtimeAPIClient.sessionUpdate(session_update);

        // Force the agent to start the conversation
        const response = {
            'instructions': 'Hello!'
        };
        realtimeAPIClient.responseCreate(response);

        // Start sending media to an OpenAI agent from the call after playback
        realtimeAPIClient.addEventListener(OpenAI.Beta.Events.WebSocketMediaEnded, (event) => {
            if (!greetingPlayed) {
                greetingPlayed = true;
                VoxEngine.sendMediaBetween(call, realtimeAPIClient);
            }
        });

        realtimeAPIClient.addEventListener(OpenAI.Beta.RealtimeAPIEvents.ResponseFunctionCallArgumentsDone, async (event) => {
            // Check the function name and act accordingly      
            if (event.data.name == "forward_to_agent") {
                Logger.write("FORWARDING THE CALL TO AN AGENT");
                call.stopMediaTo(realtimeAPIClient);
                // Forward the call ...
            }
        });
    
    } catch (error) {
        // Something went wrong
        Logger.write(error);
        VoxEngine.terminate();
    }
});
```