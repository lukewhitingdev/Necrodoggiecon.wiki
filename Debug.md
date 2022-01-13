# Console
## Debug Message
### Description
Outputs an message to the console.<br>
### Example
```c++
Debug::Log("Message Formatting: %s", "enabled");
```
## Debug Error
### Description
Outputs an error to the console.<br>
### Example
```c++
Debug::LogError("Message Formatting: %s", "enabled");
```
## Debug HRESULT
### Description
Outputs a HRESULT to the console.<br>
### Example
```c++
Debug::LogHResult(hr,"Message Formatting: %s", "enabled");
```