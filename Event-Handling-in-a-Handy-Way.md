**This fork provide you a handy way to add event handlers as well as more events than the original repo!**
# How to bind an event handler #
Simply define a handler function and call Event.add_handler() with the event name and the handler function before you create an instance of the server.
Something like this:
```Python
def onConnect_handler(client, *args):
    print("App '{0}' is connected!".format(client.path))
---
Event.add_handler("onConnect", onConnect_handler)
agent = FlashServer() # Before you create an instance of the server
```
**Please note that, do not use this way to add event handlers together with the traditional way!**
# List of subscribable event #
## onConnect ## 
### Firing condition ###
When a client connect to the server
### Argument Passed  ###
* client: instance of the client connection
* *args: **TODO**

## onDisconnect ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection

## onPublish ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection
* stream: **TODO**

## onClose ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection
* stream: **TODO**

## onPlay ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection
* stream: **TODO**

## onStop ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection
* stream: **TODO**

## onCommand ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection
* cmd: command sent by client
* *args: **TODO**

## onStatus ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection
* info: **TODO**

## onResult ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection
* result: **TODO**

## onPublishData ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection
* stream: **TODO**
* message: **TODO**

## onPlayData ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection
* stream: **TODO**
* message: **TODO**

## onUnpublish ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection
* cmd: command sent by client

## onDelete ## 
### Firing condition ###

### Argument Passed  ###
* client: instance of the client connection
* cmd: command sent by client
