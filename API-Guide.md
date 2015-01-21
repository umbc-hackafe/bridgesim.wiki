# Introduction

This page is a guide intended to make it easier to write client-side code using the server's API.

## The Client Library
### Introduction
The best way to use the API is through the Screen class, defined in [client.js](https://github.com/umbc-hackafe/bridgesim/blob/master/src/webgl/static/js/client.js), with the [ScreenClient wrapper](https://github.com/umbc-hackafe/bridgesim/blob/master/src/webgl/static/js/screenclient.js). ScreenClient takes one argument, a callback that will be executed only when the client is completely initialized and ready to use. Here's a simple example:

    var client = ScreenClient(function() {
        alert("Done initializing! Client ID: " + client.id);
    });

This will connect to the server, load the API schema and pull the sync data from the server, then run the callback to display the ID assigned by the server. If you check the browser's Javascript console, you can see the actual messages sent to and from the server.

### Layout
The Client library automatically caches all server-side objects exposed through the API and transparently proxies actions on them through to the server. They can be accessed directly as properties of the client. Global (or one-per-client) objects may be accessed like `client.$ClassName`, and an array of all instances of each non-global type may be accessed like `client.$_ALL_ClassName`. Here's an example:

    client.$ClientUpdater.requestUpdates("Entity", 30);
    var ships = client.$_ALL_Ship;
    for (var i in ships) {
        alert("Ship name: " + ships[i].name);
    }

In this example, we access the client-global [ClientUpdater](https://github.com/umbc-hackafe/bridgesim/blob/master/src/server/Client.py#L129) object and call one of its functions (the function itself is irrelevant to this example). We then access the array of all ship objects and display the name of each. Note how calling methods and accessing attributes is done just as with a normal object, even though they are actually being synchronized across the network.