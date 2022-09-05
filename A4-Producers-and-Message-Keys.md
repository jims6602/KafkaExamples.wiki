# Producers and Message Keys  

* Producers write data to topics (which is made of partitions)
* Producers automatically know to which broker and partition to write to
* In case of Broker failures, Producers will automatically recover

* Producers can choose to receive acknowledgment of data writes:
- acks=0: Producer won't wait for an acknowledgment (possible data loss)
- acks=1: Producer will wait for leader acknowledgment (limited data loss)
- acks=all: Leader + replicas acknowledgment (no data loss) 

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/KafkaExamples/producers_and_message_keys.png"
alt="producers_and_message_keys" 
height="300px"/>
  