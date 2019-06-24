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