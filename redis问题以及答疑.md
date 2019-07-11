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

* **redis的过期策略和内存淘汰策略**

* **讲讲memcache，它和redis的内存管理的区别**

* **有哪些redis的优化**

* **redis的集群是如何同步数据的**

* **redis的线程模型是什么**

* **redis主从复制的机制和原理**
