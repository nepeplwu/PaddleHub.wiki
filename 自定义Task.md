在PaddleHub中，Task代表了一个fine-tune的任务。任务中包含了执行该任务相关的Program、数据Reader、运行配置、Feed列表等内容。PaddleHub将这些数据的通用处理流程都进行了封装，提供了BasicTask，用户可以便捷的继承该Task，实现自己所需的功能

## 组网事件

## 运行事件
###  `_build_env_start_event`
```python
_build_env_start_event(self)
```
当需要进行一个新的运行环境构建时，该事件被触发。通过继承实现该函数，用户可以在一个环境开始构建前进行对应操作，例如写日志

### 示例
```python
def _build_env_start_event(self):
    logger.info("Start to build env {}".format(self.phase))
```

###  `_build_env_end_event`
```python
_build_env_end_event(self)
```
当一个新的运行环境构建完成时，该事件被触发。通过继承实现该函数，用户可以在一个环境构建结束后进行对应操作，例如写日志
### 示例
```python
def _build_env_end_event(self):
    logger.info("End of build env {}".format(self.phase))
```

###  `_eval_start_event`
当开始一次评估时，该事件被触发。通过继承实现该函数，用户可以在开始一次评估操作前进行对应操作，例如写日志
```python
_eval_start_event(self)
```

### 示例
```python
def _eval_start_event(self):
    logger.info("Evaluation on {} dataset start".format(self.phase))
```
###  `_eval_end_event`
当结束一次评估时，该事件被触发。通过继承实现该函数，用户可以在完成一次评估操作后进行对应操作，例如计算运行速度
```python
_eval_end_event(
    self,
    run_states)
```
> `run_states`: 一个list对象，list中的包含了一系列的[RunState]评估过程的状态数据。详见[RunState]()

### 示例
```python
def _eval_end_event(self, run_states):
    run_step = 0
    for run_state in run_states:
        run_step += run_state.run_step

    run_time_used = time.time() - run_states[0].run_time_begin
    run_speed = run_step / run_time_used
    logger.info("[%s dataset evaluation result] [step/sec: %.2f]" %
        (self.phase, run_speed))
```

##环境变量