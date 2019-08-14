# 训练
在PaddleSeg中，我们通过pdseg目录下的train.py脚本进行训练。
```shell
python pdseg/train.py ${FLAGS} ${OPTS}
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

## OPTS

详见[PaddleSeg训练配置]()

## 使用示例
下面会通过一个简单的示例，说明如何使用PaddleSeg提供的预训练模型进行finetune。我们选择基于COCO数据集预训练的deeplabv3+ mobilenet模型作为pretrained模型，在cityscapes数据集上进行finetune
### 下载预训练模型
### 下载cityscape数据集
### 查看使用配置
### Finetune