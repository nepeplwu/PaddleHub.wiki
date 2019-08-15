|GROUP|FIELD|含义|备注|
|-|-|-|-|
|DATASET|DATA_DIR|数据集主目录，PaddleSeg在读取 train/eval/val/vis 等文件列表时，会将列表中的文件名与主目录拼接得到图片的绝对路径||
||TRAIN_FILE_LIST|训练集列表，调用`pdseg/train.py`进行训练时，会读取该列表中的图片进行训练||
||VAL_FILE_LIST|验证集列表，调用`pdseg/eval.py`进行效果评估时，会读取该列表中的图片进行评估||
||TEST_FILE_LIST|测试集列表，调用`pdseg/vis.py`进行可视化展示时，会读取该列表中的图片进行预测||
||VIS_FILE_LIST|可视化列表，调用`pdseg/train.py`进行训练时，如果打开了--use_tbx开关，则在每次模型保存的时候，会读取该列表中的图片进行可视化||
||NUM_CLASSES|类别数量，构建网络所需|数据集中的label标注必须为0 ~ NUM_CLASSES - 1|
||IMAGE_TYPE|图片类型|支持`rgb`、`rgba`、`gray`三种格式|
||SEPARATOR|文件列表中，用于分隔输入图片和标签图片的分隔符||
||IGNORE_INDEX|忽略的像素标签值|通过指定该标签，可以忽略特定标签值在loss和指标中的计算|
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||

# `DATA_DIR`

数据集主目录，PaddleSeg在读取 train/eval/val/vis 等文件列表时，会将列表中的文件名与主目录拼接得到图片的绝对路径

## 所需脚本
* pdseg/train.py 
* pdseg/eval.py
* pdseg/vis.py

## 关联配置
* [TRAIN_FILE_LIST](#TRAIN_FILE_LIST)
* [VAL_FILE_LIST](#VAL_FILE_LIST)
* [TEST_FILE_LIST](#TEST_FILE_LIST)
* [VIS_FILE_LIST](#VIS_FILE_LIST)

# `TRAIN_FILE_LIST`

训练集列表，调用`pdseg/train.py`进行训练时，会读取该列表中的图片进行训练

## 所需脚本
* pdseg/train.py 

## 关联配置
* [DATA_DIR](#DATA_DIR)

# `VAL_FILE_LIST`

验证集列表，调用`pdseg/eval.py`进行效果评估时，会读取该列表中的图片进行评估

## 所需脚本
* pdseg/eval.py 

## 关联配置
* [DATA_DIR](#DATA_DIR)

# `TEST_FILE_LIST`

测试集列表，调用`pdseg/vis.py`进行可视化展示时，会读取该列表中的图片进行预测

## 所需脚本
* pdseg/vis.py 

## 关联配置
* [DATA_DIR](#DATA_DIR)

# `VIS_FILE_LIST`

可视化列表，调用`pdseg/train.py`进行训练时，如果打开了--use_tbx开关，则在每次模型保存的时候，会读取该列表中的图片进行可视化

## 所需脚本
* pdseg/train.py 

## 关联配置
* [DATA_DIR](#DATA_DIR)