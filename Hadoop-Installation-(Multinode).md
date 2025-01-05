
(Adopt from https://docs.google.com/document/d/1L2XFx3BJYri5lAu-CB8pBJn6TsiLPrgfKVx7KYHtSsU/edit?usp=share_link)
(https://www.linode.com/docs/guides/how-to-install-and-set-up-hadoop-cluster/)

And combine with

(https://medium.com/@jootorres_11979/how-to-set-up-a-hadoop-3-2-1-multi-node-cluster-on-ubuntu-18-04-2-nodes-567ca44a3b12)



1. Create hostfile for both nodes.


Set up the hostname and ip

create a host file containing all nodes on the master and slave

```
sudo vi /etc/hosts
```

Add the following lines in the file.

```
10.3.135.170  server1  # assume this one is your master ip
10.3.135.169  server2  # assume  this one is your slave ip

```

<img width="288" alt="Screen Shot 2568-01-05 at 20 59 07" src="https://github.com/user-attachments/assets/edd79cb0-35a8-441f-b5b0-cfaa23014a0a" />


Create User for Hadoop for both nodes and make paswordless ssh


We recommend creating a normal (nor root) account for Hadoop working. To create an account using the following command.

```
sudo adduser hadoop
```


Set password for the hadoop user

```
sudo passwd hadoop
```

After created, make the user sudoer.


```
sudo usermod -aG sudo hadoop
```

Create ssh key and make passwordless 


After creating the account, it also requires to set up key-based ssh to its own account. To do this,  execute following commands. On the master node,


```
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys
```

Now, SSH to localhost with Hadoop user. This should not ask for the password but the first time it will prompt for adding RSA to the list of known hosts.

you should be able to ssh to other nodes as well.

First, copy ssh key to  every of nodes including itself. (10.3.135.170)
Assume your slave node is 10.3.135.169 using the command. Eg.


```
ssh-copy-id -i ~/.ssh/id_rsa.pub   hadoop@server2
ssh-copy-id -i ~/.ssh/id_rsa.pub   hadoop@server1
```

Then you should be able to ssh to your slave without password. Eg.

```
ssh server2
```


<img width="438" alt="Screen Shot 2568-01-05 at 21 00 16" src="https://github.com/user-attachments/assets/0eb6851c-c93d-44a7-8e05-bc2ccc8bc08e" />




2. Requirement: Java


You have to install Java first. But update your VM.  Do for both VM
sudo apt update
Install java 8.

```
sudo apt install openjdk-8-jdk
 
```



3.  Install hadoop 
Download the tarball. Assume we use version 3.2.1

```
wget  https://archive.apache.org/dist/hadoop/common/hadoop-3.2.1/hadoop-3.2.1.tar.gz
```

 
(you can check the latest one in  https://downloads.apache.org/hadoop/core/)

```
tar xzf hadoop-3.2.1.tar.gz
mv hadoop-3.2.1 hadoop
```

Note: Current version is available at https://hadoop.apache.org/releases.html
(3.4.1 as of Oct, 2024)




4. Setup searching path for hadoop for master and slave


Edit .bashrc

```
vi ~/.bashrc
```

append the following environment variables.


```
export JAVA_HOME="$(jrunscript -e 'java.lang.System.out.println(java.lang.System.getProperty("java.home"));')"
export PATH=$PATH:$JAVA_HOME/bin:$JAVA_HOME/jre/bin
export CLASSPATH=./
export CLASSPATH=$CLASSPATH:`hadoop classpath`:.:
export HADOOP_HOME=/home/hadoop/hadoop
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
```

apply the changes

```
source ~/.bashrc
```

setup java path on both master and all slaves


change hadoop environment  to add `JAVA_HOME`

```
vi $HADOOP_HOME/etc/hadoop/hadoop-env.sh
export JAVA_HOME="$(jrunscript -e 'java.lang.System.out.println(java.lang.System.getProperty("java.home"));')"
```

Next, set up hadoop configuration file, on master

```
cd $HADOOP_HOME/etc/hadoop
```

Edit core-site.xml add the following. Point datanode to the master one.

```
<configuration>
<property>
  <name>fs.default.name</name>
    <value>hdfs://server1:9000</value>
</property>

</configuration>

```


Edit hdfs-site.xml create two nodes. Others are location of data node and name node storage.

```
<configuration>
<property>
 <name>dfs.replication</name>
 <value>2</value>
</property>

<property>
  <name>dfs.name.dir</name>
    <value>file:///home/hadoop/hadoopdata/hdfs/namenode</value>
</property>

<property>
  <name>dfs.data.dir</name>
    <value>file:///home/hadoop/hadoopdata/hdfs/datanode</value>
</property>
</configuration>
```

Edit mapred-site.xml
```
<configuration>
 <property>
  <name>mapreduce.framework.name</name>
   <value>yarn</value>
 </property>

<property>
    <name>yarn.app.mapreduce.am.env</name>
     <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
</property>
<property>
    <name>mapreduce.map.env</name>
 	<value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
</property>
    <property>
      <name>mapreduce.reduce.env</name>
      <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
    </property>
 <name>yarn.nodemanager.aux-services</name>
  <value>mapreduce_shuffle</value>
 </property>

<property>
  <name>yarn.nodemanager.aux-services</name>
  <value>mapreduce_shuffle</value>
 </property>
<!-- below is not necessary –>
 <property>
 <name>mapreduce.map.memory.mb</name>
<value>4096</value>
</property>
 <property>
 <name>mapreduce.reduce.memory.mb</name>
<value>4096</value>
</property>
<property>
<name>mapreduce.map.java.opts</name>
<value>-Xmx1024M</value>
</property>
<property>
<name>mapreduce.reduce.java.opts</name>
<value>-Xmx2560M</value>
</property>

</configuration>
```
On the master, add worker to

```
vi $HADOOP_HOME/etc/hadoop/workers
```

Add the name of your slave

<img width="142" alt="Screen Shot 2568-01-05 at 21 19 25" src="https://github.com/user-attachments/assets/738b87da-7039-4da9-a328-1807a92692c3" />



Copy the master configuration to all slaves.

```
scp $HADOOP_HOME/etc/hadoop/* server2:$HADOOP_HOME/etc/hadoop/
```


<img width="636" alt="Screen Shot 2568-01-05 at 21 21 32" src="https://github.com/user-attachments/assets/f79457ce-7083-4061-ad03-ab140a9c8097" />



On master, format name node.

```
 hdfs namenode -format
```


<img width="645" alt="Screen Shot 2568-01-05 at 21 21 57" src="https://github.com/user-attachments/assets/d630ca43-17de-4232-8989-a736e55db3ee" />


<img width="636" alt="Screen Shot 2568-01-05 at 21 22 21" src="https://github.com/user-attachments/assets/31fca6a7-96fe-42e6-99cf-210b2bac2ba5" />


6.  start  hdfs file system on master.

```
start-dfs.sh
```


Run  jps to check.


<img width="628" alt="Screen Shot 2568-01-05 at 21 22 40" src="https://github.com/user-attachments/assets/1811fe66-3568-484d-a984-2e4de2e1aadf" />



On the slave, also do jps

<img width="283" alt="Screen Shot 2568-01-05 at 21 23 01" src="https://github.com/user-attachments/assets/a3b61f35-8e6c-4ee4-aeb1-b3562742feb5" />


Check on browser port 9870

Since it is behind the firewall. We will open firewall for master.

```

sudo ufw allow 9870/tcp
```
 

And ssh tunnel to allow the port on your local computer to access through web browser of your local computer.


ssh tunnel to open your local web browser.

```
ssh -N -L 9870:10.3.135.170:9870 hadoop@10.3.135.170 -vv
```
Goto localhost:9870
You should see 2 live nodes.


<img width="646" alt="Screen Shot 2568-01-05 at 21 23 33" src="https://github.com/user-attachments/assets/2f51adfe-b8c4-4b5e-b544-d451a6d5057b" />

<img width="669" alt="Screen Shot 2568-01-05 at 21 24 01" src="https://github.com/user-attachments/assets/14777b9f-896b-4bf2-99df-ae70c5a02faf" />


Next change the `yarn-site.xml` of slave node. Make it point to the  master node.

```
vi hadoop/etc/hadoop/yarn-site.xml
```
 
```
<configuration>
 <property>
  <name>yarn.resourcemanager.hostname</name>
 <value>server1</value>
</property>
 <property>
  <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
 </property>
<property>
   <name>yarn.nodemanager.vmem-check-enabled</name>
   <value>false</value>
</property>

</configuration>
```


You may change other configuration of yarn-site.xml as following: (optional)

https://www.linode.com/docs/guides/how-to-install-and-set-up-hadoop-cluster/#sample-configuration-for-2gb-nodes

On master node, start yarn. Type 

```
start-yarn.sh
```

<img width="596" alt="Screen Shot 2568-01-05 at 21 24 19" src="https://github.com/user-attachments/assets/3ee9a7b0-bd53-4216-896e-a7a1c559cca6" />


Next, check using jps. You should have five elements: Namenode, ResourceManager, SecondaryNode, NodeManager, DataNode. If not stop, it using stop-yarn.sh
And check error log.

If you get stuck, when running mapreduce, due to some lock problem. See the log in http://localhost:8088/stacks for the resource manager 8088.


Edit core-site.xml of the slave node, add the following. Point datanode to the another data node .

```
<configuration>
<property>
  <name>fs.default.name</name>
    <value>hdfs://server2:9000</value>
</property>

</configuration>
```

If you get stuck, eg. map reduce not progressing, it may be the memory problem.
Check your memory in resource manager. See this blog.

https://community.cloudera.com/t5/Support-Questions/map-reduce-stuck-at-0/m-p/106777


<img width="641" alt="Screen Shot 2568-01-05 at 21 24 46" src="https://github.com/user-attachments/assets/6b95d118-221c-46e3-ab7b-404183fc6bf9" />


Note:

** Error log is at  /home/hadoop/hadoop/logs/
Eg. where xxx is the name, e.g datanode, or any . Try check the name by using ls command.

```
 tail  /home/hadoop/hadoop/logs/hadoop-hadoop-xxxxx.log
```

If you jps on slave node, you should see two things, datanode, and nodemanager.


<img width="524" alt="Screen Shot 2568-01-05 at 21 25 07" src="https://github.com/user-attachments/assets/4e1fe05b-3637-40e1-9463-6ab4d953a3ab" />



If success, since it is behind the firewall. We will open firewall for master. Yarn is at port 8088

```
sudo ufw allow 8088/tcp

```


And ssh tunnel to allow the port on your local computer to access through web browser of your local computer.

ssh tunnel

```
ssh -N -L 8088:10.3.135.170:8088 hadoop@10.3.135.170 -vv
```

Goto `localhost:8088`. You should see two active nodes now.


<img width="642" alt="Screen Shot 2568-01-05 at 21 25 36" src="https://github.com/user-attachments/assets/620c1bf1-53f6-488f-ad3e-82a45ca8a7e0" />



Check by command line

`yarn node -list`


<img width="641" alt="Screen Shot 2568-01-05 at 21 25 59" src="https://github.com/user-attachments/assets/5de9100f-3810-4d77-a2b0-e648958831ac" />


`yarn application -list`


<img width="635" alt="Screen Shot 2568-01-05 at 21 26 21" src="https://github.com/user-attachments/assets/c389d09a-0a47-478c-b4f2-9b0936d21806" />


Testing a cluster

Get data set. Make directory and download data

```
mkdir txtdata
cd txtdata
wget http://corpus.canterbury.ac.nz/resources/cantrbry.zip
unzip cantrbry.zip
```

Check it 

<img width="637" alt="Screen Shot 2568-01-05 at 21 26 49" src="https://github.com/user-attachments/assets/8e12a672-bb6e-4740-a7c4-32809015a076" />


Copy data to hdfs. Create directory on hdfs with command, and copy

```

hdfs dfs -mkdir /txtdata

```

<img width="640" alt="Screen Shot 2568-01-05 at 21 27 04" src="https://github.com/user-attachments/assets/babf2342-7f7f-4ccc-894a-e580f1a3b3f3" />



```
hdfs dfs -put txtdata/*  /txtdata

```

<img width="502" alt="Screen Shot 2568-01-05 at 21 27 35" src="https://github.com/user-attachments/assets/e1388d75-4dc2-4eeb-bfb9-67f3e9b00287" />


To submit the job,


```
yarn jar  ~/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.2.1.jar wordcount "/txtdata/*" output

```

Then check the yarn, look at the webbrowser. You should see 1 app submit


<img width="545" alt="Screen Shot 2568-01-05 at 21 28 04" src="https://github.com/user-attachments/assets/9699aa69-5619-40ee-9d1f-233f0cbb2c4e" />



<img width="639" alt="Screen Shot 2568-01-05 at 21 28 23" src="https://github.com/user-attachments/assets/e830de13-1115-472e-aebc-6ca7aa078fb4" />



<img width="634" alt="Screen Shot 2568-01-05 at 21 28 47" src="https://github.com/user-attachments/assets/ddf04d9d-525b-4103-93b9-cffc3c31c88c" />

To rerun,

```

 hdfs dfs -rmdir output

```

Inspect the output. Obtain the file from hdfs and more it.

<img width="635" alt="Screen Shot 2568-01-05 at 21 29 25" src="https://github.com/user-attachments/assets/59ea12c8-9ef7-457b-b0d4-e4e2633c543a" />

