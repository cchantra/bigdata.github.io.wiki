Since Kibana cannot be accessed remotedly, we have do to ssh tunnel to access the via localhost:5601. 
We can do reverse proxy to solve this. So, we can access http://10.3.132.216:8001 to access kibana page.

(Ref: https://phoenixnap.com/kb/kibana-nginx-proxy)

##  Modify the configuration for elasticsearch

```
cd ~/elasticsearch
vi config/elasticsearch.yml
```

find the two lines:

```
http.port: 9200
network.host: localhost
```

## Modify the configuration for kibana


```
cd ~/elasticsearch
vi config/elasticsearch.yml
```
```
server.host: "localhost"
server.port: 5601
```