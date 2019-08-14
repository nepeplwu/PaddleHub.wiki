PaddleSeg提供了 `训练`/`评估`/`预测(可视化)`/`模型导出` 等四个功能的使用脚本。四个脚本都支持通过不同的Flags来开启特定功能，也支持通过Options来修改默认的[训练配置]()。四者的使用方式非常接近，如下：

```shell
# 训练
python pdseg/train.py ${FLAGS} ${OPTIONS}
# 评估
python pdseg/eval.py ${FLAGS} ${OPTIONS}
# 预测/可视化
python pdseg/vis.py ${FLAGS} ${OPTIONS}
# 模型导出
python pdseg/export_model.py ${FLAGS} ${OPTIONS}
```

## FLAGS

|FLAG|支持脚本|用途|默认值|备注|
|-|-|-|-|-|
|--cfg|ALL|配置文件路径|None||
|--use_gpu|train/eval/vis|是否使用GPU进行训练|False||
|--use_mpio|train/eval|是否使用多线程进行IO处理|False|打开该开关会占用一定量的CPU内存，但是可以提高训练速度。PS：windows平台下不支持该功能|
|--use_tbx|train|是否使用tensorboardX记录训练数据|False||
|--log_steps|train|训练日志的打印周期（单位为step）|10||
|--debug|train|是否打印debug信息|False||
|--tbx_log_dir|train|tensorboardX的日志路径|None||
|--do_eval|train|是否在保存模型时进行效果评估|False||
|--vis_dir|vis|保存可视化图片的路径|"visual"||
|--also_save_raw_results|vis|是否保存原始的预测图片|False||

## OPTIONS

详见`pdseg/utils/config.py`

## 使用示例
下面通过一个简单的示例，说明如何使用PaddleSeg提供的预训练模型进行finetune。我们选择基于COCO数据集预训练的deeplabv3+ mobilenet模型作为pretrained模型，在cityscapes数据集上进行finetune。
### 下载预训练模型
```shell
# 下载预训练模型
wget https://bj.bcebos.com/v1/paddleseg/deeplabv3plus_coco_bn_init.tgz
# 解压缩到当前路径下
tar xvzf deeplabv3plus_coco_bn_init.tgz
```
### 下载cityscape数据集
```shell
# 下载cityscapes数据集
wget https://paddleseg.bj.bcebos.com/dataset/cityscapes.tar
# 解压缩到当前路径下
tar xvf cityscapes.tar
```
### Finetune
接着开始Finetune，为了方便体验，我们在configs目录下放置了cityscapes的一些相应配置。我们选择两张GPU进行训练，并且指定总BATCH_SIZE为8（平分到每张卡上的BATCH_SIZE为4）。
```
export CUDA_VISIBLE_DEVICES=0,1
python pdseg/train.py --cfg configs/cityscapes.yaml \
                      --use_gpu \
                      --do_eval \
                      --use_tbx \
                      --tbx_log_dir train_log
                      BATCH_SIZE 4 \
                      TRAIN.PRETRAINED_MODEL \
                      DATASET.DATA_DIR 
```

### 训练过程可视化
当打开do_eval和use_tbx两个开关后，我们可以通过TensorBoard查看训练的效果
```shell
tensorboard --logdir train_log
```

### 模型评估
训练完成后，我们可以通过eval.py来评估模型效果。由于我们设置的训练EPOCH数量为300，保存间隔为10，因此一共会产生30个定期保存的模型，加上最终保存的模型，一共有31个模型。我们选择最后保存的模型进行效果的评估：
```shell
python pdseg/eval.py --use_gpu TEST.TEST_MODEL xxxx
```

### 模型预测/可视化
我们通过vis.py来评估模型效果。选择最后保存的模型进行效果的评估：
```shell
python pdseg/vis.py --use_gpu TEST.TEST_MODEL xxxx
```

### 模型导出
当确定模型效果满足预期后，我们需要通过export_model.py来导出一个可用于部署到服务端预测的模型：
```shell
python pdseg/exort_model.py
```