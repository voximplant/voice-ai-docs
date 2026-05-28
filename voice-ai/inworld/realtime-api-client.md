<!-- vox.description: Integrating Inworld Realtime API client with Voximplant. -->
<!-- vox.rank: 1 -->

# Realtime API client

The Realtime API client connects to the [Inworld Realtime WebSocket API](https://docs.inworld.ai/api-reference/realtimeAPI/realtime/realtime-websocket). It supports bidirectional audio streaming, text transcriptions, conversation items, and model responses.

## Usage

1. Require the `Modules.Inworld` module in your VoxEngine [scenario](/docs/getting-started/basic-concepts/scenarios).
2. Create an `Inworld.RealtimeAPIClient` instance via `Inworld.createRealtimeAPIClient` and provide your parameters.
3. Send media between a `Call` (or another media unit) and the client via `*.sendMediaTo`, `*.sendMedia`, or `VoxEngine.sendMediaBetween`.
4. Send Realtime API commands via the client methods (`sessionUpdate`, `responseCreate`, and others). Find payload formats in the [Inworld Realtime WebSocket API](https://docs.inworld.ai/api-reference/realtimeAPI/realtime/realtime-websocket) documentation.
5. Listen to `Inworld.RealtimeAPIEvents` and `Inworld.Events`, then implement your application logic.

Here is the complete scenario example for your reference:

```vox.multicode
env: voxengine
title: Inworld Realtime API client
description: 
sdk: 
====
highlight: 
link: inworld.create-realtime-api-client.js
name: 
----
```

## Inworld Realtime TTS Player

`Inworld.createRealtimeTTSPlayer` provides text-to-speech over WebSocket using the [Inworld TTS WebSocket API](https://docs.inworld.ai/api-reference/ttsAPI/texttospeech/synthesize-speech-websocket).

See the [Realtime text-to-speech](/docs/guides/speech/realtime-tts#inworld) article for usage and a scenario example.
