### hbase 系统表
> 1. hbase命名空间 `此命名空间保存了所有hbase的系统表`
```sh
hbase(main):009:0> list_namespace_tables 'hbase'
TABLE                                                                                                                                         
meta                                                                                                                                          
namespace                                                                                                                                     
2 row(s) in 0.0270 seconds
```
> 2. hbase:namespace `存储了hbase中的所有namespace的信息`
```sh
hbase(main):010:0> scan 'hbase:namespace'
ROW                                  COLUMN+CELL                                                                                              
 anowls                              column=info:d, timestamp=1497876367292, value=\x0A\x06anowls                                             
 default                             column=info:d, timestamp=1497876341454, value=\x0A\x07default                                            
 hbase                               column=info:d, timestamp=1497876341511, value=\x0A\x05hbase                                              
3 row(s) in 0.0980 seconds
```
> 3. hbase:meta `存储了hbase中所有的region的信息，包括rowkey范围，region所在的regionserver的地址`
```sh
hbase(main):011:0> scan 'hbase:meta'
ROW                                  COLUMN+CELL                                                                                              
 hbase:namespace,,1497876338557.f74a column=info:regioninfo, timestamp=1500457636266, value={ENCODED => f74a079a8a5d382f8f2d0d7581f7aeac, NAME
 079a8a5d382f8f2d0d7581f7aeac.        => 'hbase:namespace,,1497876338557.f74a079a8a5d382f8f2d0d7581f7aeac.', STARTKEY => '', ENDKEY => ''}    
 hbase:namespace,,1497876338557.f74a column=info:seqnumDuringOpen, timestamp=1500457636266, value=\x00\x00\x00\x00\x00\x00\x00\x0F            
 079a8a5d382f8f2d0d7581f7aeac.                                                                                                                
 hbase:namespace,,1497876338557.f74a column=info:server, timestamp=1500457636266, value=dev:16201                                             
 079a8a5d382f8f2d0d7581f7aeac.                                                                                                                
 hbase:namespace,,1497876338557.f74a column=info:serverstartcode, timestamp=1500457636266, value=1500457626993                                
 079a8a5d382f8f2d0d7581f7aeac.                                                                                                                
1 row(s) in 0.0290 seconds
```
***
### hbase on zookeeper
```sh
[zk: localhost:2181(CONNECTED) 0] ls /
[zookeeper, hbase]
[zk: localhost:2181(CONNECTED) 1] ls /hbase
[replication, meta-region-server, rs, splitWAL, backup-masters, table-lock, flush-table-proc, region-in-transition, online-snapshot, master, running, recovering-regions, draining, namespace, hbaseid, table]
```
> 1. replication 
```sh
[zk: localhost:2181(CONNECTED) 5] ls /hbase/replication 
[peers, rs]
[zk: localhost:2181(CONNECTED) 6] ls /hbase/replication/rs
[dev,16201,1500457626993]
[zk: localhost:2181(CONNECTED) 7] ls /hbase/replication/peers
[]
```
> 2. meta-region-server `hbase:meta`
```sh
[zk: localhost:2181(CONNECTED) 3] get /hbase/meta-region-server
�regionserver:16201��֔ěk�PBUF

dev�~�����+ 
cZxid = 0x61
ctime = Wed Jul 19 17:47:14 CST 2017
mZxid = 0x61
mtime = Wed Jul 19 17:47:14 CST 2017
pZxid = 0x61
cversion = 0
dataVersion = 0
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 56
numChildren = 0
```
> 3. rs `region server`
```sh
[zk: localhost:2181(CONNECTED) 14] ls /hbase/rs
[dev,16201,1500457626993]
```
> 4. splitWAL
```sh
[zk: localhost:2181(CONNECTED) 17] ls /hbase/splitWAL
[]
```
> 5. backup-masters
```sh
[zk: localhost:2181(CONNECTED) 19] ls /hbase/backup-masters
[]
```
> 6. table-lock
```sh
[zk: localhost:2181(CONNECTED) 21] ls /hbase/table-lock
[]
```
> 7. flush-table-proc
```sh
[zk: localhost:2181(CONNECTED) 24] ls /hbase/flush-table-proc
[abort, acquired, reached]
[zk: localhost:2181(CONNECTED) 25] ls /hbase/flush-table-proc/abort
[]
[zk: localhost:2181(CONNECTED) 27] ls /hbase/flush-table-proc/acquired
[]
[zk: localhost:2181(CONNECTED) 29] ls /hbase/flush-table-proc/reached  
[]
```
> 8. region-in-transition
```sh
[zk: localhost:2181(CONNECTED) 32] ls /hbase/region-in-transition
[]
```
> 9. online-snapshot
```sh
[zk: localhost:2181(CONNECTED) 34] ls /hbase/online-snapshot
[abort, acquired, reached]
[zk: localhost:2181(CONNECTED) 35] ls /hbase/online-snapshot/abort
[]
[zk: localhost:2181(CONNECTED) 37] ls /hbase/online-snapshot/acquired
[]
[zk: localhost:2181(CONNECTED) 39] ls /hbase/online-snapshot/reached  
[]
```
> 10. master
```sh
[zk: localhost:2181(CONNECTED) 42] ls /hbase/master
[]
[zk: localhost:2181(CONNECTED) 43] get /hbase/master
�master:1600қCi}�PBUF

dev�}�����+�}
cZxid = 0x4d
ctime = Wed Jul 19 17:47:07 CST 2017
mZxid = 0x4d
mtime = Wed Jul 19 17:47:07 CST 2017
pZxid = 0x4d
cversion = 0
dataVersion = 0
aclVersion = 0
ephemeralOwner = 0x15d5a3b4e9f0007
dataLength = 51
numChildren = 0
```
> 11. running
```sh
[zk: localhost:2181(CONNECTED) 45] ls /hbase/running 
[]
[zk: localhost:2181(CONNECTED) 44] get /hbase/running
�master:160005P
�2PBUF
Wed Jul 19 17:47:08 CST 2017
cZxid = 0x52
ctime = Wed Jul 19 17:47:08 CST 2017
mZxid = 0x52
mtime = Wed Jul 19 17:47:08 CST 2017
pZxid = 0x52
cversion = 0
dataVersion = 0
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 59
numChildren = 0
```
> 12. recovering-regions
```sh
[zk: localhost:2181(CONNECTED) 48] ls /hbase/recovering-regions
[]
```
> 13. draining
```sh
[zk: localhost:2181(CONNECTED) 50] ls /hbase/draining           
[]
```
> 14. namespace
```sh
[zk: localhost:2181(CONNECTED) 52] ls /hbase/namespace
[default, anowls, hbase]
[zk: localhost:2181(CONNECTED) 53] ls /hbase/namespace/default
[]
[zk: localhost:2181(CONNECTED) 54] get /hbase/namespace/default
�master:160000o��@s�
default
cZxid = 0x39
ctime = Wed Jul 19 17:45:53 CST 2017
mZxid = 0x6b
mtime = Wed Jul 19 17:47:16 CST 2017
pZxid = 0x39
cversion = 0
dataVersion = 2
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 34
numChildren = 0
```
> 15. hbaseid
```sh
[zk: localhost:2181(CONNECTED) 57] ls /hbase/hbaseid
[]
[zk: localhost:2181(CONNECTED) 58] get /hbase/hbaseid
�master:16000Y�$k��/�PBUF
$a206cc84-317a-45c4-987b-66a85007694e
cZxid = 0x10
ctime = Wed Jul 19 17:45:44 CST 2017
mZxid = 0x50
mtime = Wed Jul 19 17:47:08 CST 2017
pZxid = 0x10
cversion = 0
dataVersion = 1
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 67
numChildren = 0
```
> 16. table
```sh
[zk: localhost:2181(CONNECTED) 60] ls /hbase/table 
[hbase:meta, hbase:namespace]
[zk: localhost:2181(CONNECTED) 61] ls /hbase/table/hbase:meta
[]
[zk: localhost:2181(CONNECTED) 62] get /hbase/table/hbase:meta
�master:16000R�0���e�PBUF
cZxid = 0x29
ctime = Wed Jul 19 17:45:50 CST 2017
mZxid = 0x2a
mtime = Wed Jul 19 17:45:50 CST 2017
pZxid = 0x29
cversion = 0
dataVersion = 1
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 31
numChildren = 0
[zk: localhost:2181(CONNECTED) 63] ls /hbase/table/hbase:namespace
[]
[zk: localhost:2181(CONNECTED) 64] get /hbase/table/hbase:namespace
�master:16000�U�
`PBUF
cZxid = 0x30
ctime = Wed Jul 19 17:45:52 CST 2017
mZxid = 0x31
mtime = Wed Jul 19 17:45:52 CST 2017
pZxid = 0x30
cversion = 0
dataVersion = 1
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 31
numChildren = 0
```
参考文章：[http://www.jianshu.com/p/247b9cd68829](http://www.jianshu.com/p/247b9cd68829)

参考文章：[http://loveshisong.cn/%E7%82%B9%E6%BB%B4%E7%A7%AF%E7%B4%AF/2016-04-12-HBase-Shell%E5%91%BD%E4%BB%A4%E6%80%BB%E7%BB%93.html](http://loveshisong.cn/%E7%82%B9%E6%BB%B4%E7%A7%AF%E7%B4%AF/2016-04-12-HBase-Shell%E5%91%BD%E4%BB%A4%E6%80%BB%E7%BB%93.html)