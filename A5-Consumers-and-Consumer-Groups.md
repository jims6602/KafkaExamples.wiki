# Consumers and Consumer Groups    

## Consumers     

* Consumers read data from a topic (identified by name)     

* Consumers know which broker to read from 

* In case of broker failures, consumers know how to recover  

* Data is read in order _**within each partition**_   
  
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/KafkaExamples/consumers.png" 
alt="consumers" 
height="200px"/> 

## Consumer Groups     

* Consumers read data in the consumer group   

* Each consumer within a group reads from exclusive partitions  

* If you have more consumers that partitions, some consumers will be inactive 

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/KafkaExamples/cosumer_groups_2.png" 
alt="consumer_groups" 
height="200px"/>      

* Note: Consumers will automatically use a **Group Coordinator** and a **Consumer Coordinator** to assign consumers to a partition. 

## What if too many consumers?    

* If you have more consumers that partitions, some consumer will be inactive 

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/KafkaExamples/to_many_cosumers.PNG" 
alt="to_many_cosumers" 
height="200px"/>  



