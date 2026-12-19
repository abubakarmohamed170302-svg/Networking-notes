# Networking Notes

This repository documents my networking learning, troubleshooting practice and hands-on cloud networking project from the CoderCo DevOps Academy.

The notes cover networking fundamentals, DNS, routing, subnetting, firewalls, troubleshooting and how networking is applied across DevOps technologies.

---

## Repository Contents

### 1. Networking Fundamentals

Introduction to how devices communicate, including:

- Local and wide area networks
- IP addresses
- MAC addresses
- Network devices
- Ports and protocols
- TCP and UDP
- OSI model
- TCP/IP model
- Client and server communication

[View Networking Fundamentals](./01-networking-fundamentals.md)

---

### 2. Domain Name System

Understanding how domain names are resolved, including:

- DNS purpose
- Domain names
- DNS resolution
- DNS record types
- Name servers
- Recursive lookups
- DNS caching
- `dig` and `nslookup`
- DNS troubleshooting

[View DNS Notes](./02-dns.md)

---

### 3. Routing

Understanding how network traffic moves between networks, including:

- Routers
- Routing tables
- Default gateways
- Packet forwarding
- Static and dynamic routing
- Route selection
- Traceroute
- Routing in cloud environments

[View Routing Notes](./03-routing.md)

---

### 4. Subnetting

Dividing networks into smaller address ranges, including:

- Network addresses
- Host addresses
- Subnet masks
- CIDR notation
- Broadcast addresses
- Private IP ranges
- Common subnet sizes
- Subnetting in cloud networks

[View Subnetting Notes](./04-subnetting.md)

---

### 5. Network Troubleshooting

A structured approach to investigating connectivity problems, including:

- Checking local configuration
- Testing connectivity
- Testing DNS
- Inspecting routes
- Checking ports
- Viewing listening services
- Firewall investigation
- Common network failures
- Troubleshooting commands

[View Network Troubleshooting](./05-network-troubleshooting.md)

---

### 6. Network Security and Firewalls

Protecting devices, services and network traffic, including:

- Network security principles
- Firewall rules
- Inbound and outbound traffic
- Allow and deny rules
- Common service ports
- Security groups
- Linux firewall tools
- Principle of least privilege

[View Network Security and Firewalls](./06-security-firewalls.md)

---

### 7. Real-World Networking

Applying networking concepts across DevOps systems, including:

- Web application request flow
- Linux networking
- Docker networking
- AWS networking
- Load balancers
- Kubernetes networking
- Service communication
- Real-world troubleshooting

[View Real-World Networking](./07-real-world-networking.md)

---

### 8. Protocols and Web Traffic

[View Protocols and Web Traffic](./08-protocols-and-web-traffic.md)

---

## Featured Project

### Domain, EC2 and DNS Project

A practical cloud networking project where I:

- Launched an Ubuntu EC2 instance
- Configured an AWS security group
- Connected to the server through SSH
- Installed and managed Nginx
- Configured a Cloudflare DNS record
- Connected a custom subdomain to the EC2 server
- Tested domain resolution
- Troubleshot browser and connectivity issues
- Documented the complete setup with screenshots

[View the Domain, EC2 and DNS Project](./projects/domain-ec2-dns/README.md)

---

## Project Architecture

```text
User enters subdomain
          |
          v
Cloudflare DNS
          |
          v
DNS A record
          |
          v
AWS EC2 public address
          |
          v
AWS security group
          |
          v
Nginx web server
          |
          v
Webpage returned to user
```

---

## Networking Troubleshooting Flow

```text
Identify the problem
        |
        v
Check local network settings
        |
        v
Test IP connectivity
        |
        v
Test DNS resolution
        |
        v
Inspect routing
        |
        v
Check ports and services
        |
        v
Check firewalls and security groups
        |
        v
Review logs and retest
```

---

## Core Networking Skills

| Category | Skills |
|---|---|
| Fundamentals | IP addresses, MAC addresses, ports and protocols |
| Models | OSI model and TCP/IP model |
| DNS | Resolution, records, caching and troubleshooting |
| Routing | Gateways, routing tables and packet paths |
| Subnetting | CIDR, network ranges and address planning |
| Security | Firewalls, rules, security groups and least privilege |
| Linux | `ip`, `ping`, `ss`, `curl`, `dig` and `traceroute` |
| Cloud | EC2 addressing, security groups and DNS configuration |
| Troubleshooting | Connectivity, resolution, routing and service checks |

---

## Common Networking Commands

| Command | Purpose |
|---|---|
| `ip addr` | Display network interfaces and IP addresses |
| `ip route` | Display the routing table |
| `ping` | Test IP connectivity |
| `traceroute` | Display the route to a destination |
| `dig` | Query DNS records |
| `nslookup` | Perform DNS lookups |
| `ss -tulpn` | Display listening ports and processes |
| `curl` | Test HTTP and HTTPS services |
| `hostname` | Display the system hostname |
| `hostname -I` | Display local IP addresses |
| `ssh` | Connect securely to a remote system |
| `nmap` | Scan hosts and ports where authorised |

---

## Example DNS Lookup

Query a domain’s address record:

```bash
dig example.com A
```

Perform a shorter query:

```bash
dig +short example.com
```

Check a specific DNS resolver:

```bash
dig @1.1.1.1 example.com
```

---

## Example Connectivity Investigation

```bash
ping -c 4 example.com
dig example.com
ip route
curl -I https://example.com
ss -tulpn
```

Each command checks a different layer:

```text
ping       = Basic IP reachability
dig        = DNS resolution
ip route   = Local routing
curl       = Application-level HTTP response
ss         = Local listening ports
```

---

## Why Networking Matters in DevOps

Networking connects every major part of modern infrastructure:

- Users and applications
- Servers and databases
- Containers and services
- Cloud resources
- Load balancers
- CI/CD systems
- Kubernetes clusters
- Monitoring platforms

Without networking knowledge, it is difficult to understand why an application cannot connect, why a domain does not resolve or why a deployed service is unreachable.

---

## Skills Developed

- Understanding network communication
- Identifying common protocols and ports
- Reading IP addresses and CIDR ranges
- Understanding DNS resolution
- Inspecting routing tables
- Troubleshooting connectivity
- Checking listening services
- Applying firewall principles
- Configuring AWS security groups
- Connecting to EC2 through SSH
- Hosting Nginx on an EC2 instance
- Connecting Cloudflare DNS to AWS
- Documenting cloud networking projects

---

## Author

**Abubakar Mohamed**

Aspiring DevOps Engineer currently completing the CoderCo DevOps Academy.

[Connect with me on LinkedIn](https://www.linkedin.com/in/abubakar-mohamed-3047a5211/)
