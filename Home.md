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