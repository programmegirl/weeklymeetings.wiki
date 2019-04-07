# What is Kafka?
Kafka由Scala和Java编写，是一个高吞吐的分布式的消息系统。在整个 Hadoop 的生态圈里，Kafka 是一款非常特殊的软件，Kafka 和其他的大数据平台都不同，它的主要目的不是数据的存储或者处理，而是用来做数据交换的。

目前Kafka已经被很多公司应用在实际的业务中，并且与许多数据处理框架相结合，比如Hadoop，Spark等。Kafka最早是由LinkedIn公司开发的，作为其自身业务消息处理的基础，后LinkedIn公司将Kafka捐赠给Apache，现在已经成为Apache的一个顶级项目。

在实际的业务需求中，我们需要处理各种各样的消息，比如Page View，日志，请求等，那么一个好的消息系统应该拥有哪些功能呢？
拥有消息发布和订阅的功能，类似于消息队列或者企业消息传送系统；
能存储消息流，并具备容错性；
能够实时的处理消息；
以上3点是作为一个好的消息系统的最基本的能力。


# Kafka核心组件
*broker：kafka集群由多个kafka实例组成，每个实例(server)称为broker。一个broker可以容纳多个topic。一个broker通常就是一台物理机器。每个broker会给自己分配一个唯一的broker id。broker集群是通过zookeeper集群管理的。
*Topic：消息根据Topic进行归类，可以理解为一个队列。
*Producer：消息生产者，就是向kafka broker发消息的客户端。
*Consumer：消息消费者，就是从kafka broker接收消息的客户端。
*Stream Processor：it's also a kind of client, consumer is also producer.
*Zookeeper：依赖集群保存meta信息。


# broker的策略
## 消息的顺序问题
在某些业务场景下，需要消息的顺序不能乱：发送顺序和消费顺序要严格一致。而在kafka中，同一个topic，被分成了多个partition，这多个partition之间是互相独立的。  
之所以要分成多个partition，是为了提高并发度，多个partition并行的进行发送/消费，但这却没有办法保证消息的顺序问题。  
一个解决办法是，一个topic只用一个partition，但这样很显然限制了灵活性。  
还有一个办法就是，所有发送的消息，用同一个key，这样同样的key会落在一个partition里面。  

## 消息的刷盘机制
我们都知道，操作系统本身是有page cache的。即使我们用无缓冲的io，消息也不会立即落到磁盘上，而是在操作系统的page cache里面。操作系统会控制page cache里面的内容，什么时候写回到磁盘。在应用层，对应的就是fsync函数。  
我们可以指定每条消息都调用一次fsync存盘，但这会降低性能，也增大了磁盘IO。也可以让操作系统去控制存盘。

## 消息的不重不漏 - Exactly Once
一个完美的消息队列，应该做到消息的“不重不漏”，这里面包含了4重语义： 
* 消息不会重复存储； 
* 消息不会重复消费； 
* 消息不会丢失存储； 
* 消息不会丢失消费。
先说第1个：重复存储。发送者发送一个消息之后，服务器返回超时了。那请问，这条消息是存储成功了，还是没有呢?  
要解决这个问题：发送者需要给每条消息增加一个primary key，同时服务器要记录所有发送过的消息，用于判重。很显然，要实现这个，代价很大
重复消费：上面说过了，要避免这个，消费者需要消息confirm。但同样，会引入其他一些问题，比如消费完了，发送confirm的时候，挂了怎么办？ 一个消息一直处于已发送，但没有confirm状态怎么办？  
丢失存储：这个已经解决  
丢失消费：同丢失存储一样，需要confirm。  


# Broker & Topic
broker：kafka集群由多个kafka实例组成，每个实例(server)称为broker。一个broker通常就是一台物理机器。每个broker会给自己分配一个唯一的broker id。  
Topic：message根据Topic进行归类，可以理解为一个队列。一个broker可以容纳多个topic。


# Producer & Topic/Partition: 
How are the messages from Producer allocated to partitions?  
One topic has multiple partitions.   
When Producer send one message to topic，Producer must identify target topic. Partition is optional. If Producer identifies partition, Topic sender(分区器) will send message to target partition. If Producer doesn't identify partion, topic sender will allocate one partition for this message using its one algorithms.  
要说明的是，每个消息在topic里只会存在于一个partition中，也就是说不同partition里的消息都是不一样的。
