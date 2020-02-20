Trubka is a general purpose Kafka consumer. You can use it to consume plain text, protocol buffer or any arbitrary stream of bytes from Kafka.

By default, Trubka starts consuming from the latest offset of each topic and the offsets are maintained locally on the disk. So, there will be no consumer group for Trubka maintained by your Kafka cluster. 

###### Consuming Plain Text

The `consume plain` command can be used to consume plain text or any byte stream from Kafka. 

```bash
$> trubka consume plain TopicA --brokers localhost:9092
```

###### Consuming Protobuf
```bash
$> trubka consume proto TopicA MessageA \
--proto-root /protocol_buffers_dir --brokers localhost:9092
```



### Interactive mode

Trubka can also be executed in interactive mode using the `-i` flag. Interactive mode walks you though the steps of picking the topic and the proto message type (if applicable) from a list of existing topics, fetched from the server, and a list of protocol buffer messages, living in the  `--proto-root` directory (if applicable). If you have too many topics on the server, the list can be narrowed down using `--topic-filter` flag. 

For proto consumer, the message type could also be filtered using `—proto-filter` flag.

###### Proto Consumer
```bash
$> trubka consume proto --proto-root /protocol_buffers_dir --brokers localhost:9092 \ 
--topic-filter Notifications --proto-filter EmailSent -i
```

###### Plain Text Consumer
```bash
$> trubka consume plain --brokers localhost:9092 -i --topic-filter Notifications
```
**Note**

`--topic-filter` and `--proto-filter` flags are regular expressions.

### Searching Messages

You can optionally define a regular expression using the `-q` flag to filter the messages consumed from Kafka. It's simply a string match on the string representation of the de-serialised message content.
