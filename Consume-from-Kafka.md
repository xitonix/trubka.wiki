Trubka is a general purpose Kafka consumer which can be used to consume plain text, protocol buffer or any arbitrary stream of bytes from Kafka.


## Consuming Plain Text

`consume plain` command can be used to consume plain text or any byte stream from Kafka regardless of the serialisation algorithm of the content.

```bash
$> trubka consume plain <topic name> --brokers <broker:port>
```

## Consuming Protobuf

`consume proto` command on the other hand is super opinionated about the bytes it consumes. It only accepts the probuf bytes of a specific proto contract to come through. In order to consume protocol buffer events from Kafka you need to tell Trubka:
* Where your protocol buffer files (*.proto) live (`--proto-root` flag).
* What topic you want to consume from (the first argument of the command).
* And what contract it needs to use to deserialise the bytes into.

```bash
$> trubka consume proto <topic name> <contract> --proto-root <dir> --brokers <broker:port>
```

Keep in mind that you need the specify **the fully qualified name of the contract**. For example, if you have a protocol buffer message called `EventHappened` which lives in the `contracts` package and gets published to a topic named `Events` on your local machine, you must use the following command to start consuming:

```bash
$> trubka consume proto Events contracts.EventHappened \
--proto-root /some_dir_on_your_disk --brokers localhost:9092
```
If the topic name is exactly the same as the fully qualified name of your schema (`contracts.EventHappened` in the above example), `<contract>` argument can be dropped. So you can run the command as:
 
```bash
$> trubka consume proto contracts.EventHappened \
--proto-root /some_dir_on_your_disk --brokers localhost:9092
```

## Common Consuming Tips

#### Searching Messages

You can optionally define a regular expression using the `--search-query`(`-q`) flag to filter the messages consumed from Kafka. It's simply a string match on the string representation of the de-serialised message content (if applicable). If mixed with the `--reverse` flag, the messages which match the search query will be filtered out.

#### Offset Storage

Trubka stores the offsets locally on the disk. So, there will be no consumer group for Trubka maintained by your Kafka cluster which makes it safe to test and troubleshoot production environments without polluting the internal `__consumer_offsets` topic.

Speaking of production, most likely we all work in companies with different environments (local, staging, production etc). In order to make it easier to use Trubka in such an environment, the consumers store the offsets under the `--environment` (default `local`) directory on the disk. You can see where on the disk the offsets are being stored by running the `list local-topics -v` sub command. 

#### Offset Management

By default Trubka starts consuming from the latest offset of the specified topic(s). You can explicitly ask Trubka to start consuming from a specific offset using the `--from` flag. The `from` value can be set to:
* `local`: The latest offset stored locally for each partition within the topic.
* `newest` (default): Starts consuming from the end of the stream.
* `oldest`: Starts consuming from the beginning of the stream.
* timestamp: Starts consuming from the most recent available offset at the given time.
* A comma separated list of explicit `partition:offset` pairs.

###### Examples

* `0:10,1:20`: Only consume from offset 10 of partition 0 and offset 20 of partition 1. No other partitions will be consumed.
* `0:10,1:20,:0`: Consume from offset 10 of partition 0, offset 20 of partition 1, and the `oldest` offsets of the rest.
* `0:10,1:20,:`: Consume from offset 10 of partition 0, offset 20 of partition 1, and the `newest` offsets of the rest.
* `0:10,1:20,:`: Consume from offset 10 of partition 0, offset 20 of partition 1, and the `newest` offsets of the rest.
* `22-02-2020T08:15:00`: Starts consuming from the most recent available offset on Feb 22nd 2020 at 08:15:00 AM


#### Output Redirection

Trubka writes the consumed bytes into your terminal's buffer (`stdout`) by default. If you need to store the bytes into a file you can either redirect the output (`>` | `>>`) or use the consume command's `--output-dir` flag to specify the directory in which a single file per topic will be created to store the stream content.

#### Output formats and encodings

Both proto and plain text consumers are capable of formatting/encoding the Kafka event bytes before writing them to the output. You can change the format/encoder using the `--format` (`-F`) flag. For the proto consumer command, the default is `json-indent` and for the plain consumer it is `plain`. The other available encoders are `hex` and `base64`. For proto consumer, `json` is also a valid option which will instruct Trubka to spit out unformatted json string to the output.

You can also ask the plain consumer to automatically decode the input bytes from `hex` or `base64` into plain text using `--decode-from` (`-D`) flag. The default value is `plain` which tells Trubka not to touch the input bytes of the events. 

#### Interactive mode

Trubka can also be executed in interactive mode using the `-i` flag. Interactive mode walks you though the steps of picking the topic and the proto message type (for `consume proto` command) from a list of existing topics fetched from the server, and a list of protocol buffer messages, living in the  `--proto-root` directory (for `consume proto` command). 

In case you have too many topics on the server, or the list of protocol buffer contracts is too long, you can filter them out using `--topic-filter` or `--proto-filter` flag respectively. Both flags are regular expressions.


###### Interactive Proto Consumer Example

```bash
$> trubka consume proto --proto-root <dir> --brokers <broker:port> \ 
--topic-filter Event --proto-filter Happened -i
```

###### Interactive Plain Text Consumer Example
```bash
$> trubka consume plain --brokers <broker:port> --topic-filter Notifications -i
```

The main advantage of the interactive mode is the ability of consuming from multiple topics at the same time. You can also explicitly define for each topic, which offset you want to start to consume from. If you need to specify offsets, you need to run Trubka in `--interactive-with-offset` (`-I`) mode, instead of `--interactive` (`-i`).

