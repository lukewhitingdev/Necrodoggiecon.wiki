# Debug Console
The debug console will pop up on application load. <br>
To output a **message** to the console you can call: `Debug::Log("Message");` <br>
To output an **error** to the console you can call: `Debug::LogError("ErrorMessage");` <br>
It also supports **arguments** like printf: `Debug::Log("Formatted %s", "Message");`
