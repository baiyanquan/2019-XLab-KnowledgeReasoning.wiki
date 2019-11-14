# Translating Embeddings for Modeling Multi-relational Data 论文阅读

Table of Contents
=================

   * [Translating Embeddings for Modeling Multi-relational Data 论文阅读](#translating-embeddings-for-modeling-multi-relational-data-论文阅读)
      * [Abstract](#abstract)
      * [1. Introduction](#1-introduction)
         * [Multi-relational data](#multi-relational-data)
         * [Relationships as translations in the embedding space](#relationships-as-translations-in-the-embedding-space)
      * [2. Translation-based model](#2-translation-based-model)
      * [3. Related work](#3-related-work)
      * [4. Experiments](#4-experiments)
      * [5. Conclusion](#5-conclusion)

------

## Abstract

**研究对象：**低维稠密向量空间下的embedding entities 和 relationships of multi-relational data

**目标：**建立权威性、易于训练、少量参数、可以放到到非常庞大数据库的模型

------

## 1. Introduction

### Multi-relational data

图中的节点对应于多个(head, label, tail)形式的实体和边

- 实体head和tail存在联系label  head --label--> tail

> 例. social network analysis
>
> - 实体：members
> - 关系：friendship/social relationship links 
>
> 例. 推荐系统
>
> - 实体：users
> - 关系：buying, rating, reviewing or searching for a product 
>
> 例. Knowledge base(KBs) 如Freebase, Google Knowledge Graph or GeneOntology 
>
> - 实体：abstract concept or concrete entity of the world 
> - 关系：predicates that represent facts involving two of them 

- 可能是仅基于关系的纯结构化推理：我朋友的朋友是我的朋友
- 可能是取决于实体的推理：喜欢Star Wars IV 的人也喜欢Star Wars V ，但是他们可能不喜欢Titanic
- single-relational data会自带一些数据的描述性分析，相比于它，relational data的困难点是当前notion可能会同时involve进不同类型的实体和联系中，因此建模多关系的数据需要同时考虑所有异构关系来选择适当的模式
- **技术：**
  - **single-relational data：**user/item 聚类、矩阵分解
  - **multi-relational data：**在潜在成分（实体和联系）的代表（嵌入）上学习和实施操作

- **模型目标：**自动添加新facts，且不需要额外的知识

### Relationships as translations in the embedding space

- 实体t的embedding $\approx$ 实体h的embedding + 与关系l有关的一些向量

  - 每一个实体和联系间只有一个低维向量

- 层次关系在KB中极为常见，翻译是表示它们的自然转换

- **motivations:**

  - 等级关系在KBs中很常见，translations可以直接作为transformations去刻画他们

    > 例. 树型结构中的兄弟关系
    >
    > 节点的维度是2维
    >
    > - 每个sibling彼此邻接
    > - x-axis：高度
    > - y-axis：parent-child关系
    >
    > null translation向量代表节点间的相等关系

    

  - 一些实体间的一对一关系有不同类型

    > 国家和城市之间的capital of关系
    >
    > 由模型表示嵌入空间的translations

------

## 2. Translation-based model

- **定义：**该模型学习实体和联系的向量嵌入
  - $(h,l,t) \in set \ S$
  - entities $h,t \in E$ (the set of entities)
  - relationship $l \in L$ (the set of relationships)

- **基本思想：**$l-labeled$边的功能性联系与嵌入的translation相当

> 当$h+l$与$t$相差很大的时候，$h+l \approx t$ (t是$h+l$最近的邻居)

- **energy-based框架：**三元组的能量与$d(h+l,t)$相当
- **损失函数：**最小化训练集上margin-based的排名标准

$$
\mathcal{L}=\sum_{(h,l,t)\in S}\sum_{(h',l,t') \in S'(h,l,t)}[\gamma+d(\boldsymbol{h}+\ell, \boldsymbol{t})-d\left(\boldsymbol{h}^{\prime}+\ell, \boldsymbol{t}^{\prime}\right)]_{+}
$$

​	$[x]_+$表示x的正值部分

- **corrupted三元组：**由训练集三元组组成，头和尾各自用一个随机实体替换（不能相同）
  $$
  S_{(h, \ell, t)}^{\prime}=\left\{\left(h^{\prime}, \ell, t\right) | h^{\prime} \in E\right\} \cup\left\{\left(h, \ell, t^{\prime}\right) | t^{\prime} \in E\right\}
  $$

  损失函数训练训练集三元组的能量比训练corrupted三元组的能量高

- **优化：**

  - 随机梯度下降（在小批量模式下）
  - 实体嵌入中$L_2-norm$为1（对于以前的嵌入式方法很重要，因为它阻止了训练过程通过人为增加实体嵌入规范来使L最小化）

- **算法：**

  - **初始化：**随机procedure
    $$
    \begin{array}{l}{\ell \leftarrow \text { uniform }\left(-\frac{6}{\sqrt{k}}, \frac{6}{\sqrt{k}}\right) \text { for each } \ell \in L} \\ {\ell \leftarrow \ell /\|\ell\| \text { for each } \ell \in L} \\ {\mathrm{e} \leftarrow \text { uniform }\left(-\frac{6}{\sqrt{k}}, \frac{6}{\sqrt{k}}\right) \text { for each entity } e \in E}\end{array}
    $$

  - **迭代：**

    1. 规格化实体嵌入向量
    2. 从训练集合中取样，作为minibatch三元组
    3. 取样一个corrupted三元组
    4. 采用具有恒定学习率的梯度步骤来更新参数

    $$
    \begin{array}{l}{\mathbf{e} \leftarrow \mathbf{e} /\|\mathbf{e}\| \text { for each entity } e \in E} \\ {S_{b a t c h} \leftarrow \operatorname{sample}(S, b) / / \text { sample a minibatch of size } b} \\ {T_{b a t c h} \leftarrow \emptyset / / \text { initialize the set of pairs of triplets } \\ {for (h,l,t) \in S_batch do} \\ \qquad {\left(h^{\prime}, \ell, t^{\prime}\right) \leftarrow \text { sample }\left(S_{(h, \ell, t)}^{\prime}\right) / / \text { sample a corrupted triplet }} \\ \qquad {T_{\text {batch}} \leftarrow T_{\text {batch}} \cup\left\{\left((h, \ell, t),\left(h^{\prime}, \ell, t^{\prime}\right)\right)\right\}} \\ end  \ for \\ Update \ embeddings \ w.r.t \quad \sum_{\left((h, \ell, t),\left(h^{\prime}, \ell, t^{\prime}\right)\right) \in T_{b a t c h}} \nabla\left[\gamma+d(\boldsymbol{h}+\ell, \boldsymbol{t})-d\left(\boldsymbol{h}^{\prime}+\ell, \boldsymbol{t}^{\prime}\right)\right]_{+}}\end{array}
    $$

  - **终止条件：**算法在验证集上的性能

------

## 3. Related work



------

## 4. Experiments



------

## 5. Conclusion