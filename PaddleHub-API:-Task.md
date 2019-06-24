# Task

在PaddleHub中，Task代表了一个fine-tune的任务。任务中包含了执行该任务相关的Program、数据Reader、运行配置、Feed列表等内容。PaddleHub提供了一些常见任务的Task，每种Task都有自己特有的组网方式以及提供了对应的度量指标，用于适应用户的不同需求，如果这些Task不支持您的特定需求，您也可以通过继承hub.BasicTask来实现自己的任务，具体请查看[自定义Task]()

### Class `hub.BasicTask`
```python
hub.BasicTask(
    feed_list,
    data_reader,
    main_program=None,
    startup_program=None,
    config=None):
```
基础的Task类，封装了finetune、eval、finetune_and_eval、predict等基础接口以及事件的回调机制。该类无法直接使用，需要继承实现特定接口

**参数**
> * feed_list (list): 待feed变量的名字列表
> * data_reader: 提供数据的Reader
> * main_program (fluid.Program): 存储了模型计算图的Program，如果未提供，则使用fluid.default_main_program()
> * startup_program (fluid.Program): 存储了模型参数初始化op的Program，如果未提供，则使用fluid.default_startup_program()
> * config ([RunConfig]()): 运行配置

**返回**

`BasicTask`


### Class `hub.ImageClassifierTask`
通用的分类任务Task，继承自[BasicTask]()，该Task基于输入的特征，添加一个或多个全连接层来创建一个分类任务用于finetune，度量指标为准确率，损失函数为交叉熵Loss。

```python
hub.ImageClassifierTask(
    feature,
    num_classes,
    feed_list,
    data_reader,
    startup_program=None,
    config=None,
    hidden_units=None):
```

**参数**
> * feature (fluid.Variable): 
> * num_classes (int): 分类任务的类别数量
> * feed_list (list): 待feed变量的名字列表
> * data_reader: 提供数据的Reader
> * startup_program (fluid.Program): 存储了模型参数初始化op的Program，如果未提供，则使用fluid.default_startup_program()
> * config ([RunConfig]()): 运行配置
> * hidden_units (list): 所有隐藏单元使用ReLU激活函数

**返回**

`ClassifierTask`

**示例**

[图像分类](https://github.com/PaddlePaddle/PaddleHub/blob/develop/demo/image-classification/img_classifier.py)


### Class `hub.TextClassifierTask`
文本分类任务Task，继承自[BasicTask]()，该Task基于输入的特征，添加一个Dropout层，以及一个或多个全连接层来创建一个文本分类任务用于finetune，度量指标为准确率，损失函数为交叉熵Loss。
```python
hub.TextClassifierTask(
    feature,
    num_classes,
    feed_list,
    data_reader,
    startup_program=None,
    config=None,
    hidden_units=None):
```

**参数**
> * feature (fluid.Variable): 
> * num_classes (int): 分类任务的类别数量
> * feed_list (list): 待feed变量的名字列表
> * data_reader: 提供数据的Reader
> * startup_program (fluid.Program): 存储了模型参数初始化op的Program，如果未提供，则使用fluid.default_startup_program()
> * config ([RunConfig]()): 运行配置
> * hidden_units (list): 所有隐藏单元使用ReLU激活函数

**返回**

`TextClassifierTask`

**示例**

[文本分类](https://github.com/PaddlePaddle/PaddleHub/blob/develop/demo/text-classification/text_classifier.py)

### Class `hub.SequenceLabelTask`
序列标注Task，继承自[BasicTask]()，该Task基于输入的特征，添加一个全连接层来创建一个序列标注任务用于finetune，度量指标为F1，损失函数为交叉熵Loss。
```python
hub.SequenceLabelTask(
    feature,
    max_seq_len,
    num_classes,
    feed_list,
    data_reader,
    startup_program=None,
    config=None):
```

**参数**
> * feature (fluid.Variable): 
> * num_classes (int): 分类任务的类别数量
> * feed_list (list): 待feed变量的名字列表
> * data_reader: 提供数据的Reader
> * startup_program (fluid.Program): 存储了模型参数初始化op的Program，如果未提供，则使用fluid.default_startup_program()
> * config ([RunConfig]()): 运行配置

**返回**

`SequenceLabelTask`

**示例**

[序列标注](https://github.com/PaddlePaddle/PaddleHub/blob/develop/demo/sequence-labeling/sequence_label.py)

### Class `hub.MultiLabelClassifierTask`
多标签分类Task，继承自[BasicTask]()，该Task基于输入的特征，添加一个或多个全连接层来创建一个多标签分类任务用于finetune，度量指标为多个标签的平均AUC，损失函数为多个标签的平均交叉熵。
```python
hub.MultiLabelClassifierTask(
    feature,
    num_classes,
    feed_list,
    data_reader,
    startup_program=None,
    config=None,
    hidden_units=None):
```

**参数**
> * feature (fluid.Variable): 
> * num_classes (int): 分类任务的类别数量
> * feed_list (list): 待feed变量的名字列表
> * data_reader: 提供数据的Reader
> * startup_program (fluid.Program): 存储了模型参数初始化op的Program，如果未提供，则使用fluid.default_startup_program()
> * config ([RunConfig]()): 运行配置

**返回**

`MultiLabelClassifierTask`

**示例**

[多标签分类](https://github.com/PaddlePaddle/PaddleHub/blob/develop/demo/multi-label-classification/multi_label_classifier.py)