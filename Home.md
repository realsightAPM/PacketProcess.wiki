Welcome to the PacketProcess wiki!


pyshark 解析数据包 -> kafka-> 一秒内的数据包数据合并统计（java）

pyshark 需要配置内容：
对于每种协议要读取哪些字段
哪些字段可以标示一个数据包

java合并数据包部分需要配置的字段：
需要实现的类：每种协议的数据包对应的合并类
能唯一标示一个会话的字段

python部分主要负责处理数据包

java部分负责数据包与应用的对应以及数据包的合并

