# Design Fundamentals 
* Foundational System Design Knowledge. 
* Key Characteristics of Systems. 
* Key Components. 
* Existing Tech to build the System. 

# Client-Server Model
* **Client** Request Data or service from the Server
* **Server** provides or processes requests from clients.
* **IP Address** is the address of each machine connected to the public internet.
  * IPv4 consists of 4 numbers between 0 to 255 (4 byte/32-bit number) and Ipv6 consists of 8 numbers between 0 to FFFF (16 byte/128-bit number). 
  * Localhost: 127.0.0.1
  * 192.168.x.y for private network
* **Ports** allow multiple entities to listen on the same machine without colliding. 
  * 2^16 Ports (0-65535) ports are available for an IP Address
  * Usually 0-1023 are reserved for system ports.
  * 22: Secure Shell, 53: DNS lookup, 80: HTTP. 443: HTTPS
* **Domain Name System** handles entities and protocols involved in the translation from domain names to IP Addresses.  

# Network Protocols
* **Internet Protocol** outlines almost all communication over the internet. Other protocols like TCP, UDP, and HTTP are built on top of IP. 
* **Transmission Control Protocol** allows reliable data delivery over a public network by creating a connection through a handshake and streaming data through an open connection. Used FTP, SMTP, HTTP, etc.  
* **User Datagram Protocol** allows the lightweight connectionless transfer of packets. Used in TFTP, SNMP, DNS, etc.  
* **Hyper Test Transfer Protocol** is implemented on top of TCP/IP for a request-response communication.   
  * Request Schema 
    `host:
     port: 88, 443
     method: GET, PUT, POST, DELETE, HEAD, CONNECT, OPTIONS, TRACE, PATCH
     headers: pair lists "Content-Type" => "application/json"
     body: sequence of bytes.`
  * Response Schema
    `status code: 200, 301, 302, 401, 403, 404, 500, 502
     headers: pair lists "Content-Length" => 1024
     body: sequence of bytes`
* **IP Packet** is the carrier of data over the network with a header (IP/TCP/HTTP) and a payload 

# Storage
  * **Databases**
  * **Disk** Persistent Hard Disk Drive and Solid State Drive
  * **Memory** Non-Persistent Random Access Memory

# Latency and Throughput
* **Latency** is the time it takes for a certain operation to complete in a system.
  * Reading, Transfer, Round Trip from Network, RAM, SSD, HDD, etc.
* **Thouughput** is a number of operations that a system can handle in a unit of time. For example requests per second. 

# Availability
* **Nines** is a measure of system/service being up at any point in time. Typically 5 Nines (less than 5.3 Mins in a year) is considered the gold standard and highly available. 
* **Redundancy** is a process of replicating a system/service to make it more reliable. 
* **Service Level Agreement / Service Level Objective** Bunch of SLOs constitute an SLA and guarantees availability among other things.  

# Caching
* **Cache** is storage for faster retrieval of data and is generally used to avoid network/processing time. 
  * Cache becomes **stale** when not in sync with the source of truth or updated systems.
  * Cache **Hit** is when requested data is found. 
  * Cache **Miss** is when requested data is not found. 
* **Cache Eviction Policy** determines how data is removed from the cache. Examples: Least Recently User, First in First Out, Least Frequently Used, etc. 
* **Content Delivery Network** is a service that acts as a cache for servers across the world to decrease the latency of service in specific regions. 

# Proxies
* **Forward Proxies** acts on behalf of clients and sits between a client and server to mask client information.      
* **Reverse Proxies** acts on behalf of servers and sits between a client and server for filtering, logging, caching, load balancing, etc. 
* **Nginx "Engine X"** is a very popular webserver that's often used as a reverse proxy and load balancer. 

# Load Balancers
* **Load Balancers** is a type of reverse proxy that distributes traffic across servers. 
* **Server Selection Strategy** defines a strategy for the distribution of traffic. 
  * Round Robbin
  * Weighted Round Robbin
  * Random Selection
  * IP Based
  * Path or Service Based
* **Hot Spot** when some servers receive a lot more traffic than others. 

# Hashing
* **Consistent Hashing** minimizes the number of keys that need to be remapped when a hash table gets resized. 
* **Rendezvous Hashing** is the highest random weight that uses ranks/weights to allow minimal redistribution of mappings. 
* **Secure Hash Algorithms** are a collection of standard cryptographic hash functions used in the industry. 

# Databases
* **Relational Database**  is a type of structured database in which data is stored in a schema/format and often supports SQL. 
* ** Non-Relational Database** is free of tabular structure and often referred to as NoSQL databases. 
* **Structured Query Language** is a querying language used for relational databases. There are many derivatives of this language. And any database that supports SQL is called an SQL database vs a NoSQL database. 
* **ACID Transaction**
  * Atomicity: There is no intermediate state, either all or none. 
  * Consistency: A transaction will not bring a database into an invalid state after commit or rollback. 
  * Isolation: Concurrent execution has the same effect as sequential execution.
  * Durability: all committed transactions are persistent.   
* **Database Index** is an auxiliary data structure that allows the database to perform certain quires much faster. Often used to increase read times with a slight hit on write times. 
* **Eventual Consistency** A consistency model where reads might return a view of a stale state that guarantees a final state within a period of time.
* **Key-Value Store** is a flexible NoSQL database that's often used for caching and Dynamic configuration. 
  * [etcd](https://etcd.io/) Consistent and highly available often used in leader election. 
  * [Redis](https://redis.io/) is an in-memory store for faster access, often used in implementing rate limiting. 
  * [ZooKeeper](https://zookeeper.apache.org/) is a strongly consistent highly available key-value store. 

# Storage Paradigms 
* **Blob Storage** Widely used kind of storage and data is stored and retrieved as blobs (large unstructured data). Examples [GCS](https://cloud.google.com/storage) and [S3](https://aws.amazon.com/s3/).
* **Time Series DataBase** is a special kind of database optimized for storing, monitoring, and analyzing time-indexed data. Examples [InfluxDB](https://www.influxdata.com/), [Prometheus](https://prometheus.io/), and Graphite.
* **Graph Database** have data points with explicit relationships that take advantage of the underlying graph structure. Example: [Neo4j](https://neo4j.com/) with Cypher as Graph Query Language is simple compared to complicated SQL queries to achieve the same results.  
* **Spatial Database** is optimized for storing and querying spatial data like locations on the map. They rely on spatial indexes like quadtrees to quickly perform spatial queries O(n) = log 4 (N). 
* **Replication** is the act of duplicating the data from one database server to another and can be done synchronously and asynchronously. 
* **Sharding** or **Data Partitioning** is an act of splitting a database into multiple shards to reduce latency and increase throughput. Splitting can be done based on many factors. 

# Security
* **Man in the Middle** attack is when the attacker intercepts a line of communication that is thought to be private between two parties. 
* **Encryption**
  * Symmetric Encryption is when a single key is used to both encrypt and decrypt the data and usually is part of Advanced Encryption Standards(AES).
  * Asymmetric Encryption, also known as public-key encryption relies on a public and a private key to encrypt and decrypt the data. 
* HTTPS (Secure) is an extension of HTTP that's used for secure communication, usually uses TLS and SSL Certificate for the purpose.  
  * Transport Layer Security is a security protocol over which HTTP runs in order to achieve secure communication online. Built on top of TCP. 
  * A digital certificate granted to a server by a certificate authority to confirm the server's authority and exchanged to establish a session through a TLS handshake.  
* TLS Handshake
  * Step 1: Client Request
  * Step 2: Server Response + SSL Certificate + Public Key
  * Step 3: Client Verifies SLL Certificate from Certificate Agency 
  * Step 4: Clint Responds with Premaster secret
  * Step 5: Both client and Server use Request + Response + premaster secret to generate symmetric encryption session keys for communication. 
  
# Special Concepts
* **Configuration** is a set of parameters that are required by the system that can be edited outside of code. 
* **Polling** is an act of fetching a piece of data usually at regular time intervals.
* **Streaming** is an act of continuous feed of information between two machines through an open connection. 
* **Logging** is an act of collecting useful information about events in the system.
* **Monitoring** is a process of providing visibility to key metrics that helps in understanding the health of the system. 
* **Alerts** is a process where the concerned person gets notified when something of interest happens on the system. 
* **Leader Election** The process by which nodes in a cluster elect a leader for the primary operation without duplication. All the nodes know who the leader is and can elect a new one if the leader dies. Examples [etcd](https://etcd.io/) and [ZooKeeper](https://zookeeper.apache.org/). 
  * Algorithms that have multiple entities to agree on a single value. Popular ones are Paxos and Raft. 
* **Peer to Peer Networks** are a collection of machines (peers) that divide a workload between themselves to complete it faster than would have otherwise taken longer using gossip/distributed hashing table protocol. 
* **Rate Limiting** Is the act of limiting the number of requests sent to or from the system. 
  * DoS is a Denial of Service Attack that spams the server with requests that can bring down the system.
  * DDoS is short for Distributed DoS where flooding comes from different sources. 
  * [Redis](https://redis.io/) is an in-memory key-value store that is often used for rate limiting.  


  









 





 






  

 