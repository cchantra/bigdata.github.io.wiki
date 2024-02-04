

Download kibana, elasticsearch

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

# Refereces:

https://www.elastic.co/guide/en/elasticsearch/reference/master/starting-elasticsearch.html
