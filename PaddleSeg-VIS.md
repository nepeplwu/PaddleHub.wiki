# 可视化
当训练完一个模型后，我们可以通过vis.py进行预测以及可视化，使用方法如下：
```shell
python pdseg/vis.py {$FLAGS} {$OPTS}
```

## FLAGS

|FLAG|用途|默认值|备注|
|-|-|-|-|
|use_gpu|是否使用GPU进行训练|False||
|cfg|配置文件路径|None||
|vis_dir|保存可视化图片的路径|"visual"||
|also_save_raw_results|是否保存原始的预测图片|False||
|`opts`||||

## OPTS

详见[PaddleSeg训练配置]()

## 使用示例
下面通过PaddleSeg提供的预训练模型进行模型导出操作
### 下载预训练模型
```shell
# 下载预训练模型
wget https://bj.bcebos.com/v1/paddleseg/deeplabv3plus_coco_bn_init.tgz
# 解压缩到当前路径下
tar xvzf deeplabv3plus_coco_bn_init.tgz
```

### 模型预测以及可视化
```shell
python pdseg/vis.py --use_gpu --vis_dir predict_output
```
