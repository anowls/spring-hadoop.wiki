
- job : 所谓 `job`，就是由一个 `rdd` 的 `action` 触发的动作；可以简单的理解为，当执行一个 `rdd` 的 `action` 的时候，会生成一个 `job`。
- stage : `stage` 是一个 `job` 的组成单位，一个 `job` 会被切分成一个或一个以上的 `stage`，然后各个 `stage` 会按照执行顺序依次执行。
- task : `stage` 下的一个任务执行单元，一般来说，一个 `rdd` 有多少个 `partition`，就会有多少个 `task`，因为每一个 `task` 只是处理一个 `partition` 上的数据。

参考博客：[https://www.zybuluo.com/xiaop1987/note/76737](https://www.zybuluo.com/xiaop1987/note/76737)