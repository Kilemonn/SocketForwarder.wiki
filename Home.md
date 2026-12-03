The `SocketForwarder` is an application that allows you to group together incoming socket connections and forward messages between the sockets within the same group.

## What is the SocketForwarder?

The `SocketForwarder` is an application where multiple separate TCP/UDP socket groups are configured.
When connections are made to the configured listening sockets the socket is registered as either a sender or receiver based on the port number that it connected to.

### Sender Sockets

Sender sockets are able to send their socket data into the forwarder and this content will be forwarded to all registered receiver sockets within the same group.

### Receiver Sockets

Receiver sockets are able to continuously read content being forwarded from senders in their group. Any messages sent by a receiver socket will not be read and will be ignored by the `SocketForwarder`.

## Group Types

Because of the difference in TCP and UDP protocols the way that sockets register slightly differs.

### UDP Group

#### UDP Receiver

A UDP receiver socket that wishes to register to a group, should send any message (of length greater than 1) to the receiver port. The `SocketForwarder` will automatically forward message back to the address that the message was received from. So you should continue to read from the same UDP socket that sends the initial registration message.

#### UDP Sender

A UDP sender is able to send any message to the configured sender socket, there is no registration or setup required for a UDP sender socket.

### TCP Group

#### TCP Receiver

A TCP receiver socket only needs to connect to the configured receiver port, no message needs to be sent. Once the TCP connection is accepted and established messages will be forwarded to the connected TCP socket.

#### TCP Sender

A TCP sender socket only needs to connect to the configured sender port and begin sending messages. There is not registration step requirerd for a TCP sender socket.

## Pre-registering addresses

Pre-registering addresses allows you to configure receiver address for any group at configuration time. These addresses will be resolved at startup and added to their configured receiver groups.

### TCP

TCP addresses specified in the [[receiver.preconfig_addresses|Configuration#{tcp-or-udp-group-pattern}.receiver.preconfig_addresses]] 
property will be resolved at startup time and the `SocketForwarder` will attempt to connect to them. Addresses that are resolved and connected to will be placed into the receiver group for the configured group. Any address that is unresolvable or unreachable will not be added to the preconfigured address list and will not receive any data. A log message will be written in this case so you can see which addresses failed to be resolved/reached and why.
Addresses are only resolved and attempted to be connected to once on startup and are not re-attempted during execution.

### UDP

UDP addresses specified in the [[receiver.preconfig_addresses|Configuration#{tcp-or-udp-group-pattern}.receiver.preconfig_addresses]] property will be resolved at startup time and added to the receiver group. Since UDP is connectionless data will continually be forwarded to the resolved address for the duration of the `SocketForwarder` execution. Addresses are only resolved once on start up and are not re-resolved during execution.
