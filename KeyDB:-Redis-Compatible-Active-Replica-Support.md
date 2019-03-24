KeyDB now has experimental support for active replicas.  This greatly simplifies active failover scenarios as replicas no longer need to be promoted to active masters.  In addition, “Active Active” support can be used to distribute load in high write scenarios.

## How it Works ##

By default, KeyDB acts as Redis does and only allows one-way communication from the master to the replica.  A new configuration option “active-replica” has been added and when set to true also implies “replica-read-only no”.  Under this mode KeyDB will accept replicas even if its connection to the master is severed.  It will also allow circular connections where two nodes are the master of each other.

## Steps to Enable ##

The following steps assume two servers, A and B.

1. Both servers must have "active-replica yes" in their respective configuration files
2. On server B execute the command "replicaof [A address] [A port]"
    Server B will drop its database and load server A's dataset
3. On server A execute the command "replicaof [B address] [B port]"
    Server A will drop its database and load server B's dataset (including the data it just transferred in the prior step)
4. Both servers will now propagate writes to each other.  You can test this by writing to a key on Server A and ensuring it is visible on B and vice versa.

## Limitations ##

KeyDB’s development model is predicated on user feedback.  Our intent is to release features as soon as it solves a customer problem, and refine it in the future based upon how it is used.  With that in mind KeyDB’s Active Replica support has a few limitations:
1.	KeyDB is still limited to a single master meaning for full consistency only two active nodes are possible.  This early implementation is designed to support Active failover scenarios and eliminate the need to promote a replica to the active role.  The consistency model is limited to “last write wins”.
2.	Additionally, upon initial connection the node will follow the normal protocol of dropping its database and loading the master’s.  The same care must be taken as in traditional failover setups to avoid data loss.


Multiple master support and database merging are important items on our roadmap.  We hope to announce them in the near future.
