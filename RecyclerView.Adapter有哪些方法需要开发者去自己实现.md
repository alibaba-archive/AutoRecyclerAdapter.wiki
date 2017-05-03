## 1. 首先，RecyclerView.Adapter有哪些方法需要开发者去自己实现

* getItemViewType方法，为Adapter区分多种Holder类型的标记。
* onCreateViewHolder方法，为Adapter创建多种Holder对象。创建多种类型依赖getItemViewType方法。
* onBindViewHolder方法，为Adapter的多种Holder对象设置数据。
* getItemCount方法，为Adapter设置条目个数。

### 一种标准的RecyclerView.Adapter作为范例:

```java

	public class StandardMultiAdapter extends RecyclerView.Adapter {
	
	public static final int SPAN_SIZE = 10;
	
	private static final int TYPE_ZHAO = 1000;
	private static final int TYPE_QIAN = 1001;
	private static final int TYPE_SUN = 1002;
	private static final int TYPE_LI = 1003;
	private static final int TYPE_ZHOU = 1004;
	private static final int TYPE_WU = 1005;
	private static final int TYPE_ZHENG = 1006;
	
	private List<Object> data = new ArrayList<>();
```

**getItemViewType(int position)**

```java

	@Override public int getItemViewType(int position) {
	Object object = data.get(position);
	if (object instanceof ZhaoBean) {
	  return TYPE_ZHAO;
	} else if (object instanceof QianBean) {
	  return TYPE_QIAN;
	} else if (object instanceof SunBean) {
	  return TYPE_SUN;
	} else if (object instanceof LiBean) {
	  return TYPE_LI;
	} else if (object instanceof ZhouBean) {
	  return TYPE_ZHOU;
	} else if (object instanceof WuBean) {
	  return TYPE_WU;
	} else if (object instanceof ZhengBean) {
	  return TYPE_ZHENG;
	}
	return TYPE_ZHENG;
	}
```

**onCreateViewHolder(ViewGroup parent, int viewType)**

```java

	@Override public RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
	if (viewType == TYPE_ZHAO) {
	  return new BannerHolder(
	      LayoutInflater.from(parent.getContext()).inflate(R.layout.item_banner, parent, false));
	} else if (viewType == TYPE_QIAN) {
	  return new TypeAHolder(
	      LayoutInflater.from(parent.getContext()).inflate(R.layout.item_type_a, parent, false));
	} else if (viewType == TYPE_SUN) {
	  return new TypeBHolder(
	      LayoutInflater.from(parent.getContext()).inflate(R.layout.item_type_b, parent, false));
	} else if (viewType == TYPE_LI) {
	  return new TypeCHolder(
	      LayoutInflater.from(parent.getContext()).inflate(R.layout.item_type_c, parent, false));
	} else if (viewType == TYPE_ZHOU) {
	  return new TypeDHolder(
	      LayoutInflater.from(parent.getContext()).inflate(R.layout.item_type_d, parent, false));
	} else if (viewType == TYPE_WU) {
	  return new TypeEHolder(
	      LayoutInflater.from(parent.getContext()).inflate(R.layout.item_type_e, parent, false));
	} else if (viewType == TYPE_ZHENG) {
	  return new TypeFHolder(
	      LayoutInflater.from(parent.getContext()).inflate(R.layout.item_type_f, parent, false));
	}
	return new TypeFHolder(
	    LayoutInflater.from(parent.getContext()).inflate(R.layout.item_type_f, parent, false));
	}
```

**onBindViewHolder(RecyclerView.ViewHolder holder, int position)**

```java

  @Override public void onBindViewHolder(RecyclerView.ViewHolder holder, int position) {
    Object object = data.get(position);
    int viewType = getItemViewType(position);

    if (viewType == TYPE_ZHAO) {
      ((BannerHolder) holder).bind(position, (ZhaoBean) object);
    } else if (viewType == TYPE_QIAN) {
      ((TypeAHolder) holder).bind(position, (QianBean) object);
    } else if (viewType == TYPE_SUN) {
      ((TypeBHolder) holder).bind(position, (SunBean) object);
    } else if (viewType == TYPE_LI) {
      ((TypeCHolder) holder).bind(position, (LiBean) object);
    } else if (viewType == TYPE_ZHOU) {
      ((TypeDHolder) holder).bind(position, (ZhouBean) object);
    } else if (viewType == TYPE_WU) {
      ((TypeEHolder) holder).bind(position, (WuBean) object);
    } else if (viewType == TYPE_ZHENG) {
      ((TypeFHolder) holder).bind(position, (ZhengBean) object);
    }
  }
```


**getItemCount()**

```java

	@Override public int getItemCount() {
	return data == null ? 0 : data.size();
	}
```


**setSpanSizeLookup的getSpanSize(int position)** 为了方便我也写到Adapter里了:

```java

	public int getSpanSize(int position) {
	int viewType = getItemViewType(position);
	
	if (viewType == TYPE_ZHAO) {
	  return SPAN_SIZE;
	} else if (viewType == TYPE_QIAN) {
	  return SPAN_SIZE / 5;
	} else if (viewType == TYPE_SUN) {
	  return SPAN_SIZE;
	} else if (viewType == TYPE_LI) {
	  return SPAN_SIZE / 2;
	} else if (viewType == TYPE_ZHOU) {
	  return SPAN_SIZE / 5;
	} else if (viewType == TYPE_WU) {
	  return SPAN_SIZE;
	} else if (viewType == TYPE_ZHENG) {
	  return SPAN_SIZE / 2;
	}
	return SPAN_SIZE;
	}
```

**PS：可能有上面写法的一些疑问：**

1.为什么Adapter使用的List泛型为Object？


>为了让Adapter代码达到简洁，position与model一一对应，达到万物皆对象的形式。意思是想要添加新的holder，必须往List添加model。object类型的model需要时在类型转换。


2.Adapter使用了List泛型为Object，会出现类型转换异常吗？


>只要add的顺序正确，类型转换时根据position进行的，应该都不会出现错误。**数据存储顺序决定视图呈现顺序。**


3.在getItemViewType中使用instanceof进行获取viewType，若出现相同的model而viewType不同呢？

>是的，上面代码是有这个问题。解决的话只能在model里添加区分viewType的字段，**添加新字段作为区分类型的形式。**

4.为什么要在Adapter中实现getSpanSize这样的方法？

>setSpanSizeLookup的getSpanSize本身是对position对应的Holder进行类似权重的设置，Adapter是控制Holder的地方，写在Adapter很符合逻辑。



如果对上面较为标准的RecyclerView.Adapter写法不存在疑问了，接下来我们来**尝试干掉一些if与else**
