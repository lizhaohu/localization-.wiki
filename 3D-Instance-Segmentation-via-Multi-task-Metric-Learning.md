```cpp
ETH的论文，2019 cvpr 
主要是生成3d实力地图。  
输入为稠密3d点，输出为分割之后的地图点。  
首先在3d点级别对体素进行分类（训练两个特征1:local feature便是整个体素的feature 2:物理方向，目的是为了对体素进行归类）  
完成上述之后，使用mean shift对上述两个feature进行归类，得到instanse的分割结果。  

```