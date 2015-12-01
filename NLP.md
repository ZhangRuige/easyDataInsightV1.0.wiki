#NLP模块设计
## 观点提取效果评估指标：
主要使用recall、precision、F-score三个指标来判断。下面介绍三个指标的定义
先定义几个符号。
对文本进行一次观点提取结果，可以分为以下几个类型。

      A：结果中发现的正确的观点数

      B：结果中发现的错误的观点数

      C：结果中未发现的正确的观点数

      M：结果中发现的观点数

      N：文本中存在的观点数
显然 M=A+B,N=A+C。
* 1.召回率/查全率(recall)

    recall用于评价文本中的观点被发现的程度。

      recall = A/N；
* 2.准确率/查准率(precision)
    precision用于评价结果中观点的准确程度。

      precision = A/M；

    一般情况下，当目标是提高recall值的时候，算法会放宽限制，达到“宁可错杀，不可放过”的目的。这种策略同时会带来precision值的下降（由于“错杀”的增加）。

    反之，如果目标是提高precision，算法会增加限制条件。这样，满足条件的结果就会大量减少，提高precision值的同时降低了recall值。
* 3.F-score

    一般情况下，注重提高recall和precision的其中一个指标，另一个指标就会相应下降，因此引入F-score作为综合判断指标。

      F-score=(2\*precision\*recall)/(precision+recall)

## NLP模块设计简介
一、整体基本架构

    如图1，整体架构由爬虫、NLP、前端三个模块组成。其中前端从Mysql读取数据，爬虫和NLP则是和HIVE进行数据交互。

图1：

![图1](https://github.com/ZhangRuige/easyDataInsightV1.0/blob/master/NLP/code/edi_nlp_common/images/figure01.png?raw=true)


二、NLP模块设计

    NLP模块包含训练和生产两部分。

    训练部分用于更新和完善现有的算法模型与词典，目前训练内容包括对象词词典、商品评论语料的词向量；

    生产部分用于分析计算爬取的新数据，目前包括观点提取和情感分析（其中观点提取过程包含了简单的情感分析，待完善）。

    图2-4展示了目前整个NLP模块的流程和之间的联系。

    词典扩充属于训练部分，需要用到词向量来过滤CRF模型得到的结果。

    词向量计算属于训练部分，需要从hive获取原始评论语料。

    文本挖掘属于生产部分，可以得到挖掘出的观点句位置、观点所属类别和观点对应的情感倾向。

    观点提取过程是目前使用的观点句发现方法。属于基于规则匹配的方法，其中每个词语类型判定的方法是使用词典查询匹配的方法（优点是准确率，缺点是效率，技术难点是词典的维护）。

    *观点树用于保存提取到的观点的信息，构造观点树的依据是观点提取规则。

    *解析观点树可以获得全部观点。

* 观点提取部分：

    1.输入评论文本

    2.分词、词性标注等处理

    3.根据规则建树

    4.根据树提取观点（生成完备的观点对象，计算一些属性如观点对象分类）

    5.得到观点

* 新词扩充部分：

    1.输入评论文本，以及对应的评论对象位置（保存在hive中）

    2.解析数据，生成格式符合CRF训练集的数据，并切块供交叉验证

    3.调用CRF++工具训练CRF模型，并交叉标注整个集合，汇总CRF模型标注的新词作为候选集

    4.去重，并用w2v相似度过滤新词候选集，得到最终结果

    5.更新词典

图2：

![图2](https://github.com/ZhangRuige/easyDataInsightV1.0/blob/master/NLP/code/edi_nlp_common/images/figure02.png?raw=true)

图3：

![图3](https://github.com/ZhangRuige/easyDataInsightV1.0/blob/master/NLP/code/edi_nlp_common/images/figure03.png?raw=true)

图4：

![图4](https://github.com/ZhangRuige/easyDataInsightV1.0/blob/master/NLP/code/edi_nlp_common/images/figure04.png?raw=true)

## 新词发现效果1.0

对测试数据集（1000余条评论，700余个观点）使用CRF模型+w2v过滤的方法，发现新词结果如下：
* 相似度阈值取0.5时

结果：色彩/声音/外形/颜色/铃声/照片/相机/电量/开机/
* 相似度阈值取0.6时

结果：声音/外形/铃声/相机/