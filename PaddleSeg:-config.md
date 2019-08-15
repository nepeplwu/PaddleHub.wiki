|GROUP|FIELD|含义|用途|备注|
|-|-|-|-|-|
|DATASET|DATA_DIR|数据集主目录|PaddleSeg在读取 train/eval/val/vis 等文件列表时，会将列表中的文件名与主目录拼接得到图片的绝对路径
||
||TRAIN_FILE_LIST|训练集列表|调用pdseg/train.py进行训练时，会读取该列表中的图片进行训练||
||VAL_FILE_LIST|验证集列表|调用pdseg/eval.py进行效果评估时，会读取该列表中的图片进行评估||
||TEST_FILE_LIST|测试集列表|调用pdseg/vis.py进行可视化展示时，会读取该列表中的图片进行预测||
||VIS_FILE_LIST|可视化列表|调用pdseg/train.py进行训练时，如果打开了--use_tbx开关，则在每次模型保存的时候，会读取该列表中的图片进行可视化||