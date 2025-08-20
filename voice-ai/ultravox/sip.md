<!-- vox.description: Integrating Ultravox with Voximplant. -->
<!-- vox.rank: 5 -->

# SIP trunking

With Voximplant, you can connect the Ultravox LLM service to an existing SIP telephony server. This allows you to use Ultravox AI assistants to handle your calls and assist your customers right from your existing infrastructure.

Voximplant acts as a gateway, managing connection with Ultravox via WebSockets and making/receiving calls via SIP.

![Gateway](/assets/images/voice-ai-ultravox-sip.png)

## Contents

- [Handling incoming calls](#handling-incoming-calls)
- [Making outgoing calls](#making-outgoing-calls)

## Handling incoming calls

Follow the steps below to connect Ultravox to your SIP PBX server.

### Create a Voximplant application

include ${create-an-application}

You can learn more about Voximplant applications and their sections in the [Getting started → Applications](/docs/getting-started/basic-concepts/applications) section of this documentation.

### Create scenarios within the application

Scenarios in Voximplant are JavaScript documents within a Voximplant application, where you can implement logic processing calls and messages.

include ${create-a-scenario}

You can learn more about scenarios and their best practice tips in the [Getting started → Scenarios](/docs/getting-started/basic-concepts/scenarios) section of this documentation.

### Utilize our ready-to-use scenarios

To connect your SIP PBX with the Ultravox LLM, we prepared ready-to use scenarios for incoming and outgoing calls.

> :info: **Please note**: We have hidden sensitive information in these scenarios, such as API keys, with placeholders. Please, replace the placeholders with your actual Ultravox credentials.

Here is the `incoming` scenario for processing incoming calls forwarded to Voximplant:

```vox.multicode
env: voxengine
title: Incoming calls scenario
description: 
sdk: 
====
highlight: 
link: 
name: 
lang: javascript
----
require(Modules.Ultravox);
  
VoxEngine.addEventListener(AppEvents.CallAlerting, async ({ call }) => {
  let webSocketAPIClient = undefined;
  
  call.answer();
  const callBaseHandler = () => {
    if (webSocketAPIClient) webSocketAPIClient.close();
    VoxEngine.terminate();
  };
  call.addEventListener(CallEvents.Disconnected, callBaseHandler);
  call.addEventListener(CallEvents.Failed, callBaseHandler);
  
  const onWebSocketClose = (event) => {
    Logger.write('===ON_WEB_SOCKET_CLOSE==');
    Logger.write(JSON.stringify(event));
    VoxEngine.terminate();
  };
  
  const ULTRAVOX_API_KEY = 'YOUR_ULTRAVOX_API_KEY';
  const AUTHORIZATIONS = {
    'X-API-Key': ULTRAVOX_API_KEY,
  };
  
  const MODEL = 'fixie-ai/ultravox';
  const VOICE_NAME = 'Mark';
  const PATH_PARAMETERS = {};
  
  // Use this object when Ultravox.HTTPEndpoint.CREATE_AGENT_CALL  
  const PATH_PARAMETERS_AGENT_CALL = {agent_id: "YOUR-AGENT-ID"};
  
  const QUERY_PARAMETERS = {};
  const BODY_CREATE_CALL = {
    systemPrompt: 'You are a helpful assistant',
    model: MODEL,      
    voice: VOICE_NAME, 
  };
  
  // Use this object when Ultravox.HTTPEndpoint.CREATE_AGENT_CALL  
  const BODY_CREATE_AGENT_CALL = {};
  
  const webSocketAPIClientParameters = {
    // or Ultravox.HTTPEndpoint.CREATE_AGENT_CALL
    endpoint: Ultravox.HTTPEndpoint.CREATE_CALL, // Change for agent call
    authorizations: AUTHORIZATIONS,
    pathParameters: PATH_PARAMETERS, // Change for agent call
    queryParameters: QUERY_PARAMETERS,
    body: BODY_CREATE_CALL, // Change for agent call
    onWebSocketClose,
  };
  
  try {
    webSocketAPIClient = await Ultravox.createWebSocketAPIClient(webSocketAPIClientParameters);
    VoxEngine.sendMediaBetween(call, webSocketAPIClient);
  
    webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.Unknown, (event) => {
      Logger.write('===Ultravox.WebSocketAPIEvents.Unknown===');
      Logger.write(JSON.stringify(event));
    });
  
    webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.HTTPResponse, (event) => {
      Logger.write('===Ultravox.WebSocketAPIEvents.HTTPResponse===');
      Logger.write(JSON.stringify(event));
    });
  
    webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.State, (event) => {
      Logger.write('===Ultravox.WebSocketAPIEvents.State===');
      Logger.write(JSON.stringify(event));
    });
  
    webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.Transcript, (event) => {
      Logger.write('===Ultravox.WebSocketAPIEvents.Transcript===');
      Logger.write(JSON.stringify(event));
    });
  
    webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.ClientToolInvocation, (event) => {
      Logger.write('===Ultravox.WebSocketAPIEvents.ClientToolInvocation===');
      Logger.write(JSON.stringify(event));
    });
  
    webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.Debug, (event) => {
      Logger.write('===Ultravox.WebSocketAPIEvents.Debug===');
      Logger.write(JSON.stringify(event));
    });
  
    webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.PlaybackClearBuffer, (event) => {
      Logger.write('===Ultravox.WebSocketAPIEvents.PlaybackClearBuffer===');
      Logger.write(JSON.stringify(event));
      if (webSocketAPIClient) webSocketAPIClient.clearMediaBuffer();
    });
  
    const inputTextMessageContent = {
      type: 'input_text_message',
      text: 'HI!',
    };
    webSocketAPIClient.inputTextMessage(inputTextMessageContent);
  } catch (error) {
    Logger.write('===SOMETHING_WENT_WRONG===');
    Logger.write(error);
    VoxEngine.terminate();
  }
});
```

### Create routing rules

Routing rules in a Voximplant applications define when and on what conditions to launch existing scenarios. When an incoming call arrives or you make call via your SIP PBX server, a routing rule decides which scenario to launch.

include ${create-a-routing-rule}

You can learn more about routing rules and ways to launch them in the [Getting started → Routing rules](/docs/getting-started/basic-concepts/routing-rules) section of this documentation.

### Configure your SIP PBX

Your configuration depends on the type of the PBX that you use and internet access that it has

#### You are using a self-hosted PBX connected to the internet with a fixed public IP address

In this case you need to:

1. Whitelist the IP address of your PBX in the [Security](https://manage.voximplant.com/settings/security/white_list) section of Voximplant Control Panel.
2. Configure your PBX to forward calls to the following SIP URI: sip:{number}@{app_name}.{account_name}.voximplant.com. `number` may be any number or username that matches the regular expression specified earlier when configuring the routing rules. `app_name` and `account_name` are the names of the Voximplant application and account respectively.

#### You are using cloud PBX

In this case Voximplant can resemble a user in your cloud PBX. So, to complete the configuration you need to:

1. Create a user in your cloud PBX accountу.
2. Configure your PBX to forward calls that need to be handled by the voice bot to the user you have just created.
3. Create a [SIP registration](https://manage.voximplant.com/settings/sip_registrations) with credentials of the created user and the domain name of the cloud PBX instance you use.
4. Attach the SIP registration to the application in `SIP registations` section of application configuration. When doing so, select the routing rule for incoming calls created earlier.

## Making outgoing calls

Voximplant can initiate outgoing calls to your PBX and join them to the voice agent. This can be done by calling the [StartScenarios](/docs/references/httpapi/scenarios#startscenarios) Management API method from your system and passing the number and caller ID parameters as it is explained below.

### Configuring Voximplant account

1. Create an application the same way as [described above](#create-a-voximplant-application).
2. Create a call scenrio. Here is the sample scenario for starting outgoing calls. Please note that Ultravox and PBX connection information need to be provided in the script instead of placeholders.

```vox.multicode
env: voxengine
title: Outgoing calls scenario
description: 
sdk: 
====
highlight: 
link: 
name: 
lang: javascript
----
require(Modules.Ultravox);

VoxEngine.addEventListener(AppEvents.Started, async () => {
  let webSocketAPIClient = undefined;
  // Obtain parameters passed to call
  const customData = JSON.parse(VoxEngine.customData());
  
  const call = VoxEngine.callSIP(`sip:${customData["number"]}@YOUR_PBX_ADDRESS`,customData["callerid"]);
  
  const callBaseHandler = () => {
    if (webSocketAPIClient) webSocketAPIClient.close();
    VoxEngine.terminate();
  };
  call.addEventListener(CallEvents.Disconnected, callBaseHandler);
  call.addEventListener(CallEvents.Failed, callBaseHandler);
  
  call.addEventListener(CallEvents.Connected, async () => {
     const onWebSocketClose = (event) => {
       Logger.write('===ON_WEB_SOCKET_CLOSE==');
       Logger.write(JSON.stringify(event));
       VoxEngine.terminate();
     };
       
     const ULTRAVOX_API_KEY = 'YOUR_ULTRAVOX_API_KEY';
     const AUTHORIZATIONS = {
       'X-API-Key': ULTRAVOX_API_KEY,
     };
         
     const MODEL = 'fixie-ai/ultravox';
     const VOICE_NAME = 'Mark';
     const PATH_PARAMETERS = {};
     
     // Use this object when Ultravox.HTTPEndpoint.CREATE_AGENT_CALL  
     const PATH_PARAMETERS_AGENT_CALL = {agent_id: "YOUR-AGENT-ID"};

     const QUERY_PARAMETERS = {};
     const BODY_CREATE_CALL = {
       systemPrompt: 'You are a helpful assistant',
       model: MODEL,      
       voice: VOICE_NAME, 
     };
     
     // Use this object when Ultravox.HTTPEndpoint.CREATE_AGENT_CALL  
     const BODY_CREATE_AGENT_CALL = {};
     
     const webSocketAPIClientParameters = {
       // or Ultravox.HTTPEndpoint.CREATE_AGENT_CALL
       endpoint: Ultravox.HTTPEndpoint.CREATE_CALL, // Change for agent call
       authorizations: AUTHORIZATIONS,
       pathParameters: PATH_PARAMETERS, // Change for agent call
       queryParameters: QUERY_PARAMETERS,
       body: BODY_CREATE_CALL, // Change for agent call
       onWebSocketClose,
     };
       
     try {
       webSocketAPIClient = await Ultravox.createWebSocketAPIClient(webSocketAPIClientParameters);
       VoxEngine.sendMediaBetween(call, webSocketAPIClient);

       webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.Unknown, (event) => {
         Logger.write('===Ultravox.WebSocketAPIEvents.Unknown===');
         Logger.write(JSON.stringify(event));
       });
     
       webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.HTTPResponse, (event) => {
         Logger.write('===Ultravox.WebSocketAPIEvents.HTTPResponse===');
         Logger.write(JSON.stringify(event));
       });
     
       webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.State, (event) => {
         Logger.write('===Ultravox.WebSocketAPIEvents.State===');
         Logger.write(JSON.stringify(event));
       });
     
       webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.Transcript, (event) => {
         Logger.write('===Ultravox.WebSocketAPIEvents.Transcript===');
         Logger.write(JSON.stringify(event));
       });
     
       webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.ClientToolInvocation, (event) => {
         Logger.write('===Ultravox.WebSocketAPIEvents.ClientToolInvocation===');
         Logger.write(JSON.stringify(event));
       });
     
       webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.Debug, (event) => {
         Logger.write('===Ultravox.WebSocketAPIEvents.Debug===');
         Logger.write(JSON.stringify(event));
       });
     
       webSocketAPIClient.addEventListener(Ultravox.WebSocketAPIEvents.PlaybackClearBuffer, (event) => {
         Logger.write('===Ultravox.WebSocketAPIEvents.PlaybackClearBuffer===');
         Logger.write(JSON.stringify(event));
         if (webSocketAPIClient) webSocketAPIClient.clearMediaBuffer();
       });
     
       const inputTextMessageContent = {
         type: 'input_text_message',
         text: 'HI!',
       };
       webSocketAPIClient.inputTextMessage(inputTextMessageContent);
     } catch (error) {
       Logger.write('===SOMETHING_WENT_WRONG===');
       Logger.write(error);
       VoxEngine.terminate();
     }
  });
});
```

3. Create a routing rule and attach the scenario to it. The rule pattern can be arbitrary in this case because the pattern is only used when processing incoming calls.

### Configure your PBX

You can either whitelist the Voximplant SIP IP addresses or create a user in your PBX and use its credentials to authenticate. In the first case you can use the [API endpoint](http://api.voximplant.com/getMediaResources?with_sbcs) to get Voximplant SIP IP addresses. In the latter case you need to pass authentication information to the [callSIP](/docs/references/voxengine/voxengine/callsip) function in the secnario.

The outgoing scenario accepts the `customData` parameter in the following format:

```js
{"callerid":"16503333333", "number":"16504444444"}
```

You can provide this parameter when launching the scenario via a **routing rule** or [StartScenarios](/docs/references/httpapi/scenarios#startscenarios) Management API method.