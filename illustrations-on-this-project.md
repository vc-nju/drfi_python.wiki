# PART ONE  
## 各种描述子的解释(用于计算Saliency Score)
### **_Regional contrast descriptor_**:29维的特征向量
#### 特征向量中每个特征值的计算方法
![](https://github.com/vc-nju/drfi_python/blob/master/contrast_descriptor.png)

**Nm**: 当前Segmentation图中所有区域的数目

**αj**: 用来描述不规则区域的形状(defined as the normalized area of the region Rj?)

**ωij**: 对空间位置的权重,用来衡量Ri和Rj的相对位置,计算公式如下:



1. 
