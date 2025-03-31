Apache Kafka is an open-source stream-processing software platform developed by the Apache Software Foundation, written in Scala and Java. It provides highly valuable for enterprise infrastructures to process streaming data.
Kafka is a scalable, fault-tolerant, publish-subscribe messaging system that enables you to build distributed applications.

<img width="420" alt="Screen Shot 2567-03-25 at 21 38 49" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/0d126470-5bbc-4095-97ea-76947a81ddf8">


Kafka use cases:

 1. Monitoring

 2. Messaging

 3. Database

 4. Log aggregation

 5. ETL


<img width="550" alt="Screen Shot 2567-03-25 at 21 39 51" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/9d50c0ec-2396-46c2-bd3b-f8858a0cd8df">


Elements:

Topic: streaming data

Producer: publish message

Consumer: consume message

Broker: message exchange center

<img width="470" alt="Screen Shot 2567-03-25 at 21 40 25" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/7ac07747-27ab-4946-a42a-408bc702c60c">


There are various ways of partitioning topic.

Number of consumers is less than number of topic partitions then multiple partitions can be assigned to one of the consumer in the group 

<img width="574" alt="Screen Shot 2567-03-25 at 21 40 52" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/d0acc2b1-a005-48f7-ab7f-5d8a42c28ccc">


Number of consumers same as number of topic partitions, then partition and consumer mapping can be like below, 

<img width="489" alt="Screen Shot 2567-03-25 at 21 41 40" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/6fbb1d55-c9a9-46ba-bd92-41fdf941866c">

Number of consumers is higher than number of topic partitions, then partition and consumer mapping can be as seen below, Not effective, check Consumer 5 

<img width="505" alt="Screen Shot 2567-03-25 at 21 42 21" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/591ce09a-acd7-4985-b5bf-7f18d5540916">



Source: https://stackoverflow.com/questions/38024514/understanding-kafka-topics-and-partitions

To run it: start zookeeper, start kafka server

 
<img width="834" alt="Screen Shot 2567-04-09 at 16 32 15" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/45fc2082-d69f-45ed-b688-78e2e4a0d98d">




# Installation

 

(full download page. https://kafka.apache.org/downloads)

The latest version is 4.0. I haven't tried it yet, though.

```console
wget  https://archive.apache.org/dist/kafka/2.4.1/kafka_2.11-2.4.1.tgz

tar xvf kafka_2.11-2.4.1.tgz 

mv   kafka_2.11-2.4.1.tgz  kafka

```

 Go to  kafka install directory

```console
cd kafka
```

Edit conf/zookeeper.properties 

```console
vi config/zookeeper.properties 
```

Make change to dataDir 

```
dataDir=./zookeeper
```

save file and quit.

Start zookeeper:

```console
bin/zookeeper-server-start.sh config/zookeeper.properties
```
 

Then, Start kafka on another console:

```console
bin/kafka-server-start.sh config/server.properties
```

Note: If you get an error about "no such method" on zookeeper,
it is likely that zookeeper library in kafka/lib folder is not in your classpath.
You may have zookeeper (jar) library from previous installation (either hive/lib or hadoop/common/lib), check your classpath variable 
and make sure there is no zookeeper jar in your classpath. 


# Test installation


1. create topic

```
bin/kafka-topics.sh   --bootstrap-server  localhost:9092 --replication-factor 1 --partitions 1  --create  --topic test


$Created topic "test"
```


Note: parameters

```

kafkaStream = KafkaUtils.createStream(streamingContext, \

     [ZK quorum], [consumer group id], [per-topic number of Kafka partitions to consume])
```

(https://spark.apache.org/docs/1.3.1/streaming-kafka-integration.html)

 

To list all available topic

```console
bin/kafka-topics.sh --list   --bootstrap-server  localhost:9092

test
```
 
2. sending message from producer

at another terminal (for 2.7+)

```console
bin/kafka-console-producer.sh  --bootstrap-server  localhost:9092 --topic test

>Hello

>World

```

(for 2.4-)
 
```
bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
```

--Messages are stored locally on your disk. You can learn about the path of it by checking the value of log.dirs in config/server.properties file. By default they are set to /tmp/kafka-logs/
Look at  server.properties
for log.dirs variable


 

--see the log.dirs contents: (Note: log location might be differed)

 
```
ls /tmp/kafka-logs/test-0/
```

00000000000000000000.index 00000000000000000000.timeindex leader-epoch-checkpoint

00000000000000000000.log 00000000000000000001.snapshot


---see content of  00000000000000000000.log

```

vi   /tmp/kafka-logs/test-0/00000000000000000000.log
```

--Kafka provides a utility that lets you examine each incoming message.

```console
bin/kafka-run-class.sh kafka.tools.DumpLogSegments --deep-iteration --print-data-log --files /tmp/kafka-logs/test-0/00000000000000000000.log

Dumping /tmp/kafka-logs/test-0/00000000000000000000.log

Starting offset: 0

offset: 0 position: 0 CreateTime: 1528595323503 isvalid: true keysize: -1 valuesize: 5 magic: 2 compresscodec: NONE producerId: -1 producerEpoch: -1 sequence: -1 isTransactional: false headerKeys: [] payload: Hello

offset: 1 position: 73 CreateTime: 1528595324799 isvalid: true keysize: -1 valuesize: 5 magic: 2 compresscodec: NONE producerId: -1 producerEpoch: -1 sequence: -1 isTransactional: false headerKeys: [] payload: World
```

 

 

3. consuming the message / consumer side.

Open another terminal. 

```
cd  kafka

bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
```
  
<img width="902" alt="Screen Shot 2567-04-02 at 06 09 23" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/e50f6b4d-1a83-4b2e-9631-eec0138bd031">

4. Consider python : Recipe alert system.

<img width="910" alt="Screen Shot 2567-04-02 at 06 09 29" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/ef45be0c-9d0a-4785-9aec-5b7a09ad4f9a">


Note: 

The length of Kafka topic name should not exceed 249.


install kafka python

```
pip3 install -U kafka-python

pip3 install lxml --user

pip3 install bs4 --user
```

you can download python notebook file:

```
wget  https://raw.githubusercontent.com/cchantra/bigdata.github.io/master/kafka/test_kafka_prod_consumer_new2.ipynb

wget  https://raw.githubusercontent.com/cchantra/bigdata.github.io/master/kafka/test_kafka_producer_new2.ipynb
```
Open in jupyter notebook

Open jupyer notebook and open test_kafka_producer_new2.ipynb 
and test_kafka_producer_consumer_new2.ipynb 
 on your webbrowser  
 
Optional: you can try to download monitoring tool for kafka: e.g.

http://www.kafkatool.com/download.html


# References:

https://gist.github.com/rmoff/fb033086b285655ffe7f9ff0582dedbf
https://www.conduktor.io/kafka/kafka-topics-cli-tutorial/
https://kafka.apache.org/quickstart
