Hello,

For a server loading, i build a "simple" tool that uses gevent and websocket-client.

I have several gevent light-threads spawned to load a server (obviously i applied the gevent monkey patch first).
Each spawned co-routine (a client) has its own websocket.

A client sends a message and then waits for the the server response.

All the clients should be concurrent: **when a client is blocked on a receive, another client has to be scheduled by gevent**.
A send and a receive of the same client should be separated by activities of other clients.

What i observed is that the execution is frozen until a client received its response.

It looks like that websocket-client synchronous API is not patched by gevent.

Did i miss something ?

Thanks in advance.