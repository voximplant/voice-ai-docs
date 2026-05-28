<!-- vox.description: Learn how to create an ElevenLabs realtime API client with Voximplant. -->
<!-- vox.rank: 3 -->

# Realtime client

Yandex offers advanced conversational voice agents that can be seamlessly connected to your Voximplant applications via the WebSocket protocol. It provides high-quality TTS and STT capabilities, powered by Yandex’s own large language model, and includes a turn-taking system capable of handling thousands of simultaneous calls.

In this article, you will discover how to integrate Yandex’s real-time voice client into your application.

## Usage

1. Require the `Modules.Yandex` module in your VoxEngine [scenario](/docs/getting-started/basic-concepts/scenarios).
2. Create an `Yandex.RealtimeAPIClient` (via the `Yandex.createRealtimeAPIClient` method) instance and provide your parameters.
3. Send media between a `Call` and `Yandex.RealtimeAPIClient` via the  `*.sendMedia` or `VoxEngine.sendMediaBetween` methods.
4. Listen to the `Yandex.RealtimeAPIClient` events and implement you application business logic.

Here is the complete scenario example for your reference:

```vox.multicode
env: voxengine
title: Conversational AI client
description: 
sdk: 
====
highlight: 
link: yandex.create-realtime-api-client.js
name: 
----
```
