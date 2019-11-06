# Prolog

Prolog语言是以一阶谓词逻辑为理论基础的逻辑程序设计语言，是人工智能程序设计语言族中应用最为广泛的的一种。

## Prolog的基本语句

事实 规则 目标

事实: 用来说明一个问题中已知的对象和它们之间的关系，如 妻子(姚明,叶莉) 表示 姚明 的妻子是 叶莉

规则: 用来描述事实之间的依赖关系，如 `bird(x) :- animal(x),has(x,feather)` 表示 凡是动物且有羽毛那么它是鸟

目标: 向prolog询问的问题就是程序运行的目标，如 `?- student(bill)` 表示 bill是学生吗？

Prolog "逻辑编程"（programming of Logic）的。只要给出事实和规则，它会自动分析其中的逻辑关系，然后允许用户通过查询，完成复杂的逻辑运算。

## prolog基本语法

Prolog中的`.`和C语言中的`;`一样，都是代表一段代码的结尾。

在Prolog终端输入的时候，每一个语句都是以`?-`这样两个字符开头的，它代表我们输入的程序代码其实是对Prolog系统的一个查询（问询），一旦用户输入了查询，Prolog系统会运用它的知识库来判定这个查询是真(true)是假(false).

prolog中`,`代表逻辑关系中的“且”，`;`代表逻辑关系中的“或”

writeln是prolog自定义的语句，向当前设备输出一个字符串并且换行。这个语句为真。

prolog每一行都代表一个子句（clause）。带有`:-`的子句叫规则（rule），不带有`:-`的子句叫事实(fact)。

另外，在Prolog中以小写英文字母开头的名称称为原子(atom)，原子是常量，它的值不变，以大写英文字母为开头的名称称为变量。

### 常量和变量

小写字母开头的字符串，就是常量；大写字母开头的字符串，就是变量。

匿名变量“`_`”。

```
?- write(abc).
abc
true.

?- write(Abc).
_3386
true.
```
上面代码中，abc是常量，输出就是自身；Abc是变量，输出就是该变量的值。

### 关系和属性

两个对象之间的关系，使用括号表示。比如，jack 的朋友是 peter:
```
friend(jack, peter).
```

注意，jack 的朋友是 peter，不等于 peter 的朋友是 jack。如果两个人都认为对方是朋友，要写成:
```
friend(jack, peter).
friend(peter, jack).
```

如果括号里面只有一个参数，就表示对象拥有该属性.
```
male(jack).
```
jack 是男性.

### 规则

规则是推理方法，即如何从一个论断得到另一个论断。

规则+`:-`+条件

规则：
```
friend(X, Y) :- friend(Y,X).
```
所有朋友关系都是相互的。

上面代码中，`X`和`Y`都是大写，表示这是两个变量。符号:-表示推理关系，含义是只要右边的表达式`friend(Y, X)`为true，那么左边的表达式`friend(X, Y)`也为true。因此，根据这条规则，`friend(jack, peter)`就可以推理得到`friend(peter, jack)`。

如果一条规则取决于多个条件同时为true，则条件之间使用逗号分隔。
```
mother(X, Y) :- child(Y,X), female(X).
```
上面代码中，`X`是`Y`的母亲`（mother(X, Y)）`取决于两个条件：`Y`是`X`的小孩，`X`必须是女性。只有这两个条件都为true，`mother(X, Y)`才为true。

如果一条规则取决于某个条件为false，则在条件之前加上`\+`表示否定。
```
onesidelove(X, Y) :- loves(X, Y), \+ loves(Y,X).
```
X和Y不是同一个变量`X/=Y`。
```
brother(X,Y):-father(Z,X),father(Z,Y),male(X),male(Y),X/=Y.
```

### 查询
`?-`开头输入查询语句

#### 脚本：
```
friend(john, julia).
friend(john, jack).
friend(julia, sam).
friend(julia, molly).
```
#### 查询：

```
?- friend(john, jack). #true
```
```
?- friend(john, sam). #false
```

listing():列出所有朋友关系
```
?- listing(friend).
```

查询john的朋友
```
?- friend(john, Who). #Who是变量名。任意的变量名都可以，只要首字母为大写。
```
```
Who = julia ;
Who = jack.
```

#### 脚本：
```
room(kitchen).
room(office).
room(hall). 
room('dining room').
room(cellar). 
door(office, hall).
door(kitchen, office).
door(hall, 'dining room').
door(kitchen, cellar).
door('dining room', kitchen).

location(desk, office).
location(apple, kitchen). 
location(flashlight, desk). 
location('washing machine', cellar).
location(nani, 'washing machine').
location(broccoli, kitchen).
location(crackers, kitchen).
location(computer, office).

edible(apple).
edible(crackers).
tastes_yucky(broccoli).
here(kitchen). room(kitchen).
room(office).
room(hall). 
room('dining room').
room(cellar). 

location(desk, office).
location(apple, kitchen). 
location(flashlight, desk). 
location('washing machine', cellar).
location(nani, 'washing machine').
location(broccoli, kitchen).
location(crackers, kitchen).
location(computer, office).

```

#### 查询：

```
?- room(X).
```
由于变量可能和多个条目匹配，Prolog允许你察看其他的绑定值。在每次Prolog的回答后输入“；”，可以让Prolog继续查询。下面的例子可以找到所有的房间。“；”是用户输入的。

```
X = kitchen ;
X = office ;
X = hall ; 
X = 'dining room' ;
X = cellar ;
no 
```
no表示找不到更多的答案。

一个变量：
```
?- location(Thing, kitchen).
```
```
Thing = apple ;
Thing = broccoli ; 
Thing = crackers ;
no 

```
两个变量：
```
?- location(Thing, Place).
```
```
Thing = desk 
Place = office ;

Thing = apple
Place = kitchen ;

Thing = flashlight 
Place = desk ;

...
no 
```

复杂查询：

寻找满足条件的X，条件是：X在厨房里，并且X能吃:
```
?- location(X, kitchen), edible(X).
```
```
X = apple ;
X = crackers ;
no
```
找房间R，使得从厨房到房间R有门相连，并且把房间R中的物品T(这里是房间R的所有物品）也找出来。”
```
?- door(kitchen, R), location(T,R).
```
```
R = office
T = desk ;
R = office
T = computer ;
R = cellar
T = ‘washing machine’ ;
no
```

### 内部函数

和其他的程序语言一样，Prolog也提供了一些基本的输入输出函数。


#### write/1
此谓词被调用时永远是成功的，并且它可以把它的参数作为字符串输出到屏幕上。当回溯时，它永远是失败，所以回溯是不会把已经写到屏幕上的字符又给删除的。
#### nl/0
此谓词没有参数，和write一样，从Call端口调用时总是成功的，从Redo端口回溯时总是失败的，它的作用是在屏幕上输出一个回车符。
#### tab/1
此谓词的参数是一个整数，它的作用是输出n个空格，n为它的参数。其控制流程与上面两个相同。
#### fail
引起自动的回溯

以前我们是靠使用’;'来进入目标的Redo端口的，并且变量的值的输出是靠解释器完成的。现在有了上面几个内部谓词，我们就可以靠I/O谓词来显示变量的值，靠fail谓词来引起自动的回溯。

下面我们要编写一个较复杂的查询，它能够找到所有厨房里能够吃的东西，并把它们列出来。而不是像以前那样需要人工输入’;’。

#### 查询：

```
?- location(X, kitchen), write(X) ,nl, fail.
```
```
apple
broccoli
crackers
no
```

单步调试过程:
```
Goal: location(X, kitchen), write(X), nl, fail.
1 CALL location(X, kitchen)
1 EXIT (2) location(apple, kitchen)
2 CALL write(apple)
apple
2 EXIT write(apple)
3 CALL nl
3 EXIT nl
4 CALL fail
4 FAIL fail
3 REDO nl
3 FAIL nl
2 REDO write(apple)
2 FAIL write(apple)
1 REDO location(X, kitchen)
1 EXIT (6) location(broccoli, kitchen)
2 CALL write(broccoli)
broccoli
2 EXIT write(broccoli)
3 CALL nl
3 EXIT nl
4 CALL fail
4 FAIL fail
3 REDO nl
3 FAIL nl
2 REDO write(broccoli)
2 FAIL write(broccoli)
1 REDO location(X, kitchen)
1 EXIT (7) location(crackers, kitchen)
2 CALL write(crackers) crackers
2 EXIT write(crackers)
3 CALL nl
3 EXIT nl
4 CALL fail
4 FAIL fail
3 REDO nl
3 FAIL nl
2 REDO write(crackers)
2 FAIL write(crackers)
1 REDO location(X, kitchen)
1 FAIL location(X, kitchen)
no
```

#### cut
人工地控制回溯过程。使用符号`！`来表示。

Cut能够有效地剔除一些多余的搜索。如果在cut处产生回溯，它会自动地失败，而不去进行其它的选择。

事实：
```
data(one). 
data(two).
data(three).
```
规则：

不用cut:
```
cut_test_a(X) :- data(X). 
cut_test_a('last clause').
```
查询：
```
?- cut_test_a(X), write(X), nl, fail. 
```
```
one
two
three 
last clause
no
```

使用cut:
```
cut_test_b(X) :- data(X), !. 
cut_test_b('last clause').
```
查询：
```
?- cut_test_b(X), write(X), nl, fail. 
```
```
one 
no 
```
规则：
```
cut_test_c(X,Y) :- data(X), !, data(Y). 
cut_test_c('last clause'). 
```
查询：
```
?- cut_test_c(X,Y), write(X-Y), nl, fail.
```
```
one - one 
one - two 
one - three 
no
```


#### 复杂数据类型

```
functor(arg1,arg2,...) 
```
例：
```
object(candle, red, small, 1).
object(apple, red, small, 1).
object(apple, green, small, 1).
object(table, blue, big, 50). 
```
脚本：
```
location_s(object(candle, red, small, 1), kitchen).
location_s(object(apple, red, small, 1), kitchen). 
location_s(object(apple, green, small, 1), kitchen).
location_s(object(table, blue, big, 50), kitchen). 
```

查询：
```
?- location_s(X, kitchen). 
```
```
X = object(candle, red, small, 1) ;
X = object(apple, red, small, 1) ;
X = object(apple, green, small, 1) ;
X = object(table, blue, big, 50) ;
no
```
查询：
```
?- location_s(object(X, red, S, W), kitchen).
```
```
X = candle 
S = small
W = 1 ;

X = apple
S = small 
W = 1 ;

no
```

如果不关心大小和重量，可以使用下面的询问，其中变量‘_’是匿名变量。
```
?- location_s(object(X, red, _, _), kitchen). 
```
```
X = candle ;
X = apple ;
no
```

# Datalog
Datalog的语法是Prolog的子集；但是Datalog的语义与Prolog不同。

Prolog程序里的事实和规则的出现顺序决定了执行结果。很可能两条规则的出现顺序对换，程序就陷入死循环。Datalog程序对事实和规则的出现顺序不做要求，两条规则的出现顺序对换，执行结果仍然是一样的。

Datalog 作为一种基于逻辑的数据查询语言,受到编程语言Prolog 的启发,可以实现对数据库的演绎推理。即可以从数据库显示表示的事实中推理出未直接存入的新数据或新信息,以构成内涵数据库。这些新数据或新信息实际上隐含在显示表示的外延数据库之中。

## Datalog 语法

原子（atom） 

    p(t1,t2,...,tn)
    p是谓词，n是目数，ti是项
    例如has_child(x,y)
规则（rule） 
Datalog的规则包括如下三部分的内容：

（1）规则头H

（2）蕴含符号`<-`/ `:-` ? （可以读为if，蕴含表明的是一种逻辑关系，而不是一种运算符号） 

（3）规则体，即一个或多个子目标B1,B2,…,Bn，各子目标之间相当于AND连接。

规则的含义描述为：检查规则中变量的所有可能的取值，当这些变量使规则体中所有子目标均为真时，规则头为真。

    H:-B1,B2,...,Bm
    has_child(X, Y) :−has_son(X, Y)
事实(Fact) 

    F(c1,c2,...cn):-
    没有体部且没有变量的规则
    例如：has_child(Alice,Bob):-
    
Datalog程序是规则的集合：

    has_child(X, Y) : −has_son(X, Y).
    has_child(Alice, Bob) : −

## Datalog 查询

Datalog 中的查询是一个或多个规则聚集。如果规则头部只有一个关系出现,那么,就认为该关系的值
是查询的答案。如果规则头部有多个关系,那么这些关系中的一个是查询的答案,而其它关系在答案定义
中起辅助作用。

`?-`

与Prolog不同，Datalog程序的语句可以任何顺序声明。此外，对有限集的 Datalog查询保证会终止，因此Datalog没有Prolog的cut运算符。这使Datalog成为一种完全声明性的语言。

与Prolog相反，Datalog不允许使用复杂的术语作为谓词的参数，例如`p（1，2）`是允许的，但`p（f（1），2）`是不允许的。







