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