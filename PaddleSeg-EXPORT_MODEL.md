# 模型保存
当训练完一个模型后，我们通过export_model.py来导出一个可用于部署到服务端预测的模型。使用方法如下：
```shell
python pdseg/export_model.py {$FLAGS} {$OPTS}
```

## FLAGS

|FLAG|用途|默认值|备注|
|-|-|-|-|
|cfg|配置文件路径|None||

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

### 导出模型
```shell
python pdseg/export_model.py 
```