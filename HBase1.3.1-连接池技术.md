> hbase-client 1.3.1废弃了HConnectionManager 推荐使用ConnectionFactory，以下就是我使用ConnectionFactory创建的一个hbase连接：
```java
Connection connection = ConnectionFactory.createConnection();
```
> 我们接下来，就看看ConnectionFactory这个类干了些什么：
```java
package org.apache.hadoop.hbase.client;
public class ConnectionFactory

public static Connection createConnection() throws IOException {
    return createConnection(HBaseConfiguration.create(), null, null);
}

public static Connection createConnection(Configuration conf, ExecutorService pool, User user) throws IOException {
    if (user == null) {
      UserProvider provider = UserProvider.instantiate(conf);
      user = provider.getCurrent();
    }
    
    return createConnection(conf, false, pool, user);
}

static Connection createConnection(final Configuration conf, final boolean managed, final ExecutorService pool, final User user) throws IOException {
    String className = conf.get(HConnection.HBASE_CLIENT_CONNECTION_IMPL,
      ConnectionManager.HConnectionImplementation.class.getName());
    Class<?> clazz = null;
    try {
      clazz = Class.forName(className);
    } catch (ClassNotFoundException e) {
      throw new IOException(e);
    }
    try {
      // Default HCM#HCI is not accessible; make it so before invoking.
      Constructor<?> constructor =
        clazz.getDeclaredConstructor(Configuration.class,
          boolean.class, ExecutorService.class, User.class);
      constructor.setAccessible(true);
      return (Connection) constructor.newInstance(conf, managed, pool, user);
    } catch (Exception e) {
      throw new IOException(e);
    }
}
```
> 我们可以看到最终是使用了ConnectionManager.HConnectionImplementation这个类：
```java
private ExecutorService getBatchPool() {
  if (batchPool == null) {
    synchronized (this) {
      if (batchPool == null) {
        this.batchPool = getThreadPool(conf.getInt("hbase.hconnection.threads.max", 256),
            conf.getInt("hbase.hconnection.threads.core", 256), "-shared-", null);
        this.cleanupPool = true;
      }
    }
  }
  return this.batchPool;
}

private ExecutorService getThreadPool(int maxThreads, int coreThreads, String nameHint,
    BlockingQueue<Runnable> passedWorkQueue) {
  // shared HTable thread executor not yet initialized
  if (maxThreads == 0) {
    maxThreads = Runtime.getRuntime().availableProcessors() * 8;
  }
  if (coreThreads == 0) {
    coreThreads = Runtime.getRuntime().availableProcessors() * 8;
  }
  long keepAliveTime = conf.getLong("hbase.hconnection.threads.keepalivetime", 60);
  BlockingQueue<Runnable> workQueue = passedWorkQueue;
  if (workQueue == null) {
    workQueue =
      new LinkedBlockingQueue<Runnable>(maxThreads *
          conf.getInt(HConstants.HBASE_CLIENT_MAX_TOTAL_TASKS,
              HConstants.DEFAULT_HBASE_CLIENT_MAX_TOTAL_TASKS));
  }
  ThreadPoolExecutor tpe = new ThreadPoolExecutor(
      coreThreads,
      maxThreads,
      keepAliveTime,
      TimeUnit.SECONDS,
      workQueue,
      Threads.newDaemonThreadFactory(toString() + nameHint));
  tpe.allowCoreThreadTimeOut(true);
  return tpe;
}
```
> hbase-client的相关参数

> hbase.client.max.total.tasks

> hbase.hconnection.threads.keepalivetime

> hbase.hconnection.threads.max

> hbase.hconnection.threads.core

> hbase.client.connection.impl
