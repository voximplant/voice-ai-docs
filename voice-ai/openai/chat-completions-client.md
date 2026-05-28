<!-- vox.description: Learn how to create an OpenAI chat completions client with Voximplant. -->
<!-- vox.rank: 3 -->

# Chat Completions API Client

The OpenAI Chat Completions API Client allows developers to integrate the OpenAI Chat Completions API for generating conversational AI responses. It takes a structured sequence of messages with roles like system, user, and assistant, and returns AI-generated replies that follow the conversation context, making it ideal for chatbots, dialogue systems, or any feature requiring context-aware text generation.

Focused on text-based conversation, the client supports multi-turn context and allows developers to influence behavior through system instructions. Its main purpose is to produce natural, coherent responses based on the conversation history you provide, serving as a foundation for building interactive chat experiences.

Learn more about the [OpenAI Chat Completions API](https://developers.openai.com/api/reference/chat-completions/overview).

## Usage

To use the Chat Completions API Client:

- Require the `Modules.OpenAI` module
- Create an `OpenAI.ChatCompletionsClient` instance (via the `OpenAI.createChatCompletionsClient` method) and provide your parameters
- Use the [OpenAI Chat Completions API](https://developers.openai.com/api/reference/chat-completions/overview) functionality, send your parameters via the `*.createChatCompletion` method
- Listen to the `OpenAI.ChatCompletionsClient` events (via the `OpenAI.ChatCompletionsEvents` event list) and implement you application business logic

Here is the complete scenario example for your reference:

```vox.multicode
env: voxengine
title: OpenAI Chat Completions API Client
description: 
sdk: 
====
highlight: 
link: open-ai.chat-completions-api.js
name: 
----
```
