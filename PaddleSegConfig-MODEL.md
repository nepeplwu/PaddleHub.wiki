## `MODEL_NAME`

所选模型，支持`deeplabv3p` `unet` `icnet`三种模型

### 默认值

无（需要用户自己填写）

<br/>
<br/>

## `DEFAULT_NORM_TYPE`

模型所用norm类型，支持`bn` [`gn`]()

### 默认值

`bn`

<br/>
<br/>

## `DEFAULT_GROUP_NUMBER`

默认GROUP数量，仅在`DEFAULT_NORM_TYPE`为`gn`时生效

### 默认值

32

<br/>
<br/>

## `BN_MOMENTUM`

BatchNorm动量, 一般无需改动

### 默认值

0.99

<br/>
<br/>

## `DEFAULT_EPSILON`

BatchNorm计算时所用的极小值, 防止分母除0溢出，一般无需改动

### 默认值

1e-5

<br/>
<br/>

## `FP16`

是否开启FP16训练

### 默认值

False

<br/>
<br/>

## `SCALE_LOSS`

对损失进行缩放的系数

### 默认值

1.0

### 注意事项
* 启动fp16训练时，建议设置该字段为8

<br/>
<br/>
