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