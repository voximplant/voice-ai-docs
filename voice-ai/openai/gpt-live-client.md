<!-- vox.description: Learn how to create an OpenAI realtime API client with Voximplant. -->
<!-- vox.rank: 2 -->

# GPT-Live API Client

OpenAI’s GPT-Live is a full-duplex voice model designed for fluid, natural audio interactions. Unlike traditional turn-based AI, it can listen and speak simultaneously, enabling immediate responses and natural interruption handling. Originally built for ChatGPT’s advanced Voice mode, this model is now available via the API to power hyper-realistic, real-time voice workflows.

The key difference from standard gpt-realtime models is its architecture. While standard realtime models handle reasoning and audio generation in a single, heavy loop, GPT-Live-1 acts as an ultra-fast, lightweight front-end voice layer. It manages call flow, tone, and interruption tracking while delegating complex reasoning and tool calling asynchronously to backend models, ensuring the audio stream never lags during intensive tasks.

This API client provides an interface to GPT-Live (gpt-live-1) over WebSocket. GPT-Live handles listening and speaking. The backend decides how to complete tasks and which tools to call.

## Usage

- Require the `Modules.OpenAI` module.
- Create an `OpenAI.LiveAPIClient` instance with `OpenAI.createLiveAPIClient`.
- Send `sessionStart()` as the first custom event. Put the live voice model in `session.model` (`gpt-live-1`). Put the backend Responses model in `session.delegation.responses.model`.
- Wait for `OpenAI.LiveAPIEvents.SessionStarted` before sending media or other commands.
- Send media between `Call` and the client with `VoxEngine.sendMediaBetween`.
- Stream call audio continuously. GPT-Live decides when to speak. Do not send audio-buffer commits or a voice-turn `responseCreate()`
- Listen to `OpenAI.LiveAPIEvents`

Put conversation style in `session.instructions`. Put business rules and tool schemas in `session.delegation.responses`. Function calls arrive in `OpenAI.LiveAPIEvents.ResponseEvent`. Unwrap the nested `event` (for example inner `response.output_item.done`) and preserve the outer `delegation_id`. Return tool results with `responseItemCreate()` (`function_call_output`), then `responseCreate()` to continue backend work. Always include `delegation_id` on instruction, thinking, and commentary appends (`null` for session-wide context).

Captions are `SessionInputTranscriptDelta` and `SessionOutputTranscriptDelta`. OpenAI does not emit an end-of-speech audio-done event. The platform emits `AgentStartedSpeaking` and `AgentStoppedSpeaking` from Live output audio so you can detect when the agent is speaking (including before the caller hears playback). Mute or buffer playback on the client as needed. For `Agentic.VoiceDSP`, call `signalAssistantTurnStarted()` / `signalAssistantTurnEnded()` from these events yourself. There is no automatic wiring. Close with `sessionClose()` and wait for `SessionClosed`.

Here is the full scenario example for your reference:

```vox.multicode
env: voxengine
title: GPT-Live API Client
description: 
sdk: 
====
highlight: 
link: openai.create-live-api-client.js
name: 
----
```

## See also

- [OpenAI Live API](https://developers.openai.com/api/docs/guides/live)
- [GPT-Live migration guide](https://developers.openai.com/api/docs/guides/live-migration)
- [Primary WebSocket events](https://developers.openai.com/api/reference/resources/live/primary-websocket)