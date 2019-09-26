* **如何防止缓存穿透和雪崩**
1. 缓存雪崩(节点宕机)
>>a.尽量保证整个Redis集群的高可用性<br/>
>>b.利用Redis持久化机制保存的数据尽快恢复缓存
2. 缓存穿透(大量恶意的查询缓存中不存在的key的请求)
>>a.可以用布隆过滤器
* **redis的list结构相关的操作**
>>Lpush——先进后出，在列表头部插入元素 <br/>
>>Rpush——先进先出，在列表的尾部插入元素 <br/>
>>Lrange——出栈，根据索引，获取列表元素 <br/>
>>Lpop——左边出栈，获取列表的第一个元素 <br/>
>>Rpop——右边出栈，获取列表的最后一个元素<br/>
>>ps:<br/>
>>链表的头尾元素操作，效率都非常高 <br/>
>>链表中间元素操作，效率比较低<br/>
>>pop之后，元素就不在list里面了<br/>
* **redis的数据结构有哪些，底层是如何实现的**
1. string：字符串<br/>
>>![简单动态字符串SDS **simple dynamic string**](https://github.com/chy2048/java/blob/master/images/redis_string.png)
2. list：列表
>>![双向链表](https://github.com/chy2048/java/blob/master/images/redis_list.png)
3. hash：散列表
>>![字典](https://github.com/chy2048/java/blob/master/images/redis_hash.png)
4. set：无序集合
>>底层使用了intset和hashtable两种数据结构存储，intset是数组，hashtable是张哈希表（key为set的值，value为null）数据结构和字典类型一样<br/>
>>set的底层存储intset和hashtable是存在编码转换的，使用intset存储必须满足下面两个条件，否则使用hashtable，条件如下：<br/>
>>>a.结合对象保存的所有元素都是整数值<br/>
>>>b.集合对象保存的元素数量不超过512个<br/>
5. zset：有序集合
>>![跳跃表](https://github.com/chy2048/java/blob/master/images/redis_zset.png)
* **redis的持久化方式有哪些，分别有什么优缺点**
>**rdb**
>>原理
>>>通过dump内存文件来实现数据持久化，满足条件的时候（或bgsave）的时候，会创建一个子进程进行内存快照<br/>
>>>老的dump文件会被备份或删除（save会阻塞redis，不会创建子进程）

>>优点
>>>性能好，每次写操作不需要append日志，宕机恢复数据较快

>>缺点
>>>dump文件并不是实时的，宕机后会丢失部分数据

>**aof**
>>原理
>>>通过记录redis的操作日志来实现数据持久化

>>优点
>>>相比rdb丢失数据的概率小

>>缺点<br/>
>>>每次写操作需要append日志到cache，每隔1秒通过后台的一个线程去执行一次fsync操作，影响性能<br/>
>>>aof文件可能会膨胀（但是会通过重写aof文件来缩小aof文件的大小），宕机恢复数据相比于rdb恢复慢
* **redis的过期策略策略**
1. 定时删除
使用定时器以保证过期key会尽可能快的被删除并释放内存，在过期的key较多的时候，占用cpu较高，影响吞吐<br/>
2. 惰性删除
只有在读操作的时候，才会去检查这个key是否过期，不会消耗多余的cpu，但是如果过期的key不被访问，会导致内存膨胀<br/>
3. 定期删除
每隔100ms（可以配置）抽取一定数量的key，并删除过期的key。如果设置过于频繁，则和定时删除一样，会消耗不必要的cpu资源。如果设置间隔较长，则会像惰性删除一样，占用过多的内存<br/>
**一般采用惰性删除+定期删除的策略**
* **redis的内存淘汰策略**  
通过配置redis.conf中的maxmemory这个值来开启内存淘汰功能,已使用的内存大于maxmemory则开始根据用户配置的不同淘汰策略来淘汰内存（key），从而换取一定的内存,maxmemory为0的时候表示我们对Redis的内存使用没有限制
noeviction：当内存使用达到阈值的时候，所有引起申请内存的命令会报错  
allkeys-lru：在主键空间中，优先移除最近未使用的key  
volatile-lru：在设置了过期时间的键空间中，优先移除最近未使用的key  
allkeys-random：在主键空间中，随机移除某个key  
volatile-random：在设置了过期时间的键空间中，随机移除某个key  
volatile-ttl：在设置了过期时间的键空间中，具有更早过期时间的key优先移除  
* **讲讲memcached，它和redis的内存管理的区别**

* **有哪些redis的优化**

* **redis的集群是如何同步数据的**

* **redis的线程模型是什么**

* **redis主从复制的机制和原理**
