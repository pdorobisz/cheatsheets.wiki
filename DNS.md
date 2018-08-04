# DNS (Domain Name System)

Types of DNS servers:
* Recursive resolvers
* Root DNS servers
* Top-level DNS servers
* Authoritative DNS servers

## Recursive resolvers

Responds for requests from clients and tracks down DNS record. Usually provided by ISP, other examples: Google (8.8.8.8, 8.8.4.4), OpenDNS. It uses iterative or recursive types of queries to find domain's IP address by quering root and top-level servers. Uses cache to store query results for future use.