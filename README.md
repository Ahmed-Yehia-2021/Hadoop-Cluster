# Hadoop High Availability Cluster with Docker

A production-style Apache Hadoop cluster running in Docker containers with **HDFS High Availability**, **YARN High Availability**, **ZooKeeper-based automatic failover**, and **fault-tolerant distributed storage and computation**.

---

## 📌 Overview

This project demonstrates how to build a highly available Hadoop cluster using Docker containers. The architecture separates coordination services from computation services to improve scalability, reliability, and fault tolerance.

The cluster includes:

* HDFS High Availability
* YARN High Availability
* ZooKeeper quorum
* JournalNodes for metadata synchronization
* Automatic failover using ZKFC
* Docker-based deployment
* Startup automation scripts
* Fault-tolerant architecture

---

## 🏗️ Cluster Architecture

### HDFS High Availability

The cluster uses dual NameNodes:

* `node01` → Active NameNode
* `node02` → Standby NameNode

Metadata synchronization is managed through JournalNodes distributed across three nodes.

ZooKeeper coordinates automatic failover between the NameNodes.

### YARN High Availability

The ResourceManager is configured in Active/Standby mode:

* `node01` → Standby ResourceManager
* `node02` → Active ResourceManager

If the active ResourceManager fails, the standby instance automatically takes over.

### Quorum-Based Coordination

ZooKeeper and JournalNodes run on three separate nodes to maintain quorum consistency.

This guarantees:

* Safe failover procedures
* Consistent metadata replication
* Prevention of split-brain scenarios
* High cluster availability

---

## 🚀 Features

* ✅ HDFS High Availability
* ✅ YARN High Availability
* ✅ Automatic Failover
* ✅ Dockerized Hadoop Cluster
* ✅ ZooKeeper Coordination
* ✅ JournalNode Quorum
* ✅ Fault Tolerance
* ✅ Cluster Startup Automation
* ✅ Production-Style Architecture

---

## 🖥️ Technologies Used

* Apache Hadoop 3.3.6
* Apache ZooKeeper 3.8.3
* Docker
* Linux Bash Scripting
* HDFS
* YARN
* ZKFC (ZooKeeper Failover Controller)

---

## 📂 Cluster Nodes

| Node   | Role                                      |
| ------ | ----------------------------------------- |
| node01 | Active NameNode / Standby ResourceManager |
| node02 | Standby NameNode / Active ResourceManager |
| node03 | ZooKeeper + JournalNode                   |
| node04 | DataNode                                  |
| node05 | DataNode                                  |

---

## ⚙️ Startup Script

The cluster startup process is automated using a Bash script.

```bash
#!/bin/bash

# Disable Git Bash path conversion for Docker commands
export MSYS_NO_PATHCONV=1

echo "1. Starting SSH on all 5 nodes..."
for i in {1..5}; do
    docker exec node0$i service ssh start
done

echo "2. Starting ZooKeeper Quorum on nodes 1, 2, and 3..."
for i in {1..3}; do
    docker exec node0$i /shared/apache-zookeeper-3.8.3-bin/bin/zkServer.sh start
done

echo "Waiting 5 seconds for ZooKeeper to hold its election..."
sleep 5

echo "3. Starting HDFS..."
docker exec node01 /shared/hadoop-3.3.6/sbin/start-dfs.sh

echo "4. Starting YARN..."
docker exec node01 /shared/hadoop-3.3.6/sbin/start-yarn.sh

echo "Hadoop Cluster is fully online and ready for action!"
```

---

## 🔄 Automatic Failover

Failover is fully automated using:

* ZooKeeper
* ZKFC
* JournalNodes

If the active NameNode fails:

1. ZooKeeper detects the failure
2. Standby NameNode is promoted automatically
3. HDFS remains accessible without manual intervention

---

## 🛠️ Challenges & Solutions

### 1. NameNodes Remaining in Standby State

#### Problem

Both NameNodes remained in standby mode after cluster startup.

#### Cause

ZooKeeper was started after the NameNodes.

#### Solution

Start services in the following order:

1. SSH
2. ZooKeeper
3. HDFS
4. YARN

---

### 2. Failover Fencing Problem

#### Problem

The standby NameNode did not become active after failover.

#### Cause

Docker networking caused `sshfence` failures during the fencing process.

#### Solution

Added a fallback fencer in `hdfs-site.xml`.

### Before

```xml
<property>
    <name>dfs.ha.fencing.methods</name>
    <value>sshfence</value>
</property>
```

### After

```xml
<property>
    <name>dfs.ha.fencing.methods</name>
    <value>
        sshfence
        shell(/bin/true)
    </value>
</property>
```

The fallback command allows failover to proceed even if SSH fencing reports warnings.

---

### 3. Hadoop Commands Not Found

#### Problem

Commands such as `hadoop` and `hdfs` were not recognized.

#### Solution

Add Hadoop environment variables to `.bashrc`.

```bash
export HADOOP_HOME=/shared/hadoop-3.3.6
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
```

---

### 4. YARN Web Interface Redirect Issue

#### Problem

The YARN UI redirected to Docker internal hostnames that the host machine could not resolve.

Example:

```text
http://node02:8088
```

#### Solution

Create a Windows port forwarding rule:

```powershell
netsh interface portproxy add v4tov4 listenaddress=127.0.0.1 listenport=8088 connectaddress=127.0.0.1 connectport=8082
```

Also add the following entry to the hosts file:

```text
127.0.0.1 node02
```

---

## 📊 Fault Tolerance

The cluster can tolerate failures of:

* NameNode
* ResourceManager
* ZooKeeper node
* JournalNode
* One or more DataNodes

without shutting down the entire system.

---

## 🧪 Example Hadoop Commands

### Create Directory

```bash
hadoop fs -mkdir /test
```

### List HDFS Files

```bash
hadoop fs -ls /
```

### Remove Directory

```bash
hadoop fs -rmdir /test
```

### Run MapReduce Job

```bash
hadoop jar mr_max_temperature.jar \
mr.example.MaxTemperatureMapperReducer \
/test_dir/1901_1910.psv \
/output/test1
```

---

## 📄 License

This project is for educational and learning purposes.
