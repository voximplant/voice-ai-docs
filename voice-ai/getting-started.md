<!-- vox.description: The section describes what features Voximplant has and how to implement them. -->
<!-- vox.rank: 1 -->

# Getting started

Before you start integrating voice AI functionality into your project, you need to create a Voximplant application and a scenario.

## Create a Voximplant application

A Voximplant application is a place designed to perform a specific task. It contains [scenarios](/docs/getting-started/basic-concepts/scenarios), [users](/docs/getting-started/basic-concepts/users), attached [phone numbers](/docs/getting-started/basic-concepts/phone-numbers) for calls, and much more.

include ${create-an-application}

You can learn more about Voximplant applications and their sections in the [Getting started → Applications](/docs/getting-started/basic-concepts/applications) section of this documentation.

## Create scenarios within the application

Scenarios in Voximplant are JavaScript documents within a Voximplant application, where you can implement logic processing calls and messages.

include ${create-a-scenario}

> :warning: **Warning!**: DTX traffic during calls can cause excessive latency. Please set `disableDtxForAudio: true` in order to lower audio latency.

## Create routing rules

Routing rules in a Voximplant applications define when and on what conditions to launch existing scenarios. When an incoming call arrives, or you make call via your application, a routing rule decides which scenario to launch.

include ${create-a-routing-rule}

You can learn more about routing rules and ways to launch them in the [Getting started → Routing rules](/docs/getting-started/basic-concepts/routing-rules) section of this documentation.

You may need to buy and attach a [phone number](/docs/getting-started/basic-concepts/phone-numbers) for your application, if you need it.

## Integrate your provider

In the folders below, you can find supported voice AI providers and guides on how to integrate them into your newly created application.

## See also

- [About Voximplant applications](/docs/getting-started/basic-concepts/applications)
- [About Voximplant scenarios](/docs/getting-started/basic-concepts/scenarios)
- [About Voximplant users](/docs/getting-started/basic-concepts/users)
- [About Voximplant routing rules](/docs/getting-started/basic-concepts/routing-rules)
- [About Voximplant phone numbers](/docs/getting-started/basic-concepts/phone-numbers)