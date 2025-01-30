Here are some interesting places to poke around:

# User Data
`/data/UserData` is the home directory of the `ableton` user. This data appears to persist between reboots.

It contains
```
/data/UserData/UserLibrary/Track Presets
/data/UserData/UserLibrary/Sets
/data/UserData/UserLibrary/Samples
/data/UserData/UserLibrary/Recordings
/data/UserData/UserLibrary/Audio Effects
```

Which mostly contain what you would expect: 
`Track Presets` contains `.ablpreset` files, able to be loaded by various Move instrument devices

![CleanShot 2025-01-29 at 17 18 12@2x](https://github.com/user-attachments/assets/f801b1fd-2675-4b8f-818d-17dc3766f366)

`Sets` contains your locally stored sets, with .abl files, and any samples in use

![CleanShot 2025-01-29 at 17 17 44@2x](https://github.com/user-attachments/assets/efffd3c9-e460-4934-867c-cf0e57944b0d)

`Samples` contains any Samples you have uploaded

`Recordings` contains any audio Recordings you have made

`Audio Effects` is empty 🤔 

# Core Library

The built-in library of presets and samples is found in /data/CoreLibrary/

# /opt/move

There are a number of binaries for Move's operation located in /opt/move including benchmark scripts and helper applications

![CleanShot 2025-01-29 at 17 23 37@2x](https://github.com/user-attachments/assets/94f474c8-ce66-4232-abe1-dc8dd472f7a4)
