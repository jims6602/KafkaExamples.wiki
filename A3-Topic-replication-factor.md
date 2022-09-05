# Topic replication factor 

* Topics should have replication factor > 1 (usually between 2 and 3)
* This way if a broker is down, another broker can serve the data
* Example: Topic-A with 2 partitions and replication of 2 

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/KafkaExamples/topic_replication_factor.PNG"
alt="topic_replication_factor" 
height="300px"/>

# Concept of Leader for a Partition

* At any time only can be a leader for a given partition
* Only that leader can receive and serve data a partition
* The other brokers will synchronize the data
* There each partition has one leader and multiple ISR (in-sync replica)