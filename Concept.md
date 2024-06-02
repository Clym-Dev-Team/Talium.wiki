The Idea of this Bot is to be able to rapidly and easily add new features without impacting the rest of the system. This often boils down to getting events from other sources, like Twitch, a donation Service, or something else; and executing something when a command is triggered, that will then be printed out in the command. That's why we focused on making these two things easy and decoupled from the rest of the system.

The System consists of two main parts, one for getting and working with external events, Inputs and Subscriber; and one for working with Commands, Hooks. 

> [!NOTE]
> This is only brief overview, for more information read their respective pages
> - [Publish & Subscribe to Events](Publish%20&%20Subscribe%20to%20Events.md)
> - [Inputs (API Endpoints)](Inputs%20(API%20Endpoints))
> - [Hooks](Hooks)

Inputs are threads that run all the time and handle the connection to external services, if they receive an Event they publish it through the EventDispatcher onto the main EventBus.
The Events will then used to call all Inputs that subscribed to the specific Event. These Inputs can then save the data to the database, call a Command, or just log the data. 
If they wanted to trigger a Command they would publish back a synthetic Chatmessage that would trigger that Command. 

A Hook consists of a static Method that is defined in the main.modules directory and annotated with the @Hook decorator. 
It takes in 0 or more Strings as arguments and has to return a String. 
This Hook can then be mentioned in a Command with Strings or other Hooks as its source of arguments; and it will be parsed out, the Method found, and executed. 
The Hooks return value will then be used to replace the Hook call in the Command. 

This allows you to execute any predefined Java Code if a Command gets triggered. It also allows you to construct more complex functionality by using one Hook as the parameter of another. 
e.g. using a Chatuser supplied value in a Hook to do a Math operation to then use as a Index into a file and then print the line at that index into the Chat. 
It is of course still possible to combine this into a single Hook to have more Control over its behavior and make it nicer to work with. 
This system allows the Moderators to quickly introduce new functionality without needing to develop a function for that specific use case and deploy the entire Bot again. 
In some ways, Hooks in Commands are a sort of mini scripting Language, and should be used with the caution of a small scripting language, there are limits as to how much complexity should be implemented simply by nesting Hooks. 

In this System, Commands take a very important place because they sort a primitive building block of almost all functionality and the only allowed path to send Twitch Chatmessages. 
This has the advantage that no output in the Chat is hard coded in the Bot, and everything can be changed by the Mods at runtime, by changing the Commands in the Database. 
But this also means that the tooling for Commands need to be very good to make working with Commands enjoyable.


With these functionalities you could already implement a basic giveaway system, because fundamentally a giveaway is just a Command that consumes a set amount of coins, and ads you to a list. 
With another command to get a random user from that list. (Maybe you also have an attached Timer with a descriptive Command)