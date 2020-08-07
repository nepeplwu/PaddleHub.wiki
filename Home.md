```python
transforms = T.Compose(
    T.Resize(224, 224),
    T.Normalize()
)

dataset = hub.datasets.flowers(transforms=transforms)
resnet = hub.Module(name='resnet50_vd_imagenet', class_dim=dataset.class_dim)

trainer = Trainer()
trainer.train(resnet, dataset)

resnet.save_state_dict("./xxxx")
```

```python
transforms = T.Compose(
    T.Resize(224, 224),
    T.Normalize()
)

img = '/PATH/TO/IMAGE'
resnet = hub.Module(name='resnet50_vd_imagenet', class_dim=dataset.class_dim)
resnet.load_state_dict('./xxxx')

data = transforms(img)
resnet.predict(data)
```

```python
@moduleinfo(
    name='xxxx',
    version='1.0.0',
    resources=[('', '')]
)
class Layer(fluid.dygraph.Layer):
    def labels(self):
        return xxx;
```

```python
ernie = hub.Module(name='ernie')
ernie_classifier = Classifier(ernie_classifier)

ernie_classifier.
```