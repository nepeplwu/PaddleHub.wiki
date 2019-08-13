# 训练
在PaddleSeg中，我们通过pdseg目录下的train.py脚本进行训练

## 使用示例

`单卡训练`
```shell
export CUDA_VISIBLE_DEVICES=0
python pdseg/train.py --cfg configs/cityscape.yaml BATCH_SIZE 2
```

`多卡训练`
```shell
export CUDA_VISIBLE_DEVICES=0,1
python pdseg/train.py --cfg configs/cityscape.yaml BATCH_SIZE 4
```

``
```shell
export CUDA_VISIBLE_DEVICES=0,1
python pdseg/train.py --cfg configs/cityscape.yaml BATCH_SIZE 4
```

## FLAGS
train.py支持以下FLAG

|FLAG|用途|默认值|备注|
|-|-|-|-|
|use_gpu|是否使用GPU进行训练|False||
|use_mpio|是否使用多线程进行IO处理|False|windows平台下不支持该功能|
|cfg|配置文件路径|None||
|use_tbx|是否使用tensorboardX记录训练数据|False||
|log_steps|训练日志的打印周期（单位为step）|10||
|debug|是否打印debug信息|False||
|tbx_log_dir|tensorboardX的日志路径|None||
|do_eval|是否在保存模型时进行效果评估|False||
|`opts`||||

# 评估

## 使用示例

## FLAGS

|FLAG|用途|默认值|备注|
|-|-|-|-|
|use_gpu|是否使用GPU进行训练|False||
|use_mpio|是否使用多线程进行IO处理|False|windows平台下不支持该功能|
|cfg|配置文件路径|None||
|`opts`||||

# 可视化

## 使用示例

## FLAGS

|FLAG|用途|默认值|备注|
|-|-|-|-|
|use_gpu|是否使用GPU进行训练|False||
|cfg|配置文件路径|None||
|vis_dir|保存可视化图片的路径|"visual"||
|also_save_raw_results|是否保存原始的预测图片|False||
|`opts`||||

## TensorBoardX使用

# 模型保存

## 使用示例

## FLAGS

|FLAG|用途|默认值|备注|
|-|-|-|-|
|cfg|配置文件路径|None||
|`opts`||||