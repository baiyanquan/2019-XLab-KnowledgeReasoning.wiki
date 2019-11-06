# 图数据库
图的特征：

包含节点和边

节点上有属性 (键值对)

边有名字和方向，并总是有一个开始节点和一个结束节点

边也可以有属性

## Apache Jena

最底层的是数据库，包含SQL数据库和原生数据库，其中SDB用来导入SQL数据库， TDB导入RDF三元组。

数据库之上的是内建的和外联的推理接口。

在往上的就是SPARQL查询接口。通过直接使用SPARQL语言或通过REfO等模块转换成SPARQL语言进行查询。

上方Fuseki模块，它相当于一个服务器端，我们的操作就是在它提供的端口上进行。

TDB是Jena用于存储RDF的组件，是属于存储层面的技术。在单机情况下，它能够提供非常高的RDF存储性能。目前TDB的最新版本是TDB2，且与TDB1不兼容。

Jena提供了RDFS、OWL和通用规则推理机。其实Jena的RDFS和OWL推理机也是通过Jena自身的通用规则推理机实现的。

 Fuseki是Jena提供的SPARQL服务器，也就是SPARQL endpoint。其提供了四种运行模式：单机运行、作为系统的一个服务运行、作为web应用运行或者作为一个嵌入式服务器运行。
 
### 数据导入
1.通过Fuseki的手动导入

2.通过TDB进行导入

### 查询
1.Fuseki界面查询
2.使用endpoint接口查询

Endpoint接口查询
endpoint地址

例

SPARQL Query: http://localhost:3030/music/query

SPARQL Update：http://localhost:3030/music/update


## 开源图数据库

### RDF4j
它是处理RDF数据的Java框架，使用简单可用的API来实现RDF存储。

支持SPARQL 查询和两种RDF存储机制，支持所有主流的RDF格式。

### gStore
gStore从图数据库角度存储和检索RDF知识图谱数据，
gStore支持W3C定义的SPARQL 1.1标准,包括含有Union,OPTIONAL,FILTER和聚集函数的查询; gStore支持有效的增删改操作

gStore单机可以支持1Billion(十亿)三元组规模的RDF知识图谱的数据管理任务。

## 商业图数据库介绍

### Virtuoso
智能数据， 可视化与整合。
可扩展和高性能数据管理，支持Web扩展和安全

### Allgrograph
AllegroGraph是一个现代的高性能的，支持永久存储的图数据库。
它基于Restful接入支持多语言编程。具有强大的加载速度、查询速度和高性能。

### Stardog


## 原生图数据库

### Neo4j
Neo4j是一个高性能的,NOSQL图形数据库，它将结构化数据存储在网络上而不是表中。它是一个嵌入式的、基于磁盘的、具备完全的事务特性的Java持久化引擎，但是它将结构化数据存储在网络(从数学角度叫做图)上而不是表中。Neo4j也可以被看作是一个高性能的图引擎，该引擎具有成熟数据库的所有特性。内置Cypher 查询语言。

Neo4j具有以下特性

图数据库 + Lucene索引

支持图属性

支持ACID

高可用性

支持320亿的结点,320亿的关系结点,640亿的属性
RESR API接口

D:\neo4j-community-3.5.9-windows\neo4j-community-3.5.9\bin> neo4j.bat console



### OrientDB

### Titan