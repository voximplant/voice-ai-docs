<!-- vox.description: Integrating Ultravox with Voximplant. -->
<!-- vox.rank: 4 -->

# WebSocket API Client

Ultravox is a multimodal LLM that understands text and human speech without separate STT. It converts audio to LLM’s high-dimensional space, responding faster than systems with separate STT and LLM components.

You can integrate [Ultravox WebSocket API client](https://docs.ultravox.ai/guides/websockets#creating-a-websocket-call) in your Voximplant application via the Ultravox VoxEngine module. It provides you a client interface to communicate with Ultravox models in real time and produce both audio and text transcriptions.

## Usage

1. Require the `Modules.Ultravox` module in your VoxEngine [scenario](/docs/getting-started/basic-concepts/scenarios).
2. Create an `Ultravox.WebSocketAPIClient` instance (via the `Ultravox.createWebSocketAPIClient` method) and provide your parameters.
3. Send media between `Call` and `Ultravox.WebSocketAPIClient` (via the `*.sendMedia` or `VoxEngine.sendMediaBetween` methods).
4. Listen to the `Ultravox.WebSocketAPIClient` events (via the `Ultravox.WebSocketAPIEvents` event list) and implement you application business logic.

### Connecting to Ultravox agents

There are 3 ways fo connecting your Voximplant application to Ultravox agents:

1. Call to an agent is created via the [Create Call](https://docs.ultravox.ai/api-reference/calls/calls-post) API method from a Voximplant scenario.
2. Call to an agent is created via the [Create Agent Call](https://docs.ultravox.ai/api-reference/agents/agents-calls-post) API method from a Voximplant scenario.
3. Voximplant scenario joins an existing Ultravox call via the `joinUrl` setting.  
**Important**: The Ultravox call should be created with `medium` set to `serverWebSocket` and both `inputSampleRate` and `outputSampleRate` set to `16000`, for the call audio to work properly. Refer to the [Ultravox documentation](https://docs.ultravox.ai/api-reference/calls/calls-post#body-medium-server-web-socket) for more information.

Depending on the connection method, the VoxEngine scenario looks the following way:

1. Create Call method

```vox.multicode
env: voxengine
title: Ultravox Create Call method
description: 
sdk: 
====
highlight: 
link: ultravox.create-call.js
name: 
----
```

2. Create Agent Call method

```vox.multicode
env: voxengine
title: Ultravox Create Agent Call method
description: 
sdk: 
====
highlight: 
link: ultravox.create-agent-call.js
name: 
----
```

3. Existing call's joinUrl method

```vox.multicode
env: voxengine
title: Ultravox existing call joining
description: 
sdk: 
====
highlight: 
link: ultravox.existing-call-joining.js
name: 
----
```

## Frequently asked questions

**Q:** **The AI voice on the phone is choppy and high-pitched. What do I do?**  
**A:** Set the `inputSampleRate` property on the Ultravox side to 16000, this should fix the issue.
