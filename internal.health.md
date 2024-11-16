The Health System provides information about the internal state of system components to the users. 
It serves along logging and error reporting, but provides a stateful overview of what works and what doesn't but at the cost of details.

Possible States:
- STOPPED
- HEALTHY
- STARTING
- INJURED
- DEAD

Injured refers to a state where operation is still possible but in a degraded, or likely degraded state. 
This can mean that some features are not available, a partial failure, or after an errors has occurred and full automatic recovery cannot be assumed.

# Panel
The panel displays the list of inputs as a grid of cards with a title, description, and status. 
The cards are also color coded in relation to their status. 

Currently, the health information on the panel is only loaded on page load, so, for up to date information, the page needs to be refreshed manually.

In the future, a websocket connection will automatically update the input state.

# Setting Input Health

Currently, all inputs are required to implement the `getHealth()` function. This function should always return the current health of the input. 
This method is primarily for inputs that prefer the health state to be pulled from externally.

The other option is to inform the system about the inputs health via a calling the `HealthManager.reportStatus(...)` method.
It lets you specify the input and health of the input. This would facilitate a push based approach. 