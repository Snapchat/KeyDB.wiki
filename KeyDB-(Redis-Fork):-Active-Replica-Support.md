KeyDB now has experimental support for active replicas (Also known as "Active Active").  This greatly simplifies failover scenarios as replicas no longer need to be promoted to active masters.  In addition, “Active Active” support can be used to distribute load in high write scenarios.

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

See our demo on YouTube:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=brMcs-yuwe8
" target="_blank"><img src="http://img.youtube.com/vi/brMcs-yuwe8/0.jpg" 
alt="Active Replication Tutorial Video Thumbnail" width="240" height="180" border="10" /></a>

## Limitations ##

KeyDB’s development model is predicated on user feedback.  Our intent is to release features as soon as it solves a problem, and then refine it in the future based upon how it is used.  With that in mind KeyDB’s Active Replica support has a few limitations:
1.	KeyDB is still limited to a single master meaning for full consistency only two active nodes are possible.  This early implementation is designed to support Active failover scenarios and eliminate the need to promote a replica to the active role.  The consistency model is limited to “last write wins”.
2.	Additionally, upon initial connection the node will follow the normal protocol of dropping its database and loading the master’s.  The same care must be taken as in traditional failover setups to avoid data loss.


Multiple master support and database merging are important items on our roadmap.  We hope to announce them in the near future.

## Technical Implementation ##

On boot each KeyDB instance will compute a dynamic UUID.  This UUID is not saved and exists only for the life of the process.  When a replica connects to its master it will inform the master of its UUID and the master will reply with its own.  The UUIDs are compared to inform the server if two clients are from the same KeyDB instance (IPs and ports are insufficient as there may be different processes on the same machine).  The UUIDs are used to prevent rebroadcasting changes to the master that sent them if it is also our replica.

A new configuration option is added to enable this mode, and when enabled also makes KeyDB writable even if it is a replica (by default this is disabled).  Except for extra logic to prevent infinitely bouncing queries between clients in a loop the replication code executes as it normally would.

The majority of Active Replica was implemented in [this change](https://github.com/JohnSully/KeyDB/commit/a7aa2b074049a130761bc0a98d47130b6a0ff817)