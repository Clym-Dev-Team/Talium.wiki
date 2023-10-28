A Twitch Command is usually a predefined text that is posted into the Chat when the Command is triggered by another users Chatmessage.

Our Commands extend this default model with a few quality of life and management functionalities, but a Commands still consists of these two pieces, the Output Texts, and the conditions for triggering the Command like the Regex Matcher/trigger word, the cooldown and permissions. If all conditions are met, the output is evaluated for [Hooks](Hooks) and send into the Chat. 
We also added settings for management purposes, like if the Command is a template, and if it is auto created.

>[!NOTES]
>[Hooks](Hooks) are a really important part of using Commands, they are what makes our Commands dynamic and really powerful, so please have a look -> [Hooks](Hooks.md)

A Command can either be triggered by a simple `!example` command, or a mod defined Regex matcher. 
Under the Hood the simple `!` Command is translated into a Regex Matcher.

>[!IMPORTANT]
>It is currently unclear if a Regex has to match the entire Message or just a part of it. Track the current status on [Github](https://github.com/orgs/Clym-Dev-Team/projects/1/views/1?pane=issue&itemId=29525774)
