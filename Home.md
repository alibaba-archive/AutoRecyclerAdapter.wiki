
AutoRecyclerAdapter
===============

>我在写大量重复RecyclerView.Adapter的时候，发现我的大部分时间都花在写重复，机械式的if与else，不论是getItemViewType，onCreateViewHolder，onBindViewHolder还是setSpanSizeLookup的getSpanSize，都充斥着大量的if与else。

>写重复的代码一直困扰着我。。。

>一天，我决定把关于RecyclerView.Adapter使用到的if与else都干掉，达到自动化配置的效果