<!-- vox.description: How to bring your own LLM with Voximplant. -->
<!-- vox.rank: 2 -->

# Bring your own LLM

Voximplant allows you to use your own text-based large language model (LLM) to build voice AI applications on top of the Voximplant platform. This approach gives you full control over the model provider and orchestration logic, while Voximplant handles the voice layer required for real-time phone and voice interactions.

With this architecture, your LLM remains responsible for understanding context, generating responses, and executing business logic, while Voximplant provides the tools needed to convert spoken audio into text, detect when the user starts and finishes speaking, and synthesize the generated response back into speech.

## What Voximplant provides

### STT with multiple providers and languages

Voximplant provides [automatic speech-to-text](/docs/guides/speech/asr) through multiple providers, allowing you to select the option that best matches your requirements for language support, latency, quality, and pricing.

This makes it possible to adapt your application to different markets and use cases, whether you need support for a specific language, better recognition quality in noisy environments, or a provider that aligns with your infrastructure and cost targets.

### VAD and turn detection

To create natural and responsive conversations, it is important not only to recognize speech, but also to understand when the user is speaking and when they have actually finished their thought.

For this purpose, Voximplant uses [Silero VAD and Pipecat Turn Detection](/docs/guides/speech/vad-turn-detection).

Silero VAD separates speech from silence and background noise in the incoming audio stream. Pipecat Turn Detection complements this by distinguishing between a short pause inside a sentence and the actual end of the user’s response.

Used together, these modules help reduce interruptions and unnecessary delays, making voice agents feel more natural in real-time conversations.

### TTS with multiple providers and languages

After your LLM generates a text response, Voximplant can [convert that text into speech](/docs/speech/tts) using text-to-speech providers with support for multiple languages and voices.

As with STT, you can choose the TTS provider that best fits your scenario. This gives you flexibility in selecting the voice quality, language coverage, speaking style, and pricing model that work best for your application.

## Usage example

In the example below, we use the [OpenAI Responses API client](/docs/references/voxengine/openai/responsesapiclient) to demonstrate how a text-based LLM can be integrated with Voximplant.

You can specify a custom OpenAI-compatible API endpoint in the [baseUrl](https://voximplant.com/docs/references/voxengine/openai/chatcompletionsapiclientparameters#baseurl) parameter of [OpenAI.ChatCompletionsAPIClientParameters](https://voximplant.com/docs/references/voxengine/openai/chatcompletionsapiclientparameters). See the example below to understand how it works:

```vox.multicode
env: voxengine
title: OpenAI Responses API example
description: 
sdk: 
====
highlight: 
link: open-ai.responses-api-bring-your-own-llm.js
name: 
----
```
