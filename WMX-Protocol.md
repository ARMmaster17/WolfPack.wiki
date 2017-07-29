Wolf Message eXchange Protocol is the network and golang channel protocol for communication between processes and devices.

# Client Join (UDP)
Sent by client to server when joining pack.
`CLIENT JOIN $nodename`
- *$nodename* network name of node.

# Client Leave (UDP)
Sent by client to server when leaving pack.
`CLIENT LEAVE $nodename`
- *$nodename* network name of node.

# Client Banish (UDP)
Sent by server to banish a wolf from the pack.
`SERVER BANISH $nodename`
- *$nodename* network name of node.

# Pack List (Golang Channel)
Sent from WGui to MSX requesting list of all wolves in pack.
`LIST PACK`