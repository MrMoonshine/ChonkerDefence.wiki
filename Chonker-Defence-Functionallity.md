Welcome to the ChonkerDefence wiki!

# Code Baseline
Each struct that will be used like a "Class" has a constant naming scheme to keep a clean code.
Example:
```c
// Like a constructor
int myStructCreate(myStruct *stru,...);
// Like a Destructor
int myStructDestroy(myStruct *stru);
```
# Networking
This program doesn't use SDL-Net in order to enable IPv6 support.
## Server
The server will handle connections serially by using `poll()`. _(Currently it uses FD_SET)_
### Singleplayer
On singleplayer mode the game server is hosted on `::1`. It even runs the same code.