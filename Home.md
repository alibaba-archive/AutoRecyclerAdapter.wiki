
AutoRecyclerAdapter
===============

>我在写大量重复RecyclerView.Adapter的时候，发现我的大部分时间都花在写重复，机械式的if与else，不论是getItemViewType，onCreateViewHolder，onBindViewHolder还是setSpanSizeLookup的getSpanSize，都充斥着大量的if与else。

>写重复的代码一直困扰着我。。。

>一天，我决定把关于RecyclerView.Adapter使用到的if与else都干掉，达到自动化配置的效果

如何自动化配置？
===============
------

## 1. 首先，RecyclerView.Adapter有哪些方法需要开发者去自己实现

## 2. 干掉一些RecyclerView.Adapter里的if与else

## 2-1 添加两个字段:type与spanSize

## 2-2 添加两个字段:type与spanSize后的RecyclerView.Adapter

## 3. 继续干掉一些RecyclerView.Adapter里的if与else

## 4. 最后，干掉onCreateViewHolder(ViewGroup parent, int viewType)里的if与else

## 4-1. 设计反射创建Holder对象需要的model

## 如何简单，优雅的使用？
