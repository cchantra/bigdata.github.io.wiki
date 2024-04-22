
# Elasticsearch

Download   elasticsearch

install  and run them.

* Follow steps in 

`https://www.elastic.co/start`

(Version less than 6.0 is for linux 32 bit in our case we need it.)

`wget   https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.12.0-linux-x86_64.tar.gz`

* download (https://www.elastic.co/start)

* untar 

`tar xvf elasticsearch-7.12.0-linux-x86_64.tar.gz`


` mv elasticsearch-7.12.0 elasticsearch`

* rename folders

`cd elasticsearch`

Run Test elastic.

```
cd elastic

bin/elastic
```

or run as daemon

```
bin/elastic -d -p pid
```

or run as a service

* Run as a service.

create service file  where  hadoop is user name and group name

`vi /usr/lib/systemd/system/elastic.service`

```
[Unit]

Description=Elastic

[Service]

RuntimeDirectory=/home/hadoop/elasticsearch

Environment=ES_HOME=/home/hadoop/elasticsearch

Environment=ES_PATH_CONF=/home/hadoop/elasticsearch/config

Environment=ES_HEAP_SIZE=512M

Environment=ES_JAVA_OPTS=-Xmx2g -Xmsm2g

Type=simple

User=hadoop

Group=hadoop

#User=root

#Group=root

ExecStart=/home/hadoop/elasticsearch/bin/elasticsearch

Restart=always

[Install]

WantedBy=multi-user.target
```

Save it.

Reload service file, enable at start and start service, check status

```
sudo systemctl daemon-reload

sudo systemctl enable elastic.service

sudo systemctl start elastic.service

sudo systemctl status elastic.service
```


check problem if service is not started

```

sudo journalctl -u kibana.service -b
```
<img width="809" alt="Screen Shot 2567-04-22 at 16 23 49" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/fe7259fb-057d-4ce1-9127-6a00135bf9fc">



Then

```
curl -X GET "http://localhost:9200/?pretty"

```

```console

{   "name" : "bigdata",   "cluster_name" : "elasticsearch",   "cluster_uuid" : "L82KiFJTSO6f4dvvI6Oq_g",   "version" : {     "number" : "7.12.0",     "build_flavor" : "default",     "build_type" : "tar",     "build_hash" : "78722783c38caa25a70982b5b042074cde5d3b3a",     "build_date" : "2021-03-18T06:17:15.410153305Z",     "build_snapshot" : false,     "lucene_version" : "8.8.0",     "minimum_wire_compatibility_version" : "6.8.0",     "minimum_index_compatibility_version" : "6.0.0-beta1"   },   "tagline" : "You Know, for Search" }
```

If get killed, you may try to increase jvm heap size

in `elasticsearch/conf `directory

file jvm.options

```
-Xmx1g
```

(source: https://www.elastic.co/guide/en/elasticsearch/reference/current/important-settings.html#heap-size-settings)

(https://www.elastic.co/guide/en/cloud-enterprise/2.0/ece-heap.html#:~:text=Elasticsearch%20clusters%20and%20JVM%20Heap%20Size&text=The%20ideal%20heap%20size%20is,container%20that%20hosts%20your%20cluster.

)

#  kibana

Must be the same version as elastic installed
(https://www.elastic.co/downloads/kibana)

```
wget https://artifacts.elastic.co/downloads/kibana/kibana-7.17.10-linux-x86_64.tar.gz  
```
Or I used

```
wget https://artifacts.elastic.co/downloads/kibana/kibana-7.12.0-linux-x86_64.tar.gz
tar xvf  kibana/kibana-7.12.0-linux-x86_64.tar.gz

mv  kibana-7.12.0-linux-x86_64 kibana
cd kibana
```

Then edit config
```
vi config/kibana.yml
```

uncomment the line to link with elastic search

```
elasticsearch.hosts: ["http://localhost:9200"]

server.ssl.enabled: false

```

Then create  a service file. Create service file  where  hadoop is user name and group name

```
sudo vi /usr/lib/systemd/system/kibana.service
```

```
[Unit]
Description=Kibana

[Service]
Type=simple
User=hadoop
Group=hadoop
#User=root
#Group=root
ExecStart=/home/hadoop/kibana/bin/kibana -c /home/hadoop/kibana/config/kibana.yml  # location of your kibana
Restart=always

[Install]
WantedBy=multi-user.target
```

Save it and Reload service file, enable at start and start service, check status

```
sudo systemctl daemon-reload
sudo systemctl enable kibana.service
sudo systemctl start kibana.service
sudo systemctl status kibana.service

```
<img width="784" alt="Screen Shot 2567-04-22 at 16 22 38" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/c94a0e59-e8dd-40c7-92a5-2a76dbcda70c">


check problem if service is not started

```
sudo journalctl -u kibana.service -b
```


Then, after succesful,
Allow port:
```
sudo ufw allow 5601/tcp
```

Then tunnel to  localhost port 5601 to university firewall

```
ssh -N -L 5601:localhost:5601 [hadoop@10.3.133.xx](mailto:hadoop@10.3.133.xx)  -vv
```

Navigate to : see the sample dashboard

```
http://localhost:5601
```

Try elasticsearch  using UI

```
http://localhost:5601/app/kibana#/dev_tools/console?_g=()
```

 A request to Elasticsearch consists of the same parts as any HTTP request:


curl -X <VERB> '<PROTOCOL>://<HOST>:<PORT>/<PATH>?<QUERY_STRING>' -d '<BODY>'

(https://logz.io/blog/elasticsearch-tutorial/)


curl -X <REST Verb> <Note>:<Port>/<Index>/<Type>/<ID>

e.g

```console
curl -X PUT 'localhost:9200/app/users/4' -H 'Content-Type: application/json' -d '
{
  "id": 4,
  "username": "john",
  "last_login": "2018-01-25 12:34:56"
}
```

```console
curl -XGET 'localhost:9200/_cat/indices?v&pretty'
health status index                           uuid                   pri rep docs.count docs.deleted store.size pri.store.size
yellow open   app                             2MbJ72MfTvW9_9TUwFQ3Tw   1   1          1            0      4.8kb          4.8kb
green  open   .kibana_task_manager_7.12.0_001 s6lgWLf9TIqI65enuCdZZQ   1   0          9          640      185kb          185kb
green  open   .apm-custom-link                tpcWGCaQSfmnaQtrROrF7w   1   0          0            0       208b           208b
green  open   .apm-agent-configuration        3KfE94rkQ8CoJtr5oxPFxQ   1   0          0            0       208b           208b
green  open   kibana_sample_data_logs         9oRBaJHhRq2aPs-pwQ8Fgg   1   0      14074            0     10.5mb         10.5mb
green  open   .async-search                   -MT7MgLIQ_u8Vr5RK6IHDA   1   0         22            0    239.8kb        239.8kb
green  open   .kibana_7.12.0_001              NkWmq-cdSG2rVnOvbxuThQ   1   0         79           36      2.1mb          2.1mb
green  open   .kibana-event-log-7.12.0-000001 L-7sExOHSuSkofWOyBQYxQ   1   0          1            0      5.6kb          5.6kb
yellow open   logs                            5O18D74zQ4CKy_x3v7T9Zw   1   1          2            0     10.2kb         10.2kb
```

```console
curl -XGET 'localhost:9200/app/users/4?pretty'
{
  "_index" : "app",
  "_type" : "users",
  "_id" : "4",
  "_version" : 2,
  "_seq_no" : 1,
  "_primary_term" : 1,
  "found" : true,
  "_source" : {
    "id" : 4,
    "username" : "john",
    "last_login" : "2018-01-25 12:34:56"
  }
}


curl -XGET 'localhost:9200/_search?q=logged'
{"took":11,"timed_out":false,"_shards":{"total":9,"successful":9,"skipped":0,"failed":0},"hits":{"total":{"value":2,"relation":"eq"},"max_score":0.18232156,"hits":[{"_index":"logs","_type":"my_app","_id":"1VoY6ngBbN132dKkN_OX","_score":0.18232156,"_source":
{
"timestamp": "2018-01-24 12:34:56",
"message": "User logged in",
"user_id": 4,
"admin": false
}
},{"_index":"logs","_type":"my_app","_id":"1loY6ngBbN132dKkwPOk","_score":0.18232156,"_source":
{
"timestamp": "2018-01-24 12:34:56",
"message": "User logged in",
"user_id": 4,
"admin": false
}
}]}

```

Read more:  
1. https://logz.io/blog/elasticsearch-tutorial/
2. https://stackify.com/elasticsearch-tutorial/


An index is like a 'database' in a relational database. It has a mapping which defines multiple types. We can think of an index as a type of data organization mechanism, allowing the user to partition data a certain way.  Analogy:

(https://www.elastic.co/guide/en/elasticsearch/reference/7.12/documents-indices.html)

MySQL => Databases => Tables => Columns/Rows
Elasticsearch => Indices => Types => Documents with Properties

Other key concepts of Elasticsearch are replicas and shards, the mechanism Elasticsearch uses to distribute data around the cluster. Elasticsearch implements a clustered architecture that uses sharding to distribute data across multiple nodes, and replication to provide high availability.
The index is a logical namespace which maps to one or more primary shards and can have zero or more replica shards. A shard is a Lucene index and that an Elasticsearch index is a collection of shards. Our application talks to an index, and Elasticsearch routes our requests to the appropriate shards.
The smallest index we can have is one with a single shard. This setup may be small, but it may serve our current needs and is cheap to run. Suppose that our cluster consists of one node, and in our cluster we have one index, which has only one shard: an index with one primary shard and zero replica shards.
Follow the instruction in: https://stackify.com/elasticsearch-tutorial/


1. to create index 2. read index 3. update  4. search
https://www.elastic.co/blog/a-practical-introduction-to-elasticsearch
https://www.elastic.co/guide/en/kibana/current/getting-started.html

```
PUT /my_index
{
  "settings": {
    "number_of_shards":   1, 
    "number_of_replicas": 0
  }
}
```

https://www.elastic.co/guide/en/elasticsearch/guide/current/_talking_to_elasticsearch.html

In elasticsearch, we index, search, sort, and filter documents
Elasticsearch uses JavaScript Object Notation, or JSON, as the serialization format for documents. 


# Elasticsearch, Kibana


Explore sample data from
http://localhost:5601/app/home#/tutorial_directory/sampleData

load "Sample eCommerce orders"

Then go back to Discover menu

Select index pattern "kibana_sample_data_ecommerce"

See:
https://www.elastic.co/guide/en/kibana/current/discover.html


Then, follow this tutorial.

[https://www.elastic.co/guide/en/kibana/6.8/tutorial-load-dataset.html](https://www.elastic.co/guide/en/kibana/5.0/tutorial-load-dataset.html)

get the data

```
wget   https://raw.githubusercontent.com/cchantra/bigdata.github.io/master/elasticsearch/data/shakespeare_6.0.json
 
wget  https://raw.githubusercontent.com/cchantra/bigdata.github.io/master/elasticsearch/data/logs.jsonl
wget https://download.elastic.co/demos/kibana/gettingstarted/accounts.zip

```

unzip accounts.zip


 

Required operations:
store document ( index )  using PUT, retrieve document using GET, 
Try complicated search, full text search, phase search, highlightsearch, analytics (aggregation).

(For analytics, you may need to enable fielddata = True. See https://www.elastic.co/guide/en/elasticsearch/reference/5.0/fielddata.html 

Create the mapping as follows. (note** remove 'doc' for version 7.xx)

```
PUT /shakespeare
{
  
 "mappings": {
   "properties": {
    "speaker": {"type": "keyword"},
    "play_name": {"type": "keyword"},
    "line_id": {"type": "integer"},
    "speech_number": {"type": "integer"}
   }
  }
 
}
PUT /logstash-2015.05.18
{
  "mappings": {
     
      "properties": {
        "geo": {
          "properties": {
            "coordinates": {
              "type": "geo_point"
            }
          }
        }
      }
    
  }
}
PUT /logstash-2015.05.19
{
  "mappings": {
    
      "properties": {
        "geo": {
          "properties": {
            "coordinates": {
              "type": "geo_point"
            }
          }
        }
      }
  
  }
}

PUT /logstash-2015.05.20
{
  "mappings": {
 
      "properties": {
        "geo": {
          "properties": {
            "coordinates": {
              "type": "geo_point"
            }
          }
        }
      }
    
  }
}
```
Then upload the data (don't forget to unzip accounts.zip, gzip -d logs.jsonl.gz)

```

curl -H 'Content-Type: application/x-ndjson' -XPOST 'localhost:9200/bank/account/_bulk?pretty' --data-binary @accounts.json

curl -H 'Content-Type: application/x-ndjson' -XPOST 'localhost:9200/shakespeare/_bulk?pretty' --data-binary @shakespeare_6.0.json
curl -H 'Content-Type: application/x-ndjson' -XPOST 'localhost:9200/_bulk?pretty' --data-binary @logs_mod.jsonl
```


Next  define index pattern
(https://www.elastic.co/guide/en/kibana/6.8/tutorial-define-index.html)
Goto 

```
http://localhost:5601/app/management/kibana/indexPatterns
```

Define index pattern
"shakes*"  
click next step

 

Try:
```
POST /shakespeare/_search
POST  /shakespeare/scene/_search/
{
    "query":{
        "match" : {
            "play_name" : "Antony"
        }
    }
}
POST  /shakespeare/scene/_search/
{
    "query":{
        "match" : {
            "play_name" : "Antony"
        }
    }
}

```

To see your created index

```
GET /_cat/indices?v
```

see https://www.elastic.co/guide/en/elasticsearch/guide/current/_analytics.html
grouping by interest )



Future reading:[ https://www.elastic.co/guide/en/elasticsearch/guide/current/_distributed_nature.html](https://www.elastic.co/guide/en/elasticsearch/guide/current/_distributed_nature.html)

Testing ElasticSearch
https://www.bogotobogo.com/Hadoop/ELK/ELK_ElasticSearch_Logstash_Kibana4.php

```
curl http://localhost:9200
```


# logstash 

Ref.
https://www.elastic.co/guide/en/logstash/7.12/index.html
https://www.elastic.co/guide/en/logstash/7.12/installing-logstash.html
 
```
wget  https://artifacts.elastic.co/downloads/logstash/logstash-7.12.0-linux-x86_64.tar.gz
wget  https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-7.12.0-linux-x86_64.tar.gz
```

untar them
and 

change folder name to logstash, filebeat

 

Testing logstash: pipeline

```
cd logstash
```

<img width="607" alt="Screen Shot 2567-04-22 at 17 10 59" src="https://github.com/cchantra/bigdata.github.io/assets/9667857/b91ff81e-d0df-4b79-9121-d991170ef4a5">

```
bin/logstash -e 'input { stdin { } } output { stdout {} }'
```

Flag -e  enables you to specify a configuration directly from the command line.
After starting Logstash, wait until you see "Pipeline main started
Pipelines running {:count=>1, :running_pipelines=>[:main], :non_running_pipelines=>[]}..."


and then enter "hello world "  

 
hello world

you get back:
```
{
      "@version" => "1",
       "message" => "hello world",
          "host" => "bigdata",
    "@timestamp" => 2021-11-22T12:09:28.186Z
}
```


Exit Logstash by issuing a CTRL-D command in the shell where Logstash is running.

create  Logstash pipeline that uses Filebeat to take Apache web logs as input, parses those logs to create specific, named fields from the logs, and writes the parsed data to an Elasticsearch cluster. 

1. Install and configure [filebeat](https://github.com/elastic/beats/tree/master/filebeat) that collects logs from files on the server and forwards these logs to your Logstash instance for processing. (see [https://www.elastic.co/guide/en/beats/filebeat/7.12/filebeat-getting-started.html](https://www.elastic.co/guide/en/beats/filebeat/6.x/filebeat-getting-started.html))
 
Download  logstash-tutorial.log 
from https://download.elastic.co/demos/logstash/gettingstarted/logstash-tutorial.log.gz and 
unzip using

```
gzip -d  logstash-tutorial.log.gz
```
 
After installing Filebeat,  configure it. Open the filebeat.yml file located in your Filebeat installation directory, and replace the contents with the following lines. 

```
filebeat.prospectors:
- type: log
 enabled: true 
 paths:
  - ./logstash-tutorial.log 
output.logstash:
  hosts: ["localhost:5044"]


```

Then run

```
./filebeat -e -c filebeat.yml -d "publish"
```

Then configure logstash to use filebeat as input.

``
cd  /home/hadoop/logstash/
``

Create file first-pipeline.conf

```
input {
    beats {
        port => "5044"
    }
}
# The filter part of this file is commented out to indicate that it is
# optional.
# filter {
#
# }
output {
    stdout { codec => rubydebug }
}
```



Verify and exit.

```
bin/logstash -f first-pipeline.conf --config.test_and_exit

```

The --config.test_and_exit option parses your configuration file and reports any errors.
Now run it.

```
bin/logstash -f first-pipeline.conf --config.reload.automatic
```


<b style="font-weight:normal;" id="docs-internal-guid-03f51d1e-7fff-4e54-3d91-1f016d15488c"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The grok filter plugin is one of several plugins that are available by default in Logstash.&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">the grok filter plugin looks for patterns in the incoming log data, configuring the plugin requires you to make decisions about how to identify the patterns that are of interest.</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Edit the first-pipeline.conf to add filter.</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">filter </span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#666600;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">{</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;grok </span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#666600;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">{</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;match </span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#666600;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">=&gt;</span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> </span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#666600;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">{</span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> </span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#008800;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&quot;message&quot;</span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> </span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#666600;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">=&gt;</span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> </span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#008800;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&quot;%{COMBINEDAPACHELOG}&quot;</span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#666600;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">}</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#666600;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">}</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#666600;background-color:#f0f0f0;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">}</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:8pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#444444;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Use the </span><span style="font-size:11pt;font-family:'Roboto Mono',monospace;color:#555555;background-color:#f8f8f8;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">%{COMBINEDAPACHELOG}</span><span style="font-size:12pt;font-family:Arial,sans-serif;color:#444444;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> grok pattern, which structures lines from the Apache log using the following schema:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Information | Field Name
-- | --
IP Address | clientip
User ID | ident
User Authentication | auth
timestamp | timestamp
HTTP Verb | verb
Request body | request
HTTP Version | httpversion
HTTP Status Code | response
Bytes served | bytes
Referrer URL | referrer
User agent | agent

</div><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">delete registry</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">sudo rm data/registry</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Rerun filebeat</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">./filebeat -e -c filebeat.yml -d &quot;publish&quot;</span></p><br /></b>



# Refereces:

https://www.elastic.co/guide/en/elasticsearch/reference/master/starting-elasticsearch.html
