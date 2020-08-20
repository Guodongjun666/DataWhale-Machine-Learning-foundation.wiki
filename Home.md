Welcome to the DataWhale-Machine-Learning-foundation wiki!
# 一、逻辑回归理论
Logistic 回归的本质是：假设数据服从这个分布，然后使用极大似然估计做参数的估计。
## 1.1 Logistic 分布
Logistic 分布是一种连续型的概率分布，其分布函数和密度函数分别为：
![](https://github.com/Guodongjun666/DataWhale-Machine-Learning-foundation/blob/master/QQ%E6%88%AA%E5%9B%BE20200820091509.png)
Logistic 分布是由其位置和尺度参数定义的连续分布。Logistic 分布的形状与正态分布的形状相似，但是 Logistic 分布的尾部更长，所以我们可以使用 Logistic 分布来建模比正态分布具有更长尾部和更高波峰的数据分布。在深度学习中常用到的Sigmoid函数就是Logistic的分布函数在μ=0，γ=1的特殊形式。
## 1.2 Logistic 回归
考虑二分类问题，给定数据集
![](https://github.com/Guodongjun666/DataWhale-Machine-Learning-foundation/blob/master/%E5%85%AC%E5%BC%8F2.png?raw=true)