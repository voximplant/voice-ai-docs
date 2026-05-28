<!-- vox.description: Integrating Grok with Voximplant. -->
<!-- vox.rank: 1 -->

# Grok Voice Agent API Client

Grok is a large language model developed by xAI that provides conversational AI with real-time knowledge, reasoning capabilities, and a distinctive, witty tone, designed for understanding and generating natural language across a wide range of tasks.

You can integrate the Grok Voice Agent API Client in your Voximplant application via the Grok VoxEngine module. It provides a client interface to communicate with the Grok models in real time and produce both audio and text transcriptions.

## Usage

1. Require the `Modules.Grok` module in your VoxEngine [scenario](/docs/getting-started/basic-concepts/scenarios).
2. Create a `Grok.voiceAgentAPIClient` instance (via the `Grok.createVoiceAgentAPIClient` method) and provide your parameters.
3. Send media between `Call` and `Grok.voiceAgentAPIClient` (via the `*.sendMedia` or `VoxEngine.sendMediaBetween` methods).
4. Listen to the `Grok.voiceAgentAPIClient` events (via the `Grok.VoiceAgentAPIEvents` event list) and implement you application business logic.

Here is the complete scenario example for your reference:

```vox.multicode
env: voxengine
title: Grok Voice Agent API Client
description: 
sdk: 
====
highlight: 
link: xai.grok-voice-agent.js
name: 
----
```

## See also

- [Grok voice agent example with Voximplant](https://github.com/voximplant/grok-voice-agent-example) — A ready-to-run example demonstrating incoming and outgoing calls with the Grok Voice Agent integrated via Voximplant CI.
