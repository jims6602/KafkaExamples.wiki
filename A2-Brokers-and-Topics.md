## Brokers and Topics

* A Kafka cluster is composed of multiple brokers (servers)
* Each broker is identified with its ID (integer)
* Each broker contains certain topic partitions
* After connecting to any broker (called a bootstrap broker), you will be connected to the entire cluster.
* A good number to get started is 3 brokers, but some clusters have over 100 brokers
* In these examples we choose to number brokers starting at 100

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/KafkaExamples/brokers.png"
alt="brokers" 
height="200px"/>

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/KafkaExamples/brokers_and_topics.PNG"
alt="brokers_and_topics" 
height="300px"/>