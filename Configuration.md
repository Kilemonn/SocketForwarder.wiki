The environment variables that are available to the `SocketForwarder` are as below:

---

# Global Application Properties

## socketforwarder.ip_version

*If not provided the value ANY is used, which means the application will bind to either IPV4 or IPV6 depending on which is returned first in the address resolution result.*

This is used to configure the IP version that the host address is bound to. This is used as a hint to also select the value for `socketforwarder.host_address` if IPV4 is provided then `0.0.0.0` will be used by default as the `socketforwarder.host_address`, if IPV6 is provided then `::` is used by default as the `socketforwarder.host_address`.

---

## socketforwarder.host_address

*If not provided the value will depend on `socketforwarder.ip_version` but otherwise by default "0.0.0.0" is used.*

This will be the address that the application listening TCP and UDP sockets binds to. Its default value changes based on `socketforwarder.ip_version` but can be overridden directly with this property.

---

# Global TCP Properties

## socketforwarder.tcp.max_read_in_size

*If not provided this will default to **10240**.*

This will be the maximum read size for all TCP socket read operations.

---

# Global UDP Properties

## socketforwarder.udp.max_read_in_size

*If not provided this will default to **10240**.*

This will be the maximum read size for all UDP socket read operations.

---

# TCP and UDP Group Configuration

Group names are configured dynamically by the configured variable names. The structure of the group configuration much match the below pattern and only specific sub properties are available in each group. Any additional properties configured will be ignored.

The TCP group configuration pattern is:
- `socketforwarder.tcp.group.{group-name}`

The UDP group configuration pattern is:
- `socketforwarder.tcp.group.{group-name}`

# TCP and UDP Group Sub Properties

Within each TCP and UDP group the following properties are available:

## {tcp-or-udp-group-pattern}.sender.port

*This property must be set if you wish the group to be configured and available.*

This sets the port number used to connect to and send messages to a group as a sender.

Examples:
- `socketforwarder.tcp.group.my-tcp-group-1.sender.port=55555`
- `socketforwarder.udp.group.my-udp-group-1.sender.port=44444`

---

## {tcp-or-udp-group-pattern}.receiver.port

*This property must be set if you wish the group to be configured and available.*

This sets the port number used to connect to and receive messages from the group as a receiver socket.

Examples:
- `socketforwarder.tcp.group.my-tcp-group-1.receiver.port=11111`
- `socketforwarder.udp.group.my-udp-group-1.receiver.port=22222`

---

## {tcp-or-udp-group-pattern}.receiver.preconfig_addresses

*This property is optional. If not configured no preconfigured addresses will be setup during application start up.*

Specifies a comma separated list of "hostname:port," for the addresses that should be preconfigured and registered as receivers for this group on application start up.

Examples:
- `socketforwarder.tcp.group.my-tcp-group-1.receiver.port=localhost:65432,localhost:44321`
- `socketforwarder.udp.group.my-udp-group-1.receiver.port=localhost:54321,localhost:11234`

---

# Example Configuration

An example configuration is outlined below, it creates the following configuration:

- TCP group with name `tcp-group-1`, which listens for new senders on port `11111` and new receivers on port `11112`.
- TCP group with name `tcp-group-2`, which listens for new senders on port `11113` and new receivers on port `11114`.
- UDP group with name `udp-group-1`, which listens for new senders on port `22222` and new receivers on port `22223`.
- UDP group with name `udp-group-2`, which listens for new senders on port `22224` and new receivers on port `22225`.
- It also configures the internal sockets to bind to the `ipv6` interface.

E.g. Docker compose:

```
services:
  forwarder:
    image: kilemon/socket-forwarder:latest
    environment:
      - socketforwarder.tcp.group.tcp-group-1.sender.port=11111
      - socketforwarder.tcp.group.tcp-group-1.receiver.port=11112
      - socketforwarder.tcp.group.tcp-group-2.sender.port=11113
      - socketforwarder.tcp.group.tcp-group-2.receiver.port=11114
      - socketforwarder.udp.group.udp-group-1.sender.port=22222
      - socketforwarder.udp.group.udp-group-1.receiver.port=22223
      - socketforwarder.udp.group.udp-group-2.sender.port=22224
      - socketforwarder.udp.group.udp-group-2.receiver.port=22225
      - socketforwarder.ip_version=ipv6
```
