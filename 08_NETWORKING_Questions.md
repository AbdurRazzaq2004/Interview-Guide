# NETWORKING Interview Questions & Answers - Junior DevOps Engineer
## (TCP/IP, DNS, Load Balancing, Firewalls, VPNs, HTTP/HTTPS)

---

## SECTION 1: NETWORKING FUNDAMENTALS

### Q1: Explain the OSI Model.
**Answer:**
```
Layer 7 — APPLICATION    (HTTP, HTTPS, DNS, FTP, SSH, SMTP)
Layer 6 — PRESENTATION   (SSL/TLS encryption, compression)
Layer 5 — SESSION         (Connection management)
Layer 4 — TRANSPORT       (TCP, UDP — port numbers)
Layer 3 — NETWORK         (IP, ICMP — routing, IP addresses)
Layer 2 — DATA LINK       (MAC addresses, Ethernet, switches)
Layer 1 — PHYSICAL        (Cables, signals, hubs)
```

**Mnemonic:** **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way (bottom to top)

**DevOps Focus:**
| Layer | What You Care About |
|-------|-------------------|
| 7 (Application) | HTTP status codes, API calls, DNS |
| 4 (Transport) | TCP/UDP, ports, load balancing |
| 3 (Network) | IP addresses, routing, VPC, subnets |
| 2 (Data Link) | MAC addresses (rarely) |

---

### Q2: What is TCP vs UDP?
**Answer:**

| Feature | TCP | UDP |
|---------|-----|-----|
| **Full Name** | Transmission Control Protocol | User Datagram Protocol |
| **Connection** | Connection-oriented (3-way handshake) | Connectionless |
| **Reliability** | Guaranteed delivery, ordering | No guarantee |
| **Speed** | Slower (overhead) | Faster (no overhead) |
| **Use Cases** | HTTP, SSH, FTP, database | DNS, video streaming, gaming |

**TCP 3-Way Handshake:**
```
Client              Server
  │                   │
  │── SYN ──────────▶│  "I want to connect"
  │                   │
  │◀───── SYN-ACK ───│  "OK, I acknowledge"
  │                   │
  │── ACK ──────────▶│  "Got it, we're connected"
  │                   │
  │═══ Data Flow ════│  Connection established!
```

---

### Q3: What is an IP address? Explain IPv4 vs IPv6.
**Answer:**

**IPv4:**
- 32-bit address: `192.168.1.100`
- ~4.3 billion addresses (running out!)
- Format: `A.B.C.D` (0-255 each)

**IPv6:**
- 128-bit address: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`
- Virtually unlimited addresses
- Not commonly asked in DevOps interviews

**IP Address Classes (IPv4):**
| Class | Range | Default Subnet | Use |
|-------|-------|--------------|-----|
| A | 1.0.0.0 – 126.255.255.255 | /8 | Large networks |
| B | 128.0.0.0 – 191.255.255.255 | /16 | Medium networks |
| C | 192.0.0.0 – 223.255.255.255 | /24 | Small networks |

**Private IP Ranges (RFC 1918):**
```
10.0.0.0     – 10.255.255.255    (10.0.0.0/8)     — Class A
172.16.0.0   – 172.31.255.255    (172.16.0.0/12)   — Class B
192.168.0.0  – 192.168.255.255   (192.168.0.0/16)  — Class C
```

---

### Q4: What is CIDR (Classless Inter-Domain Routing)?
**Answer:**
CIDR notation defines the size of a network using a prefix length.

```
10.0.0.0/8    → 16,777,216 IPs  (first 8 bits are network)
10.0.0.0/16   → 65,536 IPs     (first 16 bits are network)
10.0.0.0/24   → 256 IPs        (first 24 bits are network)
10.0.0.0/28   → 16 IPs         (first 28 bits are network)
10.0.0.0/32   → 1 IP           (single host)
0.0.0.0/0     → ALL IPs        (default route / any)
```

**Quick Calculation:**
- /24 = 256 IPs (2^8) — Most common for subnets
- /16 = 65,536 IPs (2^16) — Typical VPC
- /32 = 1 IP — Single host

**AWS VPC Example:**
```
VPC: 10.0.0.0/16 (65,536 IPs)
├── Public Subnet 1:  10.0.1.0/24 (256 IPs) — AZ-a
├── Public Subnet 2:  10.0.2.0/24 (256 IPs) — AZ-b
├── Private Subnet 1: 10.0.10.0/24 (256 IPs) — AZ-a
└── Private Subnet 2: 10.0.20.0/24 (256 IPs) — AZ-b
```

---

### Q5: What is DNS? How does it work?
**Answer:**
DNS (Domain Name System) translates domain names to IP addresses.

```
User types: www.google.com
         │
         ▼
┌──────────────────┐
│ Browser Cache     │  Has it cached? → Return IP
└────────┬─────────┘
         ▼
┌──────────────────┐
│ OS Cache          │  /etc/hosts or OS DNS cache?
└────────┬─────────┘
         ▼
┌──────────────────┐
│ Recursive Resolver│  ISP's DNS server (e.g., 8.8.8.8)
└────────┬─────────┘
         ▼
┌──────────────────┐
│ Root Server       │  "I know who manages .com"
│ (.)              │
└────────┬─────────┘
         ▼
┌──────────────────┐
│ TLD Server        │  "I know who manages google.com"
│ (.com)           │
└────────┬─────────┘
         ▼
┌──────────────────┐
│ Authoritative     │  "google.com = 142.250.80.46"
│ Name Server       │
└──────────────────┘
```

**DNS Record Types:**
| Record | Purpose | Example |
|--------|---------|---------|
| **A** | Map domain to IPv4 | `example.com → 93.184.216.34` |
| **AAAA** | Map domain to IPv6 | `example.com → 2606:2800:...` |
| **CNAME** | Alias to another domain | `www.example.com → example.com` |
| **MX** | Mail server | `example.com → mail.example.com` |
| **NS** | Nameserver | `example.com → ns1.example.com` |
| **TXT** | Text record (verification) | SPF, DKIM, domain verification |
| **PTR** | Reverse DNS (IP → domain) | `34.216.184.93 → example.com` |
| **SOA** | Start of Authority | Zone config, TTL |

```bash
# DNS Lookup Commands
dig example.com            # Full DNS query
dig example.com A          # Only A records
dig example.com MX         # Mail records
dig @8.8.8.8 example.com  # Use specific DNS server
nslookup example.com       # Simple lookup
host example.com           # Simple lookup
```

---

### Q6: What is the difference between HTTP and HTTPS?
**Answer:**

| Feature | HTTP | HTTPS |
|---------|------|-------|
| **Port** | 80 | 443 |
| **Encryption** | No | Yes (TLS/SSL) |
| **Security** | Insecure | Encrypted data |
| **Certificate** | Not needed | SSL/TLS certificate required |
| **URL** | `http://` | `https://` |
| **SEO** | Not preferred | Preferred by Google |

**How HTTPS/TLS Works:**
```
Client                    Server
  │── ClientHello ──────▶│  Supported cipher suites
  │◀── ServerHello ──────│  Chosen cipher, certificate
  │                       │
  │  Verify certificate   │
  │  (trusted CA?)        │
  │                       │
  │── Key Exchange ─────▶│  Generate session keys
  │◀── Key Exchange ──────│
  │                       │
  │══ Encrypted Data ════│  All data encrypted!
```

**Common HTTP Status Codes:**
| Code | Meaning | When |
|------|---------|------|
| 200 | OK | Success |
| 201 | Created | Resource created (POST) |
| 301 | Moved Permanently | URL redirect |
| 302 | Found (Temporary Redirect) | Temporary redirect |
| 400 | Bad Request | Client error |
| 401 | Unauthorized | Need authentication |
| 403 | Forbidden | Authenticated but no permission |
| 404 | Not Found | Resource doesn't exist |
| 500 | Internal Server Error | Server crashed |
| 502 | Bad Gateway | Backend server error |
| 503 | Service Unavailable | Server overloaded |
| 504 | Gateway Timeout | Backend didn't respond in time |

---

## SECTION 2: LOAD BALANCING

### Q7: What is Load Balancing? Explain the types.
**Answer:**
Load balancing distributes traffic across multiple servers for reliability and performance.

```
                    ┌──────────┐
                    │ Load     │
     Client ──────▶│ Balancer │
                    └────┬─────┘
                    ┌────┼────┐
                    ▼    ▼    ▼
                 ┌───┐┌───┐┌───┐
                 │S1 ││S2 ││S3 │
                 └───┘└───┘└───┘
```

**Load Balancing Algorithms:**
| Algorithm | Description |
|-----------|-------------|
| **Round Robin** | Each server in turn (1→2→3→1→2→3) |
| **Least Connections** | Send to server with fewest connections |
| **IP Hash** | Same client IP always goes to same server |
| **Weighted Round Robin** | Servers with higher weight get more traffic |
| **Least Response Time** | Send to fastest server |

**Layer 4 vs Layer 7:**
| Feature | Layer 4 (Transport) | Layer 7 (Application) |
|---------|---------------------|----------------------|
| **Based on** | IP + Port | URL, Headers, Cookies |
| **Speed** | Faster (less processing) | Slower (inspects content) |
| **Features** | Simple routing | Path/host routing, SSL termination |
| **AWS** | NLB | ALB |
| **Example** | Route TCP to backend | Route /api to API server |

---

## SECTION 3: FIREWALLS & SECURITY

### Q8: What is a Firewall? Types and how they work?
**Answer:**
A firewall controls network traffic based on rules.

**Types:**
| Type | Layer | Description |
|------|-------|-------------|
| **Packet Filter** | L3/L4 | Filter by IP, port, protocol |
| **Stateful** | L3/L4 | Tracks connection state |
| **Application (WAF)** | L7 | Inspects HTTP content |

**Linux Firewall (iptables/nftables):**
```bash
# iptables examples
iptables -L -n                              # List rules
iptables -A INPUT -p tcp --dport 80 -j ACCEPT    # Allow HTTP
iptables -A INPUT -p tcp --dport 22 -s 10.0.0.0/8 -j ACCEPT  # SSH from internal
iptables -A INPUT -j DROP                    # Drop everything else

# UFW (Ubuntu - simpler)
ufw enable
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow from 10.0.0.0/8 to any port 22
ufw deny 23/tcp
ufw status verbose

# firewalld (RHEL/CentOS)
firewall-cmd --add-service=http --permanent
firewall-cmd --add-port=8080/tcp --permanent
firewall-cmd --reload
firewall-cmd --list-all
```

---

### Q9: What is a VPN?
**Answer:**
VPN (Virtual Private Network) creates an encrypted tunnel between two networks or a user and a network.

**Types:**
- **Site-to-Site VPN** — Connect two networks (e.g., office ↔ AWS VPC)
- **Client VPN** — Individual user connects to private network
- **AWS VPN** — Connect on-premises to AWS VPC

```
Office Network ──── VPN Tunnel (encrypted) ──── AWS VPC
10.1.0.0/16                                    10.0.0.0/16
```

**AWS VPN Options:**
- **AWS Site-to-Site VPN** — Office ↔ VPC connection
- **AWS Client VPN** — Remote users ↔ VPC
- **AWS Direct Connect** — Dedicated physical connection (not VPN, but related)

---

### Q10: What is a Proxy vs Reverse Proxy?
**Answer:**

```
Forward Proxy:
Client → Proxy → Internet (Server)
(Hides client identity)

Reverse Proxy:
Client → Reverse Proxy → Backend Servers
(Hides server identity)
```

| Feature | Forward Proxy | Reverse Proxy |
|---------|--------------|---------------|
| **Protects** | Client | Server |
| **Use Case** | Content filtering, caching | Load balancing, SSL, security |
| **Example** | Squid, corporate proxy | Nginx, HAProxy, ALB |
| **Client knows?** | Yes (configured) | No (transparent) |

**Nginx as Reverse Proxy:**
```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://backend:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /api {
        proxy_pass http://api-server:3000;
    }
}
```

---

## SECTION 4: COMMON PORTS

### Q11: What are the common ports a DevOps engineer should know?
**Answer:**

| Port | Service | Protocol |
|------|---------|----------|
| 20/21 | FTP | TCP |
| 22 | SSH | TCP |
| 25 | SMTP (email) | TCP |
| 53 | DNS | TCP/UDP |
| 80 | HTTP | TCP |
| 443 | HTTPS | TCP |
| 3306 | MySQL | TCP |
| 5432 | PostgreSQL | TCP |
| 6379 | Redis | TCP |
| 8080 | HTTP Alternate | TCP |
| 8443 | HTTPS Alternate | TCP |
| 27017 | MongoDB | TCP |
| 9090 | Prometheus | TCP |
| 3000 | Grafana | TCP |
| 9200 | Elasticsearch | TCP |
| 5601 | Kibana | TCP |
| 2049 | NFS | TCP |
| 2379-2380 | etcd | TCP |
| 6443 | Kubernetes API | TCP |
| 10250 | Kubelet | TCP |
| 30000-32767 | K8s NodePort | TCP |

---

## SECTION 5: SCENARIO-BASED QUESTIONS

### Q12: A website is not loading. How do you troubleshoot?
**Answer:**
```bash
# Layer-by-layer troubleshooting:

# 1. DNS Resolution
dig example.com
nslookup example.com
# Does it resolve to correct IP?

# 2. Network Connectivity
ping <server-ip>
traceroute <server-ip>
# Can you reach the server?

# 3. Port Open?
nc -zv <server-ip> 80
nc -zv <server-ip> 443
curl -v https://example.com
# Is the port accepting connections?

# 4. Service Running?
ssh server
systemctl status nginx
# Is the web server running?

# 5. Firewall Rules
iptables -L -n
# or check Security Groups in AWS
# Is traffic being blocked?

# 6. Application Logs
tail -f /var/log/nginx/error.log
journalctl -u myapp -f
# Any application errors?

# 7. SSL/TLS Issues
openssl s_client -connect example.com:443
# Certificate expired? Wrong CN?

# 8. Load Balancer
# Check LB health checks — are targets healthy?
# Check LB access logs
```

### Q13: Explain the concept of Subnetting with an example.
**Answer:**
```
Given: 10.0.0.0/24 (256 IPs)

Split into 4 subnets (/26 each = 64 IPs):
Subnet 1: 10.0.0.0/26    (10.0.0.0   – 10.0.0.63)   — Web servers
Subnet 2: 10.0.0.64/26   (10.0.0.64  – 10.0.0.127)  — App servers
Subnet 3: 10.0.0.128/26  (10.0.0.128 – 10.0.0.191)  — Databases
Subnet 4: 10.0.0.192/26  (10.0.0.192 – 10.0.0.255)  — Management

Note: In AWS, 5 IPs per subnet are reserved:
- .0 = Network address
- .1 = VPC router
- .2 = DNS server
- .3 = Reserved for future
- .255 = Broadcast (networks don't support broadcast)
So a /24 in AWS has 251 usable IPs, not 256.
```

---

## QUICK REVISION CHEAT SHEET

| Concept | Key Point |
|---------|-----------|
| TCP | Reliable, ordered, connection-oriented |
| UDP | Fast, no guarantee, connectionless |
| DNS | Domain → IP resolution |
| CIDR | Network size notation (/24 = 256 IPs) |
| HTTP/HTTPS | Port 80/443, HTTPS = encrypted |
| Load Balancer | Distributes traffic across servers |
| L4 vs L7 LB | L4 = TCP/port, L7 = HTTP/URL routing |
| Firewall | Controls traffic by rules |
| VPN | Encrypted tunnel between networks |
| Reverse Proxy | Nginx/HAProxy in front of servers |
| Private IPs | 10.x, 172.16-31.x, 192.168.x |
| NAT | Translates private IP ↔ public IP |

---
