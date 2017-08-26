> 在先前的一片文章中，我搭建了一个单机版的 `hadoop` 环境。单机版的环境我们在开发的时候测试用足够了，但是在真实的生产环境中，在吞吐量和灾备等方面都要求比较高。所以，我们今天我们就来尝试搭建 `hadoop HA`。

> `hadoop HA` 最少需要三台机器，我这里了使用了4台装有 `centos7` 的虚拟机来模拟。

### 机器

| hostname |      ip       |
| :------: | :-----------: |
|  hadoop  | 192.168.1.203 |
| hadoop01 | 192.168.1.204 |
| hadoop02 | 192.168.1.205 |
| hadoop03 | 192.168.1.206 |

### 节点说明

|           | hadoop | hadoop01 | hadoop02 | hadoop03 |
| :-------: | :----: | :------: | :------: | :------: |
| namenode  |   y    |    y     |          |          |
| datanode  |        |    y     |    y     |    y     |
| qjournal  |        |    y     |    y     |    y     |
| zookeeper |        |    y     |    y     |    y     |

### zookeeper 集群配置

- 修改zoo.cfg：

```pro
tickTime=2000
initLimit=10
syncLimit=5
dataDir=/home/hadoop/zookeeper
clientPort=2181
server.1=hadoop01:2888:3888
server.2=hadoop02:2888:3888
server.3=hadoop03:2888:3888
```

- 分别拷贝到hadoop01、hadoop02和hadoop03三台机子上的zookeeper安装目录下的 `conf` 文件夹下；
- 然后分别在每台机子上的 `dataDir` （我这里是 `/home/hadoop/zookeeper` ）目录下新建文件 `myid` ，并将其内容修改为对应机子的数字编号；
  - 如：我这里的hadoop01这台机子对应的是 `server.1` 所以其内容就为 1；

### ssh配置

> 这个配置主要是实现各台机子直接按的免密钥访问，网上资料较多。

### hdfs-site.xml配置

```xml
<property>
  <name>dfs.nameservices</name>
  <value>anowls</value>
</property>
<property>
  <name>dfs.ha.namenodes.anowls</name>
  <value>nn1,nn2</value>
</property>
<property>
  <name>dfs.namenode.rpc-address.anowls.nn1</name>
  <value>hadoop:8020</value>
</property>
<property>
  <name>dfs.namenode.rpc-address.anowls.nn2</name>
  <value>hadoop01:8020</value>
</property>
<property>
  <name>dfs.namenode.http-address.anowls.nn1</name>
  <value>hadoop:50070</value>
</property>
<property>
  <name>dfs.namenode.http-address.anowls.nn2</name>
  <value>hadoop01:50070</value>
</property>
<property>
  <name>dfs.namenode.shared.edits.dir</name>
  <value>qjournal://hadoop01:8485;hadoop02:8485;hadoop03:8485/anowls</value>
</property>
<property>
  <name>dfs.client.failover.proxy.provider.anowls</name>              	            <value>org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider</value>
</property>
<property>
  <name>dfs.journalnode.edits.dir</name>
  <value>/home/hadoop/journal</value>
</property> 
<property>
  <name>dfs.ha.automatic-failover.enabled</name>
  <value>true</value>
</property>
<property>
  <name>dfs.ha.fencing.methods</name>
  <value>sshfence</value>
</property>
<property>
  <name>dfs.ha.fencing.ssh.private-key-files</name>
  <value>/home/hadoop/.ssh/id_rsa</value>
</property>
<property>
  <name>dfs.datanode.data.dir</name>
  <value>/home/hadoop/namenode</value>
</property>
<property>
  <name>dfs.datanode.data.dir</name>
  <value>/home/hadoop/datanode</value>
</property>
```

### core-xite.xml

```xml
<property>
  <name>hadoop.tmp.dir</name>
  <value>/home/hadoop/tmp</value>
</property>
<property>
  <name>fs.defaultFS</name>
  <value>hdfs://anowls</value>
</property>
<property>
  <name>ha.zookeeper.quorum</name>
  <value>hadoop01:2181,hadoop02:2181,hadoop03:2181</value>
</property>
```

> 其实到这里呢，我们的 `hadoopHA` 基本上算是配置好了。但是我在配置过程中呢，还是遇到了一些其他的问题。

- 我们在格式化 `namenode` 的时候一定要先把我们在配置中制定的 `journalnode` 先启动起来，否则或格式化不成功。格式化的命令：`${HADOOP_HOME}/sbin/hadoop-daemon.sh start journalnode` ；在各个 `journalnode` 节点上执行。