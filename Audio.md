# Possible FMOD Errors
## FMOD.dll is not found.
To fix this copy the FMOD.dll library file from Dependencies/FMOD/lib/x64/ into the Executable Directory. This will be at SOLUTIONDIR/x64/Debug(or Release)/

# Load Audio
### Description
Loads audio from a directory supplied in the arguments.

### Example
```c++
audioController->LoadAudio("Path/To/File");
```
### Returns
**CAudio*** on success <br>
**nullptr** on failure

# Play Audio
### Description
Starts a specified audio that has been loaded previously. <br>
**NOTE:**
Trying to start a audio that does not exist will print an error to the console.

### Example
```c++
audioController->PlayAudio("Path/To/File");
```

### Returns
**true** on success <br>
**false** on failure

# Stop Audio
### Description
Stops a audio that is playing. <br>
**NOTE:**
Trying to stop a audio that is not playing will print a error to the console.

### Example
```c++
audioController->StopAudio("audioID");
```

### Returns
**true** on success <br>
**false** on failure

# Destroy Audio
### Description
Destroys a audio object. <br>

### Example
```c++
audioController->DestroyAudio("audioID");
```

### Returns
**true** on success <br>
**false** on failure

# Add Emitter
### Description
Adds an audio emitter to be tracked by the audio system and attenuated. <br>

### Example
```c++
audioController->AddEmitter(new CEmitter());
```

# Remove Emitter
### Description
Removes an audio emitter from being tracked by the audio system and attenuated. <br>

### Example
```c++
audioController->RemoveEmitter(emitter);
```

# Get All Emitters Within Range
### Description
Gets all emitters within a specified range. <br>

### Example
```c++
audioController->GetAllEmittersWithinRange(emitter);
```

# Update
### Description
Updates the attenuation of all emitters in range and updates the FMOD System <br>

### Example
```c++
audioController->Update(Vector3(listenerPosition), deltaTime);
```