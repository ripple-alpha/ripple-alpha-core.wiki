# System Requirements
## Minimum Specifications

A ripple-alpha-core server should run comfortably on commodity hardware, to make it inexpensive to participate in the network. At present, Ripple Alpha recommends the following minimum requirements: 

Usecase: 
  * List XLA in Your Exchange
  * Tracking Server
  * Wallet Service

1. Operating System: 
  * Production: Ubuntu (18.04)
  * Development: Most Linux distributions
2. CPU: 2+ cores
3. Disk: Minimum 50GB for the database partition. SSD strongly recommended (minimum 1000 IOPS, more is better)
4. RAM: 8GB+

Amazon EC2's m5ad.large VM size may be appropriate depending on your workload. A fast network connection is preferable. Any increase in a server's client-handling load increases resources needs.

## Recommended Specifications

For best performance in enterprise production environments, Ripple recommends running rippled with the following characteristics:

Usecase: 
  * Validator Server
  * Need to connect Real-time ledger.

1. Operating System: Ubuntu 18.04
2. CPU: 3+ GHz processor with quad-core processor
3. Disk: SSD (7000+ writes/second, 10,000+ reads/second)
4. RAM:
  * For testing: 8GB+
  * For production: 32GB
5. Network: Enterprise data center network with a gigabit network interface on the host
