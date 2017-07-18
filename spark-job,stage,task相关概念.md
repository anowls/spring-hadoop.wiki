1. ### 普通方式（这样会导致每写一条数据，都会创建一个connection）
```scala
sparkStream.foreachRDD { rdd =>
  rdd.foreach { record =>
    val connection = createNewConnection()
    connection.send(record)
    connection.close()
  }
}
```
2. ### partition 方式
```scala
sparkStream.foreachRDD { rdd =>
  rdd.foreachPartition { partitionOfRecords =>
    val connection = createNewConnection()
    partitionOfRecords.foreach(record => connection.send(record))
    connection.close()
  }
}
```
3. ### 连接池重用
```scala
sparkStream.foreachRDD { rdd =>
  rdd.foreachPartition { partitionOfRecords =>
    val connection = ConnectionPool.getConnection() // ConnectionPool是一个静态的,延迟初始化的连接池
    partitionOfRecords.foreach(record => connection.send(record))
    ConnectionPool.returnConnection(connection)  // 返回到池中 以便别人使用  
  }
}
```
参考博客：[http://www.thebigdata.cn/HBase/15023.html](http://www.thebigdata.cn/HBase/15023.html)
