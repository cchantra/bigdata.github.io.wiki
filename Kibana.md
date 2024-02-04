```
wget https://artifacts.elastic.co/downloads/kibana/kibana-7.12.0-linux-x86_64.tar.gz

tar xvf  kibana/kibana-7.12.0-linux-x86_64.tar.gz

mv  kibana-7.12.0-linux-x86_64 kibana

cd kibana

```

Then edit configuration.

```
vi config/kibana.yml
```

uncomment the line to link with elastic search

```
elasticsearch.hosts: ["http://localhost:9200"]
```
Run it as foreground.

```

bin/kibana
```

Run as a service. create service file  where  hadoop is user name and group name

```
vi /usr/lib/systemd/system/kibana.service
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

ExecStart=/home/hadoop/kibana/bin/kibana "-c /home/hadoop/kibana/config/kibana.yml"  # location of your kibana

Restart=always

[Install]

WantedBy=multi-user.target
```

save it

* Reload service file, enable at start and start service, check status

```
sudo systemctl daemon-reload

sudo systemctl enable kibana.service

sudo systemctl start kibana.service

sudo systemctl status kibana.service
```
