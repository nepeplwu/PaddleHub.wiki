# Task

在PaddleHub中，Task代表了一个Fine-tune的任务。任务中包含了执行该任务相关的Program、数据Reader、运行配置、Feed列表等内容。

PaddleHub预置了常见任务的Task，每种Task都有自己特有的组网方式以及提供了对应的度量指标，用于适应用户的不同需求。

* 任务基类
[BasicTask]()
* 图像分类任务
[ImageClassifierTask]()
* 文本分类任务
[TextClassifierTask]()
* 序列标注任务
[SequenceLabelTask]()
* 多标签分类任务
[MultiLabelClassifierTask]()

如果这些Task不支持您的特定需求，您也可以通过继承hub.BasicTask来实现自己的任务，具体请查看[自定义Task]()
