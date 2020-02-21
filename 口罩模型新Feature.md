# 升级到新版本

```python
# 加载pyramidbox_lite_server_mask, 如果本地Module版本不为1.1.0，则会自动升级至该版本
hub.Module(name="pyramidbox_lite_server_mask", version="1.1.0")

# 加载pyramidbox_lite_mobile_mask, 如果本地Module版本不为1.1.0，则会自动升级至该版本
hub.Module(name="pyramidbox_lite_mobile_mask", version="1.1.0")
```

# 新接口

## `module.processor.set_shrink(value)`
该方法用于设置图片的缩放比例，paddlehub默认设置为0.5
### 调用示例
```python
module = hub.Module(name="pyramidbox_lite_server_mask", version="1.1.0")
module.processor.set_shrink(0.2)
```
### 参数说明
> `value`：输入图片的缩放比例，输入值应位于区间(0 ~ 1]
### 主要影响
1. shrink值越大，则对于输入图片中的小尺寸人脸有更好的检测效果，反之则对于大尺寸人脸有更好的检测效果
2. shrink值越大，则模型计算成本越高
### 建议使用方法
建议用户根据实际应用场景调整该值，尽可能使输入图像的人脸尺寸在缩放后分布于8 ~ 130pix之间

## `module.processor.set_use_multi_scale(value)`
该方法用于设置是否开启多尺度的人脸检测，paddlehub默认关闭该选项
### 调用示例
```python
module = hub.Module(name="pyramidbox_lite_server_mask", version="1.1.0")
module.processor.set_use_multi_scale(True)
```
### 参数说明
> `value`：是否开启多尺度人脸检测
### 主要影响
1. 开启多尺度人脸检测能够更好的检测到输入图像中不同尺寸的人脸
2. 开启多尺度人脸检测会增加模型计算量，降低预测速度
### 建议使用方法
在对人脸漏检要求比较低的场景下建议开启该设置