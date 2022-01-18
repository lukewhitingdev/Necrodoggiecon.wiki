# Add Listener
### Description
Adds a listener to listen for when the event is raised. Takes a void function with 0 arguments as its argument.

### Examples
```c++
// Functions that are passed into events are required to be void return type and take zero arguments
void functionThatWillTriggerOnRaise()
{
   // Do Work when event is raised.
}

EventSystem::AddListener("EventID", functionThatWillTriggerOnRaise);
```

# Trigger Event
### Description
Raises an event for the specified EventID, will trigger all functions currently in the eventList for the specified eventID.

### Examples
```c++
EventSystem::TriggerEvent("EventID");
```