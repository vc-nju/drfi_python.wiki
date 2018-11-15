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

#### 各个特征值的含义:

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

区域B的含义:**伪背景区域**(pseudo-background region),表示的是这幅Segmentation图片15个像素宽的边界区域(经过调查,在MSRA-B数据集中这个区域98%的像素都属于真正的背景区域),把它作为区域衡量Ri背景程度的参考标准

**D(·)**: difference,区域Ri和区域B在相应特征下的差异,采用欧式距离或者类似于曼哈顿距离的计算公式(计算直方图时)

#### 各个特征值的含义

b1~ b29的含义与c1~ c29的含义基本一致,唯一不同的是与区域Ri比较的不再是当前segmentation图中的所有区域而是伪背景区域B

### **_Regional property descriptor_**: 35维的特征向量
用来描述当前区域的外观和几何特征(外观特征如颜色、纹理等，几何特征如大小、位置等)
#### 各个特征值的含义    
可以参考[DRFI模型property特征值计算参考的文献](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=1541316&tag=1)

p1：Ri标准化后所有点x坐标的平均值

p2：Ri标准化后所有点y坐标的平均值

p3：Ri标准化后x坐标第10个百分点的值

p4：Ri标准化后y坐标第10个百分点的值

p5：Ri标准化后x坐标第90个百分点的值

p6：Ri标准化后y坐标第90个百分点的值

p7: Ri标准化后的周长

p8: Ri标准化时边界框的长宽比

p9~p11: R,G,B三个通道的方差

p12~p14: L,a,b三个通道的方差

p15~p17: H,S,V三个通道的方差

p18~p32: LM滤波器相应的方差

p33: LPB特征的方差

p34: Ri标准化后的面积

p35: 相邻区域标准化后的面积

# PART TWO
## 超像素区域（super pixel-region）和图像的过分割（oversegmentation）
在DRFI的这篇文章里，超像素区域的含义和图像分割的方法主要参考的是 [基于图的图像分割方法](http://cs.brown.edu/people/pfelzens/papers/seg-ijcv.pdf)

英文文献内容比较深，可以参考[中文阐释](https://blog.csdn.net/ttransposition/article/details/38024557)

简单总结一下:

**超像素区域**：就是很多相似区域的集合，产生的方法：将每一个像素都看成是图中的顶点，根据贪心策略构建最小生成树，树边的标准就是两个像素的相似度（如RGB颜色相似度等），这样一幅图中就可以构成一个森林

**图像的分割**：设置相似度的阈值，低于此阈值，则可以当成是同一个区域，否则就是不同区域，具体算法可以参考上述的中文阐释。通过设置M组不同的阈值，就可以产生M幅不同的分割图像

**图像的过分割**；把阈值设置为0，每个像素都可能成为一个单独的区域，将阈值设置的很小，就使得图像被划分为很多小区域。