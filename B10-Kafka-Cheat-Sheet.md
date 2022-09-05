For Linux, you must use the ".sh" extension. If you are working on a Windows computer you will need to add the ".bat" extension. The commands below are run on Ubuntu computer. 

# Topic    
***
## Creating Topic     

```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-topics.sh --zookeeper 127.0.0.1:2181 --topic my_first_topic --create --partitions 3 --replication-factor 1
WARNING: Due to limitations in metric names, topics with a period ('.') or underscore ('_') could collide. To avoid issues it is best to use either, but not both.
Created topic my_first_topic.
```
## Listing Topics         
**Keyword** --list
```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-topics.sh --zookeeper 127.0.0.1:2181 --list
my_first_topic

```

## Describe Topic     

For the Leader, Replicas, and Isr is on broker 0.       
**Keyword** --describe
```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-topics.sh --zookeeper 127.0.0.1:2181 --topic my_first_topic --describe
Topic:my_first_topic	PartitionCount:3	ReplicationFactor:1	Configs:
	Topic: my_first_topic	Partition: 0	Leader: 0	Replicas: 0	Isr: 0
	Topic: my_first_topic	Partition: 1	Leader: 0	Replicas: 0	Isr: 0
	Topic: my_first_topic	Partition: 2	Leader: 0	Replicas: 0	Isr: 0

```

## Delete Topic (Does not work on Windows OS)        
**Keyword** --delete      
The delete.topic.enable is set to true by default.
```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-topics.sh  --zookeeper 127.0.0.1:2181 --topic my_first_topic --delete
Topic my_first_topic is marked for deletion.
Note: This will have no impact if delete.topic.enable is not set to true.

(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-topics.sh --zookeeper 127.0.0.1:2181 --list
(base) john@ubuntu:~/kafka_2.12-2.2.0$ 
```
## Use Console to populate Broker     

Use "ctrl+c" to exit the console.       

```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-console-producer.sh --broker-list 127.0.0.1:9092 --topic my_first_topic
>hello john
>kafka is awsome
>just another message
```

## Use Console to Consume Message in Broker    

The consumer will only see message that are sent to the producer after the consumer was created but not before.   

Terminal Window 1 (Producer) 
```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-console-producer.sh --broker-list 127.0.0.1:9092 --topic my_first_topic
>Hi how are your?
```

Terminal Window 2 (Consumer) 
```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-console-consumer.sh --bootstrap-server 127.0.0.1:9092 --topic my_first_topic
Hi how are your?
```

To read all message in the topic     
**Keyword** --from-beginning   
```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-console-consumer.sh --bootstrap-server 127.0.0.1:9092 --topic my_first_topic --from-beginning 
learning Kafka
some message that is acked
hi how are you ?
```
##  Use Console to Consume Message in Broker as Group  

The broker partitions are divided between different consumers.     

Terminal Window 1 (Producer) 
```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-console-producer.sh --broker-list 127.0.0.1:9092 --topic my_first_topic 
> message 1
> message 2
```

Terminal Window 2 (Consumer)  
**Keyword** --group my_first_application  
```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-console-consumer.sh --bootstrap-server 127.0.0.1:9092 --topic my_first_topic --group my_first_application 
message 1
```

Terminal Window 3 (Consumer)  
**Keyword** --group my_first_application  
```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-console-consumer.sh --bootstrap-server 127.0.0.1:9092 --topic my_first_topic --group my_first_application 
message 2
```
##  List Broker Groups    
see _Use Console to Consume Message in Broker as Group_  example above to setup broker groups     
 
```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-consumer-groups.sh --bootstrap-server 127.0.0.1:9092 --list
my_first_application

```

##  Describe Broker       
 
```
(base) john@ubuntu:~/kafka_2.12-2.2.0$ kafka-consumer-groups.sh --bootstrap-server 127.0.0.1:9092 --describe --group my_first_application

TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID                                     HOST            CLIENT-ID
my_first_topic  0          2               2               0               consumer-1-63ac245e-bbeb-4b7c-a991-c424377b0530 /127.0.0.1      consumer-1
my_first_topic  1          2               2               0               consumer-1-63ac245e-bbeb-4b7c-a991-c424377b0530 /127.0.0.1      consumer-1
my_first_topic  2          2               2               0               consumer-1-eaa6498b-40e8-4d4b-bfc9-e7e890c08145 /127.0.0.1      consumer-1
```