**Trubka** Is a CLI tool which gives you everything you need to 
* Manage, query and troubleshoot your Kafka cluster.
* Consume [protocol buffer](https://developers.google.com/protocol-buffers/) and plain text messages from Kafka.
* Publish protocol buffer and plain text messages to Kafka.

If you need to play around with Trubka locally, you can download the [docker compose file](https://raw.githubusercontent.com/xitonix/trubka/master/docker-compose.yml) from the repo and spin up a single node Kafka cluster on your machine:

```bash
$> mkdir -p ~/local_kafka
$> cd ~/local_kafka
$> wget https://raw.githubusercontent.com/xitonix/trubka/master/docker-compose.yml
$> docker-compose up
```

## Installation

### macOS

```bash
$> brew tap xitonix/trubka
$> brew install trubka
```

### Build from source

Clone the repo locally and build trubka from source.  You can also use `Make` to compile the code.

### Pre built binaries

Download the pre-built binaries for the platform of your choice from the [releases](https://github.com/xitonix/trubka/releases) page.

## Usage

```bash
$> trubka [<flags>] <command> [<args> ...]

Flags:
      --help                     Show context-sensitive help (also try --help-long and --help-man).
      --color                    Enables colors in the standard output. To disable, use --no-color (Disabled by default on Windows).
  -v, --verbose ...              The verbosity level of Trubka.
  -b, --brokers=BROKERS          The comma separated list of Kafka brokers in server:port format.
      --kafka-version="2.4.0"    Kafka cluster version.
      --sasl-mechanism=none      SASL authentication mechanism.
  -U, --sasl-username=SASL-USERNAME
                                 SASL authentication username. Will be ignored if --sasl-mechanism is set to none.
  -P, --sasl-password=SASL-PASSWORD
                                 SASL authentication password. Will be ignored if --sasl-mechanism is set to none.
      --sasl-version=v1          SASL handshake version. Will be ignored if --sasl-mechanism is set to none.
      --tls                      Enables TLS (Unverified by default). Mutual authentication can also be enabled by providing client key and certificate.
      --ca-cert=CA-CERT          Trusted root certificates for verifying the server. If not set, Trubka will skip server certificate and domain verification.
      --client-cert=CLIENT-CERT  Client certification file to enable mutual TLS authentication. Client key must also be provided.
      --client-key=CLIENT-KEY    Client private key file to enable mutual TLS authentication. Client certificate must also be provided.

Commands:
  help [<command>...]
    Show help.

  version
    Prints the current version of Trubka.

  list topics [<flags>]
    Loads the existing topics from the server.

  list groups [<flags>]
    Loads the consumer groups from the server.

  list group-offsets [<flags>] <group>
    Lists a consumer group's offsets for all the topics within the group.

  list local-offsets [<flags>] <topic> <environment>
    Lists the locally stored offsets of the given topic and environment.

  list local-topics [<flags>]
    Lists the locally stored topics and the environments.

  describe group [<flags>] <group>
    Describes a consumer group.

  describe broker [<flags>] <broker>
    Describes a Kafka broker.

  describe topic [<flags>] <topic>
    Describes a Kafka topic.

  describe cluster [<flags>]
    Describes the Kafka cluster.

  delete topic [<flags>] <topic>
    Deletes a topic.

  delete group [<flags>] <group>
    Deletes a consumer group.

  delete local-offsets <environment> [<topic>]
    Deletes the local offsets from the given environment.

  consume proto --proto-root=PROTO-ROOT [<flags>] [<topic>] [<contract>]
    Starts consuming protobuf encoded events from the given Kafka topic.

  consume plain [<flags>] [<topic>]
    Starts consuming plain text or json events from the given Kafka topic.

  create topic --number-of-partitions=NUMBER-OF-PARTITIONS --replication-factor=REPLICATION-FACTOR [<flags>] <topic>
    Creates a new topic.

  create partitions --number-of-partitions=NUMBER-OF-PARTITIONS <topic>
    Increases the number of partitions of the given topic. If the topic has a key, the partition logic or ordering of the messages will be affected.

  produce plain [<flags>] <topic> [<content>]
    Publishes plain text messages to Kafka. The content can be arbitrary text, json, base64 or hex encoded strings.

  produce proto --proto-root=PROTO-ROOT [<flags>] <topic> <proto> [<content>]
    Publishes protobuf messages to Kafka.

  produce schema --proto-root=PROTO-ROOT [<flags>] <proto>
    Produces the JSON representation of the given proto message. The produced schema can be used to publish to Kafka.
```