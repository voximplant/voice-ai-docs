To create a routing rule, navigate to the **Routing** tab in your [application](/docs/getting-started/basic-concepts/applications). You can either click **Create** in the center of the screen or **New rule** in the upper right corner:

![Create a rule](/assets/images/gettingstarted-basicconcepts-routing-createarule.png)

This opens the **New rule** editor, where you can specify the rule name, properties, and attach one or more scenarios:

![New rule editor](/assets/images/gettingstarted-basicconcepts-routing-attachascenario.png)

If you intend to use the scenario for video conferencing, enable the **Video conference** switch. Without this parameter, all video conferences fail with an error.

> :warning: **Warning**: With the **Video conference** switch enabled, all the calls made via SDKs or softphones are billed as video conferences.

The **Pattern** field checks if the call’s destination (the dialed number or username specified in the `e.destination` property of the incoming call) matches any rule’s pattern. If the call’s destination aligns with the pattern, the attached scenario(s) are executed. If the call’s destination doesn’t match the pattern, the attached scenario(s) remain inactive, and the call proceeds to the next routing rule.

The application systematically evaluates the routing rules from top to bottom, with higher-priority rules taking precedence. When the call’s destination matches one of the rules, the rule is executed, and the application disregards any subsequent rules, ensuring that only one rule is executed at a time.

> :info: **Note**: If the destination phone number meets several rules' patterns, only **the first rule** executes.

The **Pattern** field employs regular expressions to create masks for phone numbers or usernames. Common expressions include:

- `.*` means any quantity of any symbols, so all the numbers or usernames match the rule.
- `+?[1-9]\d{1,14}` matches any phone number
- `123.+` matches 1234, 12356, etc., and so on.

For more information on building regular expressions, refer to [Wikipedia](https://en.wikipedia.org/wiki/Regular_expression).

The **Available scenarios** dropdown list enables you to attach one or more scenarios to execute when the rule is triggered.

You can attach **multiple scenarios** to a single rule. In this scenario, the rule executes all the attached scenarios sequentially within a single context, promoting code reuse. This allows you to encapsulate all the functions within a scenario and utilize them in another scenario.

You can view all the attached scenarios in the **Assigned scenarios** field.

After specifying all the settings, click the **Create rule** button to create a rule.