# Topic 
1. The topic is a particular stream of data
* Similar to the table in a database (without all the constraints)
* You can have as many topics as you want
* A topic is identified by its name
2. Topics are split into partitions
* Each partition is ordered 
* Each message within a partition gets an incremental id, called *offset*

# Example   

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/KafkaExamples/trucks_gps.PNG"
alt="trucks_gps" 
height="200px"/>  

* Say you have a fleet of trucks, each truck reports its GPS position to Kafka.

* You can have a topic trucks_gps that contains the position of all the trucks.

* Each truck will send a message to Kafka every 20 seconds, each message will contain the
truck ID and the truck position (latitude and longitude)

* We choose to create the topic with 10 partitions (arbitrary number)

# Partitions and offsets

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/KafkaExamples/partitions.PNG"
alt="partitions" 
height="200px"/>  

* Offset only have a meaning for a specific partition.

* Order is guaranteed only within a partition (not across partitions)

* Data is kept only for a limited time (default is one week)

* Once the data is written to a partition, it can't be changed (immutability)

* Data is assigned randomly to a partition unless a key is provided 

