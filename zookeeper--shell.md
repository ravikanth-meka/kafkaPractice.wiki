**C:\Users\Ravikanth>zookeeper-shell localhost:2181** <br>
Connecting to localhost:2181 <br>
Welcome to ZooKeeper!<br>
JLine support is disabled<br>

WATCHER::<br>

WatchedEvent state:SyncConnected type:None path:null<br>
ls /consumers<br>
[]<br>
ls consumer<br>
Command failed: java.lang.IllegalArgumentException: Path must start with / character<br>
ls consumers<br>
Command failed: java.lang.IllegalArgumentException: Path must start with / character<br>
ls /consumers<br>
[]<br>
ls /consumer-groups<br>
Node does not exist: /consumer-groups<br>
ls /<br>
[cluster, controller_epoch, controller, brokers, zookeeper, admin, isr_change_notification, consumers, <br>log_dir_event_notification, latest_producer_id_block, config]<br>
ls /controller<br>
[]<br>
ls /brokers<br>
[ids, topics, seqid]<br>
ls /id<br>
Node does not exist: /id
ls /ids<br>
Node does not exist: /ids<br>
ls /brokers/ids<br>
[0]<br>
ls /brokers/topics<br>
[mynewtopic, mynewtopic--from-beginning, __consumer_offsets]<br>
ls /brokers/seqid<br>
[]<br>
ls /zookeeper<br>
[quota]<br>
ls /admin<br>
[delete_topics]<br>
ls /consumers<br>
[]<br>
ls /config<br>
[changes, clients, brokers, topics, users]<br>
ls /config/topics<br>
[mynewtopic, mynewtopic--from-beginning, __consumer_offsets]<br>
ls /config/users<br>
[]<br>