在PaddleHub中，Task代表了一个fine-tune的任务。任务中包含了执行该任务相关的Program、数据Reader、运行配置、Feed列表等内容。PaddleHub将这些数据的通用处理流程都进行了封装，提供了BasicTask，用户可以便捷的继承该Task，实现自己所需的功能

**组网相关**
1

**环境变量**
2

## 事件消息
###  `_build_env_start_event`
当需要进行一个新的运行环境构建时，该事件被触发。

### 示例
```python
...
def _build_env_start_event(self):
    logger.info("Start to build env {}".format(self.phase))
...
```

###  `_build_env_start_event`
当一个新的运行环境构建完成时，该事件被触发。
### 示例
```python
...
def _build_env_end_event(self):
    logger.info("End of build env {}".format(self.phase))
...
```

###  `_eval_start_event`
当开始一次评估时，该事件被触发。

### 示例
```python
...
def _eval_start_event(self):
    logger.info("Evaluation on {} dataset start".format(self.phase))
...
```