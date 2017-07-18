- ### 普通方式（这样会导致每写一条数据，都会创建一个connection）
```scala
sparkStream.foreachRDD { rdd =>
  rdd.foreach { record =>
    val connection = createNewConnection()
    connection.send(record)
    connection.close()
  }
}
```
- ### partition（一个RDD分区创建一个连接）
```scala
sparkStream.foreachRDD { rdd =>
  rdd.foreachPartition { partitionOfRecords =>
    val connection = createNewConnection()
    partitionOfRecords.foreach(record => connection.send(record))
    connection.close()
  }
}
```
- ### 连接池（多个RDD之间可以用重用）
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
