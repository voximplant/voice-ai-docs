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
link: gemini.live-api.js
name: 
----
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
link: gemini.function-calling.js
name: 
----
```

> :info: **Sessions TTL**: Sessions may be terminated automatically once their limits are reached. Connection lifetime is also limited, but you can use session resumption to keep a session active across multiple connections, and context window compression to extend session duration.
  
For details, see the [official documentation](https://ai.google.dev/gemini-api/docs/live-session#maximum-session-duration).