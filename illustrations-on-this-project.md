# PART ONE  
## 各种描述子的解释(用于计算Saliency Score)
### **_Regional contrast descriptor_**:29维的特征向量
#### 特征向量中每个特征值的计算方法
![](https://github.com/vc-nju/drfi_python/blob/master/contrast_descriptor.png)

**Nm**: 当前Segmentation图中所有区域的数目

**αj**: 用来描述不规则区域的形状(defined as the normalized area of the region Rj?)

**ωij**: 对空间位置的权重,用来衡量Ri和Rj的相对位置,计算公式:
![](https://github.com/vc-nju/drfi_python/blob/master/wij.png)

其中
pi和pj表示Ri和Rj的中间位置,σs用来调整权重,在论文中将σs设置为1.0

**Dk(·)**: difference,Ri和Rj在相应特征下的差异,采用欧式距离或者类似于曼哈顿距离的计算公式(计算直方图时)

各个特征值的含义:

1. c1~c3: 衡量Ri中R,G,B的平均值

2. c4:      衡量Ri中RGB直方图的分布

3. c5~c7:   衡量Ri中H,S,V的平均值

4. c8:      衡量Ri中HSV直方图的分布

5. c9~c11:  衡量Ri中L* a *b的平均值
[CIELab颜色模式](https://en.wikipedia.org/wiki/CIELAB_color_space)

6. c12:     衡量Ri中L* a *b直方图的分布

7. c13~c27: 衡量Ri中LM滤波器的绝对响应值

8. c28:     衡量Ri中LM滤波器最大响应的直方图
[LM滤波器介绍](http://www.robots.ox.ac.uk/~vgg/research/texclass/filters.html)
   [LM论文](https://people.eecs.berkeley.edu/~malik/papers/MalikBLS.pdf)

9. c29:     衡量Ri中LPB特征的直方图[LPB特征介绍](https://en.wikipedia.org/wiki/Local_binary_patterns)

### **_Regional backgroundness descriptor_**:29维的特征向量
#### 特征向量中每个特征值的计算方法

![](https://github.com/vc-nju/drfi_python/blob/master/backgroundness_descriptor.png)
