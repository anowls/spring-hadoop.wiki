### 环境准备

- 虚拟机软件：vmware
- 系统：centos7
- 网络环境：桥接

> 环境配置具体步骤：
1. 编辑 `/etc/sysconfig/network-scripts/ifcfg-end33` 文件：
```bash
BOOTPROTO=sta
tic
IPADDR=192.168.1.204
GATEWAY=192.168.1.1
NETMASK=255.255.255.0
ONBOOT=yes
```
2. 编辑 `/etc/resolv.conf` 文件：
```bash
nameserver 192.168.1.1
```
> 安装常用软件
```bash
yum install -y vim wget lrzsz psmisc
``` 
至此我们就已经配置好了一个环境，接下来我们就可以安装 `hadoop` 集群了。

### 安装 `hadoop` 集群
- 软件准备：
```bash
/home/hadoop/hadoop-2.8.0.tar.gz
/home/hadoop/jdk-8u131-linux-x64.tar.gz
```
- 新建 `hadoop` 用户组和 `hadoop` 用户：
```bash
groupadd hadoop
useradd hadoop -groot -Ghadoop
```
- 安装并配置 `jdk`：
 1. 解压：
```bash
tar zxvf /home/hadoop/jdk-8u131-linux-x64.tar.gz -C /opt
```
 2. 编辑 `/etc/profile`：
```bash
export JAVA_HOME=/opt/jdk1.8.0_131
export PATH=$PATH:$JAVA_HOME/bin
```
- 配置 `ssh` 免密钥方式登录：
```bash
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```
- 安装 `hadoop`：
> 其实 `hadoop` 安装时比较简单的；跟 `java` 一样，我们需要做的只是解压和配置环境变量。而 `hadoop` 配置的话是比较复杂的，我们首先来安装个单机版的。
 1. 解压：
```bash
tar zxvf /home/hadoop/hadoop-2.8.0.tar.gz -C /opt
```
 2. 编辑 `/etc/profile`：
```bash
export HADOOP_HOME=/opt/hadoop-2.8.0
export PATH=$PATH:$JAVA_HOME/bin:$HADOOP_HOME/bin
```
 3. 接下来就是修改配置文件了，主要修改的地方有3个（hadoop-env.sh,core-site.xml,hdfs-site.xml）：
```bash
# hadoop-env.sh
export JAVA_HOME=/opt/jdk1.8.0_131

# core-site.xml
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://localhost:9000</value>
    </property>
</configuration>

# hdfs-site.xml
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>
    <property>
        <name>dfs.datanode.data.dir</name>
        <value>/home/hadoop/namenode</value>
    </property>
    <property>
        <name>dfs.datanode.data.dir</name>
        <value>/home/hadoop/datanode</value>
    </property>
</configuration>
```
 4. 格式化 `namenode` 并启动 `hadoop`：
```bash
hdfs namenode -format
$HADOOP_HOME/sbin/hdfs-dfs.sh
```
 5. 查看 `java` 进程，验证是否启动成功：
```bash
jps
12579 Jps
12436 SecondaryNameNode
12140 NameNode
12271 DataNode
```
> 到此为止，我们的单机版 `hadoop` 已经安装成功了，我们可以通过 `http://192.168.1.204:50070` 来访问查看。
- 配置 `yarn` 资源管理器：

 1. 修改配置文件：
> 资源管理器配置主要涉及到2个文件（mapred-site.xml，yarn-site.xml）：
```bash
# mapred-site.xml
<configuration>
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
</configuration>

# yarn-site.xml
<configuration>
    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
    <property>
        <name>yarn.nodemanager.env-whitelist</name>
      <value>JAVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR,CLASSPATH_PREPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_MAPRED_HOME</value>
    </property>
</configuration>
```
 2. 启动 `yarn` 资源管理器：
```bash 
$HADOOP_HOME/sbin/start-yarn.sh
```
 3. 查看 `java` 进程，验证是否启动成功：
```bash
jps
12436 SecondaryNameNode
12804 ResourceManager
12919 NodeManager
12140 NameNode
13213 Jps
```
> 到此为止，我们的 `yarn` 资源管理器也配置好了，我们可以通过 `http://192.168.1.204:8088` 来访问查看。