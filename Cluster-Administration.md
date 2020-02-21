You can use Trubka to enquire/manage different Kafka components within your cluster. For example you can list the brokers, topics, consumer groups, partitions, offsets etc and optionally ask for extra metadata for each entity. Using the administration commands is pretty straightforward as every command is accompanied by contextual `--help`. 

Here is the list of all the administration commands currently supported by Trubka:

### List Commands

* list topics
* list groups
* list group-offsets <group>
* list local-offsets <topic> <environment>
* list local-topics

### Describe Commands
* describe cluster
* describe group <group>
* describe broker <broker>
* describe topic <topic>

## Delete Commands
* delete topic <topic>
* delete group <group>
* delete local-offsets <environment> [<topic>]

## Create Commands
* create topic --number-of-partitions=NUMBER-OF-PARTITIONS --replication-factor=REPLICATION-FACTOR <topic>
