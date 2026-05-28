<!-- vox.description: Integrating Deepgram with Voximplant. -->
<!-- vox.rank: 4 -->

# Voice Agent API Client

Deepgram AI is a fast, unified voice platform that delivers instant speech-to-text, natural text-to-speech, and smart conversational handling, making it easy to build responsive, human-like voice experiences.

You can integrate the Deepgram Voice Agent API Client in your Voximplant application via the Deepgram VoxEngine module. It provides a client interface to communicate with the Deepgram models in real time and produce both audio and text transcriptions.

## Usage

1. Require the `Modules.Deepgram` module in your VoxEngine [scenario](/docs/getting-started/basic-concepts/scenarios).
2. Create a `Deepgram.VoiceAgentClient` instance (via the `Deepgram.createVoiceAgentClient` method) and provide your parameters.
3. Send media between `Call` and `Deepgram.VoiceAgentClient` (via the `*.sendMedia` or `VoxEngine.sendMediaBetween` methods).
4. Listen to the `Deepgram.VoiceAgentClient` events (via the `Deepgram.VoiceAgentEvents` event list) and implement you application business logic.

Here is the complete scenario example for your reference:

```vox.multicode
env: voxengine
title: Deepgram Voice Agent API Client
description: 
sdk: 
====
highlight: 
link: deepgram.voice-agent.js
name: 
----
```
