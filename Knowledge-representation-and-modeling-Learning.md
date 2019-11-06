# 知识表示与知识建模
## 早期的知识表示方法
1.一阶谓词逻辑（First-Order Logic）
    Horn逻辑：一阶谓词逻辑的子集 has_child(a,b)
    描述逻辑：一阶谓词逻辑的可判定子集o:=<T,A>

2.产生式系统IF ..THEN...CF(置信度，知识强度)

3.框架


4.语义网络
利用节点和带标记的边结构的有向图描述事件、概念、状况、动作及客体之间的关系

### 基于语义网的知识表示框架

RDF:资源描述框架(Resource Description Framework， RDF)

    R代表页面，图片、视频等任何具有URI标识符
    D标识属性、
    F标识模型、语言和这些描述的语法。

在RDF中，知识总是以三元组的形式出现，即每一份知识都可以被分解为：(subject, predicate, object)。主谓宾

#### 图模型
RDF三元组可以看做是图模型的边和顶点

在RDF中resource和properties是以URIs的形式表示的

在RDF中，properties的值可以是literals、XML

#### RDF空白结点：
RDF允许存在匿名的资源，它可以作为连接其他非匿名资源的桥梁，此时RDF中会出现空白结点，因为这个资源不被URI表示，所以可以表示为 _:xyz。

Haofen是某一次KG讲座的讲者。
开放世界假设 ：这表示意味着CCF ADL讲座至少有一位讲者


#### 带标注的RDF
扩展RDF用来表示更多的信息，如时间、不确定性、空间、信任等

语法形式为：(s,p,o):λ(s,p,o):λ
λ是一个标志，可以是上述的扩展信息

例子：(特朗普，就职，总统)：2017年1月

#### RDF Schema（RDFS）
RDFS在RDF基础上提供了一个术语、概念等的定义方式，以及哪些属性可以应用到哪些对象上。
Class、subClass、type、Property、subPropertyOf、Domain、Range

支持推理功能：
#### OWL
Web本体语言Web Ontology Language
RDF(S)语义表达能力显得太弱，还缺少诸多常用的特征。

OWL2:OWL的最新版本

OWL2 QL:query language,基于本体的查询

基于QL的本体查询可以优化到多项式对数时间复杂度

OWL2 EL:概念术语描述,推理而设计


OWL2 RL:为高效推理设计的本体语言(推理针对的是实例数据)

#### SPARQL
RDF查询语言

可以针对不同的数据集撰写复杂的连接，支持主流的图数据库。
与SQL很相似，定义了OPTIONAL、FILTER、UNION、FROM等关键字，同时它支持嵌套查询，基于规则的查询
可跨库查询

变量,RDF中的资源,以“?”或者“$”指示


#### Json-LD
基于JSON表示和传输互联数据

JSON-LD的语法和JSON兼容

#### RDFa
(Resource Description Framework in attributes)网页标记语言

#### HTML5 Microdata
在网页标记标记语言嵌入机器可读的属性数据


RDF语义模型——关系显示定义

关系模型——关系隐式声明




