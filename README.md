<div align="center">

# BERT-CRF-DANN

**跨领域方面词抽取研究**

![Aspect Term Extraction](https://img.shields.io/badge/Aspect_Term_Extraction-8B4E16?style=flat-square)
![Domain Adaptation](https://img.shields.io/badge/Domain_Adaptation-9A3412?style=flat-square)
![SemEval 2014](https://img.shields.io/badge/SemEval_2014-5C4A33?style=flat-square)

[研究问题](#研究问题) · [数据集](#数据集) · [标注字段](#标注字段)

</div>

## 研究问题

在餐厅评论里学会找出「服务」这样的评价对象后，模型能否把这种能力迁移到笔记本电脑评论，找出「电池续航」之类的方面词？项目名称里的 BERT、CRF 和 DANN 分别对应文本编码、序列标签解码和领域对抗学习。

> [!NOTE]
> 当前默认分支是实验数据归档，保存餐厅和笔记本电脑两个领域的训练集与测试集。

## 数据集

| 领域 | 划分 | 句子数 | 文件 |
| --- | --- | ---: | --- |
| 笔记本电脑 | 训练 | 3,045 | [`Laptop_Train_v2.xml`](data/Laptop_Train_v2.xml) |
| 笔记本电脑 | 测试 | 800 | [`Laptops_Test_Gold.xml`](data/Laptops_Test_Gold.xml) |
| 餐厅 | 训练 | 3,041 | [`Restaurants_Train_v2.xml`](data/Restaurants_Train_v2.xml) |
| 餐厅 | 测试 | 800 | [`Restaurants_Test_Gold.xml`](data/Restaurants_Test_Gold.xml) |

## 标注字段

`aspectTerm` 记录方面词（`term`）、情感极性（`polarity`）和它在英文评论里的字符起止位置（`from`、`to`）。文件名里的 `Gold` 表示测试集带有人工参考标注。 [SemEval-2014 Task 4 论文](https://aclanthology.org/S14-2004/)
