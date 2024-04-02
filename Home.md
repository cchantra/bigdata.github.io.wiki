Welcome to the bigdata.github.io wiki!

<img width="100" alt="chantana_logo" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/89254c9b-faef-46f0-bbd7-50a92c500e71">

This page follows the course : [Big data platform](https://sites.google.com/view/bigdatafall2021/home) at Kasetsart University.
 

# Syllabus and materials

0. What is big data?  [intro slide](https://drive.google.com/open?id=11HEskR7INleqvJ-j8PFkCnmLAr_Xi4zm) [ecosystem](https://drive.google.com/open?id=1iO8LLldpXMW9flKu2KReJUL2Z2AL4IsV)   [<video lecture>](https://youtu.be/XLgN9u0HpPw)    
1. Introduction to  HDFS and Hadoop ecosystem 
  Hadoop installation guide single node 
[(old material )](https://sites.google.com/view/bigdatafall2021/hadoop-installation)
HDFS commands cheat sheet [(1)](https://github.com/san089/Cloudera_Material/blob/master/hadoop-hdfs-commands-cheatsheet.pdf)[ (2)](https://sites.google.com/view/bigdatafall2021/hadoop-commands)
[demo link](https://youtu.be/6xYVaLEz2I0)

2.  MapReduce  Concepts and Wordcount program
[<slide wordcount>](https://docs.google.com/presentation/d/16bn4wxOjF1Kr3ZuSs28c1rNSXaiUNjn2/edit?usp=drive_link&ouid=114529336130980649026&rtpof=true&sd=true) [<video lecture>](https://youtu.be/-0VJRTx-pNE) 
--running setup hadoop either using from scratch or cloudera, running hadoop wordcount  [<slide>](https://drive.google.com/open?id=16bn4wxOjF1Kr3ZuSs28c1rNSXaiUNjn2)
[installation guide multinode](https://docs.google.com/document/d/1dVhv6JMD0Qn7hLMM4HS0GXaLktS14NtyRziyZonktQ8/edit?usp=drive_link) <optional>
[Example installation and runs](https://sites.google.com/view/bigdatafall2021/wordcount-example)
https://youtu.be/wb94F6-Op0A
[python mapreduce](https://sites.google.com/view/bigdatafall2021/python-map-reduce)

3.    Data store Example on HDFS,  Hive , HBase, Pig   

<[hive ](https://docs.google.com/document/d/1MTirS6RWweo0RuFpjrEy21UUgzaA_lZmiiGB7JdoeCM/edit?usp=drive_link)  [hbase ](https://docs.google.com/document/d/1j_Z0o0nfqMeKieBGNLv4AZKrdhfd5bJ9IogPPWCpQAA/edit?usp=sharing)[pig ](https://docs.google.com/document/d/1dzBhB_gLOWQNy7u0p92MgQsxi3IMQxO8P8LuL3HAB0A/edit?usp=drive_link) [lecture hive,pig](https://docs.google.com/presentation/d/11Vig9fLCl7KxWEMk36TkNwUnfwacu2WV/edit?usp=drive_link&ouid=114529336130980649026&rtpof=true&sd=true) [lecture-hbase](https://docs.google.com/presentation/d/0B2hAew2Qw4bHWnFEZ0lpeXMtQkk/edit?usp=drive_link&ouid=114529336130980649026&resourcekey=0-ROMbkpSe01OZGXrWc07BeQ&rtpof=true&sd=true)> <[hbase video lecture](https://youtu.be/cPXsnzm-zZA)> [<hive_pig_video>](https://youtu.be/ohBRkQdoILk)  
[hive beeline](https://github.com/cchantra/bigdata.github.io/wiki/Pyhive-Beeline) 
[<pyhive_pyarrow>](https://docs.google.com/document/d/1Y6RCleBFEFUMFueSr5ZLh3oxAHPQ52fZ1WT3g7hgWCY/edit?usp=sharing)  
[<happybase>](https://drive.google.com/file/d/1lDAXdpGaFCcV2p2JorgNGetUBRL32v_N/view?usp=sharing)
[<parquet>](https://docs.google.com/document/d/1TRNJtFMwbHrq2tcqx_yw6e8G8mOUaWCs6qSGV4t64Ww/edit?usp=drive_link)
[<pig udf>](https://docs.google.com/document/d/12GUjmowSwM9eO_ViKPyF95w-KAhEo6qlbcC9RGKutAM/edit?usp=sharing)
[youtube demo](https://youtu.be/nkK1kA2GMss)
[youtube install](https://youtu.be/tkCyWV4f_Zo)  [demo](https://youtu.be/6iB94rkGCXY)[ query demo](https://youtu.be/_EdffPu3UGE)

Hive SQL Command Reference:
https://cwiki.apache.org/confluence/display/Hive/LanguageManual
https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DDL

Hbase:
[Installation guide](https://sites.google.com/view/big-data-tools/big-data-platform-and-processing-tool-part/hbase)  
[youtube demo](https://youtu.be/bW6jIiEcAN0)  
Pig:
[Installation guide](https://sites.google.com/view/bigdatafall2021/pig-lation) 
<[youtube demo](https://youtu.be/dr3SttsmuyU)>
https://sites.google.com/a/ku.th/big-data/pig-udf-python .
 <[youtube demo](https://youtu.be/Q9_iwD27-9g)>

4. Spark Ecosystem: Pyspark, SparkML, Streaming with Spark, GraphFrame
[spark](https://sites.google.com/a/ku.th/big-data/home/spark)  [<video lecture> < video demo>](https://youtu.be/Nh04AWq74RM)
 <youtube demo (spark3.0)>
Current version is [at official page.](https://spark.apache.org/docs/latest/api/python/index.html)
[pyspark installation guide](https://sites.google.com/view/big-data-tools/pyspark?authuser=0)
[<youtube pyspark>](https://youtu.be/H05mDB_vWRQ)
[Spark cluster setup (assume you have hdfs)](https://docs.google.com/document/d/1EAYNfY6BAuXEi5_K14U1NRwKeNZjirg4DTmZSIXTbKo/edit?usp=sharing)
GraphX
 [GraphX pyspark](https://sites.google.com/view/big-data-tools/graphframe-pyspark?authuser=0) 
 [<youtube graphx>](https://youtu.be/Vb9TlCCRj5M)
Notebook Demo 

SparkML
 [spark ML](https://sites.google.com/view/big-data-tools/sparkml?authuser=0)
  [spark streaming](https://sites.google.com/view/big-data-tools/spark-streaming?authuser=0)
  [<youtube setup jupyter>](https://youtu.be/87r3ayBsHq8)
  [<youtube demo both ML& stream>](https://youtu.be/auL19C-9YW4)


5.  Messaging service with Kafka 
(optional MQTT & Python)

[<Kafka intro>](https://sites.google.com/view/big-data-tools/kafka?authuser=0) [<lecture youtube>](https://youtu.be/8R2TlURcSQg) [<demo>](https://youtu.be/uY_9zMB40L0) 
streaming Twitter  with kafka  [<lecture youtube>](https://youtu.be/E8QGPsrKilk) [demo](https://youtu.be/5WcV11AxA2k)>
[Installation guide](https://docs.google.com/document/d/1_M73KqHKJwkxUPBl0uHuz2UstsSBWwsvSe8b8KMRlMM/edit?usp=sharing)
A full running system at this point **
should have
hdfs, hive, hbase, kafka


6. Elasticsearch ecosystem  (ELK)
Elasticsearch, Filebeat, Logstash, Kibana
Their connectivity to Spark, and Kafka
ELK Stack  install 
[Video lecture (May1,2020)](https://youtu.be/Zt8F0t_vbYw)
[Video lecture 2019](https://youtu.be/sfjyCUqx17Q) <[filebeat logstash elastic kibana](https://youtu.be/NNbIMApDE-M) demo>
[slide](https://docs.google.com/presentation/d/1gCdkT4s2KC01QcRUYIfd9WStECMuNDl1/edit?usp=sharing&ouid=114529336130980649026&rtpof=true&sd=true)
[installation guide](https://docs.google.com/document/d/1F6ml8VN-rM7FxbO0X_leyrQixDRq_v8NVbxcxtowDE4/edit?usp=sharing)

[Elastic & Kibana cluster setup](https://docs.google.com/document/d/1CpEH0sn63ncHAik7muH_13WJaJGr_sgY9yYvo2xiNBo/edit?usp=sharing) [(video)](https://youtu.be/f85hK7Pu6hA)

Alternative https://opensearch.org/downloads.html




