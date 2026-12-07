# Small Office Network (Cisco Packet Tracer)

A small office network with two VLANs, inter-VLAN routing,
DNS and a web server.

![Topology](images/topology.png)

## Devices
- 1 Router (2911)
- 1 Switch (2960-24TT)
- 1 Server (DNS, HTTP)
- 1 Printer
- 4 PCs and 1 Laptop

## IP Plan
| VLAN | Name | Network | Gateway |
|------|------|---------|---------|
| 10 | Staff | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Servers-Printers | 192.168.20.0/24 | 192.168.20.1 |

| Device | IP address |
|--------|------------|
| Server | 192.168.20.10 |
| Printer | 192.168.20.20 |
| PCs and Laptop | Static, 192.168.10.201 - 205 |

DNS server for all clients: 192.168.20.10

## What I configured
- VLANs, access ports and a trunk port on the switch
- Router-on-a-stick (802.1Q sub-interfaces) for inter-VLAN routing
- Static IP addresses on the server, printer and clients
- DNS records on the server (office.local, printer.office.local)
- HTTP service on the server

## Tests
- ping from a client to the gateway, server, printer and office.local: 0% loss
- nslookup office.local returns 192.168.20.10
- The web browser opens office.local
- TTL 127 on replies from the server shows the traffic is routed
  between VLANs

![Ping test](images/ping-test.png)
![Ping test 2](images/ping-test-2.png)
![nslookup test](images/nslookup-test.png)
![Web test](images/web-test.png)

## Troubleshooting notes
- A cyan curved cable is a console cable and carries no network traffic.
  Use copper straight-through cables.
- The router CLI asked for the initial configuration dialog:
  answer "no" before typing commands.
- Commands were rejected in user mode (Router>): type "enable" first.
- "Host Name Unresolved": the client had no DNS server set.
- Printer ping timeout: the printer had no default gateway.

## Possible next steps
- DHCP with relay (ip helper-address)
- Port security and ACL

## Files
- `small-office.pkt`: open with Cisco Packet Tracer
- `configs/router.txt` and `configs/switch.txt`: device configuration

Note: passwords in the config files are for lab use only.
