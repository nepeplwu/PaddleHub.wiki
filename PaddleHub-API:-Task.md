# Task

在PaddleHub中，Task代表了一个fine-tune的任务。任务中包含了执行该任务相关的Program、数据Reader、运行配置、Feed列表等内容。PaddleHub提供了一些常见任务的Task，每种Task都有自己特有的组网方式以及提供了对应的度量指标，用于适应用户的不同需求，如果这些Task不支持您的特定需求，您也可以通过继承hub.BasicTask来实现自己的任务，具体请查看[自定义Task]()

### Class `hub.ImageClassifierTask`
通用的分类任务Task，继承自[BasicTask]()，该Task基于输入的特征，添加一个或多个全连接层来创建一个分类任务用于finetune，度量指标为准确率，损失函数为交叉熵Loss。

