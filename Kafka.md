# Motivation  
Decoupling: They help decouple systems — the sender doesn’t need to know about the receiver.  Isn't database sufficient? It's a separate use case. consider a food delivery app. The order has been picked up by a delivery partner, so we need the GPS coordinates streamed to show live updates. However, when the food has been delivered, the consumer may just save the begin and end timings to a database for audit purposes (and need not save the entire lit of GPS coordinates between the restaurant and home addresses.

<html>
<body>
<!--StartFragment--><p data-start="0" data-end="171" class="">Kafka and JMS (Java Message Service) are similar <strong data-start="66" data-end="80">in concept</strong>, but quite different in <strong data-start="105" data-end="133">implementation and usage</strong>. Here's a quick breakdown to clarify:</p>
<hr data-start="173" data-end="176" class="">
<h3 data-start="178" data-end="221" class="">✅ <strong data-start="184" data-end="221">Similarities (Conceptual overlap)</strong></h3>
<ul data-start="223" data-end="674">
<li data-start="223" data-end="351" class="">
<p data-start="225" data-end="351" class=""><strong data-start="225" data-end="246">Messaging Systems</strong>: Both Kafka and JMS are used for sending messages between producers and consumers, often asynchronously.</p>
</li>
<li data-start="352" data-end="450" class="">
<p data-start="354" data-end="450" class=""><strong data-start="354" data-end="368">Decoupling</strong>: They help decouple systems — the sender doesn’t need to know about the receiver.</p>
</li>
<li data-start="451" data-end="529" class="">
<p data-start="453" data-end="529" class=""><strong data-start="453" data-end="475">Delivery Semantics</strong>: Both support delivery guarantees like at-least-once.</p>
</li>
<li data-start="530" data-end="674" class="">
<p data-start="532" data-end="674" class=""><strong data-start="532" data-end="553">Queues and Topics</strong>: JMS natively has both concepts; Kafka has <em data-start="597" data-end="605">topics</em>, which can behave like either depending on how consumers are set up.</p>
</li>
</ul>
<hr data-start="676" data-end="679" class="">
<h3 data-start="681" data-end="733" class="">❗️<strong data-start="687" data-end="733">Differences (This is where things diverge)</strong></h3>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
Feature | Apache Kafka | JMS (Java Message Service)
-- | -- | --
Tech Stack | Open source distributed event streaming platform | Java API spec; implemented by providers like ActiveMQ, IBM MQ
Persistence | Messages are stored on disk (Kafka keeps history for a time window) | Usually messages are removed once consumed (depends on provider)
Throughput | Very high, built for large-scale data pipelines | Lower throughput, suitable for enterprise apps
Consumer Model | Consumers pull data (streaming style), and can re-read data | Consumers usually receive and remove messages (queue-based)
Replay Support | Yes — messages can be replayed based on offset | Generally no (some brokers support it in a limited way)
Language Support | Multi-language (Java, Python, Go, etc.) | Java-centric (though some providers support other languages)
Usage Focus | Event streaming, data pipelines, analytics, microservices | Enterprise integration, reliable messaging in Java apps

</div></div>
<hr data-start="1816" data-end="1819" class="">
<h3 data-start="1821" data-end="1845" class="">🎯 When to Use What?</h3>
<ul data-start="1847" data-end="2079">
<li data-start="1847" data-end="1955" class="">
<p data-start="1849" data-end="1955" class=""><strong data-start="1849" data-end="1858">Kafka</strong>: Great for event-driven systems, data pipelines, microservices, analytics, real-time processing.</p>
</li>
<li data-start="1956" data-end="2079" class="">
<p data-start="1958" data-end="2079" class=""><strong data-start="1958" data-end="2000">JMS (e.g., ActiveMQ, RabbitMQ via JMS)</strong>: Good for traditional enterprise Java applications needing reliable messaging.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>

# Partition
Which message goes to which partition is controlled by zookeeper (not by the producer).  
Replication factor - how many copies we need  

# Create topic in the code (may need governance around this)  
New configuration bean  
Using spring's NewTopic class configured as a @Bean  

# Steps to start Kafka 
Start zookeeper  
Start producer  
Start consumer  (--from-beginning flag means messages can be consumed from the first message published on the queue)  
Send some message from the producer  
Open the Explorer  
Offset is sequence number in the order message arrives at the queue  

# Docker 

# Consumer
It is more efficient to assign a dedicated consumer per partition instead of a single consumer linked to multiple partitions.  Consumer rebalancing - it one consumer gets offline, another unassigned consumer takes it's place.  

# Explorer 
Lag (for consumer) - indicates if there is message on the topic that is yet to be consumed by the consumer. Ideally lag should be zero.  
However, if the publisher is publishing messages and only some of them have been consumed by the consumer and suddenly the consumer instance crashes. Then there will be lag. Also, if the consumer instance comes back online, then those unconsumed messages will be consumed (guaranteed delivery mechanism of Kafka).  

# Serialization and deserialization
Need to add serializer for key (a string) and object (a json deserializer) in both producer and consumer.  In yaml file.  
Also need to register package name for the DTO as a trusted package (specify * if all packages should be trusted) to the yml file on the consumer side.  
These configurations can be done in yml if they are simple enough. However, if there are some complicated configuration (for example, ssl setup etc.) which cannot be performed on the yml settings, then create ```KafkaProducerConfig``` and ```KafkaConsumerConfig``` (annoted as @Configuration) and configure those on Java.  
Note: It is possible to publish only to a specific partition within a topic and for the consumer, to read from a specific partition or a set of partitions.  

# Integration testing  
Use JUnit Jupiter  
Use Spring Boot testing infrastructure which has polling mechanism  

# Retry and DLT (Dd letter topic)
Annotate the consumer class  
@RetryableTopic(attempts = "4") <-Default is 3  Exception (if coded in the consumer will be thrown only after all the retries)  
Can configure backoff (waittime etc.) Can exclude certain Exceptions from being retryable.  
Then configure a method to be the DLT Handler (annotation @DltHandler