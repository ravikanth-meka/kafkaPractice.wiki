**kafka-topics** --zookeeper localhost:2181 --list

**kafka-console-consumer** --bootstrap-server localhost:9092 --topic mynewtopic  --from-beginning

**kafka-console-consumer** --bootstrap-server localhost:9092 --topic mynewtopic  --from-beginning **--group foo**

C:\Users\Ravikanth>**kafka-consumer-groups** --bootstrap-server localhost:9092 **--group foo --describe**

_TOPIC        PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG  CONSUMER-ID                                         HOST  CLIENT-ID_ <br>
_mynewtopic     0              26            26           0    consumer-1-c5491327-a12c-468b-9c0e-070683a36635   /127.0.0.1      
 consumer-1_
