# Possible FMOD Errors
## FMOD.dll is not found.
To fix this copy the FMOD.dll library file from Dependencies/FMOD/lib/x64/ into the Executable Directory. This will be at SOLUTIONDIR/x64/Debug(or Release)/

# Load Audio
### Description
Loads audio from a directory supplied in the arguments. Can also specify whether the audio should loop in the arguments aswell. <br>
**NOTE:**
Looping audio has to be defined on load and cannot be changed at runtime.

### Example
```c++
audioController->LoadAudio(L"C:/Directory/To/Wav/File.wav", "audioID", false);
```
### Returns
HRESULT **S_OK** on success <br>
Dynamic HRESULT on failure.

# Start Audio
### Description
Starts a specified audio that has been loaded previously. <br>
**NOTE:**
Trying to start a audio that does not exist will print an error to the console.

### Example
```c++
audioController->PlayAudio("audioID");
```

### Returns
HRESULT **S_OK** on success <br> 
HRESULT **CRYPT_E_NOT_FOUND** on failure to find specified audio.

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
HRESULT **S_OK** on success<br>
HRESULT **CRYPT_E_NOT_FOUND** on failure to find specified audio<br>
HRESULT **S_FALSE** when trying to stop a audio that is not playing.

# Destroy Audio
### Description
Destroys a audio object. <br>

### Example
```c++
audioController->DestroyAudio("audioID");
```

### Returns
HRESULT **S_OK** on success<br>
HRESULT **CRYPT_E_NOT_FOUND** on failure to find specified audio<br>