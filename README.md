# Packet Tracer Lab: DHCP, DNS and HTTP on a Single Server

A short hands-on lab in Cisco Packet Tracer that sets up three core system administrator services on one server: automatic IP addressing (DHCP), name resolution (DNS), and a web server (HTTP). A PC then gets its address automatically and opens an internal website by name.

**Estimated time:** 5 to 10 minutes
**Tool:** Cisco Packet Tracer

## Skills demonstrated

- Planning a simple IP address scheme
- Assigning a static IP address to a server
- Configuring a DHCP pool
- Creating a DNS A record
- Hosting and editing a web page with the HTTP service
- Verifying connectivity with `ipconfig /all` and a web browser

## Topology

```
PC0 ----- Switch ----- Server
```

| Device | Model | Role |
|---|---|---|
| Switch | 2960 | Connects the PC and server |
| Server | Server-PT | DHCP, DNS and HTTP |
| PC0 | PC-PT | Client |

Both devices connect to the switch with copper straight-through cables.


 ![Topology](screenshots/topology.png)

## Address plan

| Item | Value |
|---|---|
| Network | 192.168.10.0/24 |
| Server (static) | 192.168.10.10 |
| DHCP pool start | 192.168.10.100 |
| Subnet mask | 255.255.255.0 |
| DNS server | 192.168.10.10 |
| Website name | web.office.local |

The low addresses are left free for devices that need fixed settings, and the DHCP pool starts at `.100`.

## Steps

### 1. Build the network
1. Place one 2960 switch, one PC and one server.
2. Connect the PC and the server to the switch with straight-through cables.

### 2. Configure the server
1. Go to **Desktop, IP Configuration, Static** and enter:
   - IP address: `192.168.10.10`
   - Subnet mask: `255.255.255.0`
   - DNS server: `192.168.10.10`
2. Go to **Services, DHCP**, turn the service **On**, and enter:
   - Start IP address: `192.168.10.100`
   - Subnet mask: `255.255.255.0`
   - DNS server: `192.168.10.10`
   - Click **Save**.
3. Go to **Services, DNS**, turn the service **On**, and add an A record:
   - Name: `web.office.local`
   - Address: `192.168.10.10`
   - Click **Add**.
4. Go to **Services, HTTP**, make sure the service is **On**, edit `index.html` to say "Welcome to the intranet," and click **Save**.

### 3. Configure the PC
1. Go to **Desktop, IP Configuration** and select **DHCP**.
2. Wait a few seconds for an address to appear.

### 4. Test
1. On the PC, open **Command Prompt** and run:
   ```
   ipconfig /all
   ```
2. On the PC, open **Web Browser** and go to `web.office.local`.

## Expected results

- The PC receives an address in the `192.168.10.x` range, starting at `192.168.10.100`.
- The PC's DNS server is `192.168.10.10`.
- The browser loads the "Welcome to the intranet" page when you enter `web.office.local`.


![Result](screenshots/web-page.png) 

## How it works

1. The PC sends a DHCP request, and the server answers with an address, a mask and a DNS server.
2. The PC asks the DNS server to resolve `web.office.local`, and the server returns `192.168.10.10`.
3. The browser requests the page from that address, and the HTTP service sends it back.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| "DHCP request failed" | DHCP service is off, or the pool was never saved | Turn on DHCP on the server and click Save |
| "Host name unresolved" | DNS service is off, the A record was not added, or the PC has no DNS server | Turn on DNS, add the record, and check the PC's DNS setting |
| Page does not load, but ping works | HTTP service is off, or the page was not saved | Turn on HTTP and click Save |
| No link lights | Wrong cable type | Use straight-through cables through a switch |

## What I learned

- A DHCP pool gives clients their address, mask and DNS server together.
- A DNS record only works once it is added, and it points a name at an address.
- Most "name not found" errors come from the PC's DNS setting or a missing record, not from the web server.
- Checking `ipconfig /all` first saves time when troubleshooting.

## Ideas to extend this lab

- Add a second website name, such as `files.office.local`.
- Add a router and a second network, then set up a DHCP relay.
- Split the network into VLANs.
- Add an access list that limits which devices can reach the server.

## Repository contents

```
.
├── README.md
├── packet-tracer-dhcp-dns-http-lab.pkt
└── screenshots/
    ├── topology.png
    └── web-page.png
```

## Requirements

- Cisco Packet Tracer (free through Cisco Networking Academy)
