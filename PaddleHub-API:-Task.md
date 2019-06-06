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


### Class `hub.ClassifierTask`
通用的分类任务Task，该Task在用户传入的特征向量上添加若干个激活函数为ReLU的全连接层，以及一个激活函数为softmax的全连接层来实现分类功能，度量指标为准确率，损失函数为交叉熵Loss。

```python
hub.ClassifierTask(
    data_reader,
    feature,
    num_classes,
    feed_list,
    startup_program=None,
    config=None,
    hidden_units=None):
```

**参数**
> * data_reader: 提供数据的Reader
> * feature (fluid.Variable): 
> * num_classes (int): 分类任务的类别数量
> * feed_list (list): 待feed变量的名字列表
> * startup_program (fluid.Program): 存储了模型参数初始化op的Program，如果未提供，则使用fluid.default_startup_program()
> * config ([RunConfig]()): 运行配置
> * hidden_units (list): 所有隐藏单元使用ReLU激活函数

**返回**

`ClassifierTask`

**示例**

```python

```

### Class `hub.ImageClassifierTask`

同[hub.ClassifierTask]()


### Class `hub.TextClassifierTask`
文本分类任务Task，该Task在用户传入的特征向量上添加了一个dropout prob为0.1的dropout层，接着添加若干个激活函数为ReLU的全连接层，以及一个激活函数为softmax的全连接层来实现分类功能，度量指标为准确率，损失函数为交叉熵Loss。
```python
hub.TextClassifierTask(
    data_reader,
    feature,
    num_classes,
    feed_list,
    startup_program=None,
    config=None,
    hidden_units=None):
```

**参数**
> * data_reader: 提供数据的Reader
> * feature (fluid.Variable): 
> * num_classes (int): 分类任务的类别数量
> * feed_list (list): 待feed变量的名字列表
> * startup_program (fluid.Program): 存储了模型参数初始化op的Program，如果未提供，则使用fluid.default_startup_program()
> * config ([RunConfig]()): 运行配置
> * hidden_units (list): 所有隐藏单元使用ReLU激活函数

**返回**

`TextClassifierTask`

**示例**

```python

```

### Class `hub.SequenceLabelTask`
序列标注Task，度量指标为F1，损失函数为交叉熵Loss。
```python
hub.SequenceLabelTask(
    feature,
    max_seq_len,
    num_classes,
    data_reader,
    feed_list,
    startup_program=None,
    config=None):
```

**参数**
> * feature (fluid.Variable): 
> * num_classes (int): 分类任务的类别数量
> * data_reader: 提供数据的Reader
> * feed_list (list): 待feed变量的名字列表
> * startup_program (fluid.Program): 存储了模型参数初始化op的Program，如果未提供，则使用fluid.default_startup_program()
> * config ([RunConfig]()): 运行配置

**返回**

`SequenceLabelTask`

**示例**

```python

```