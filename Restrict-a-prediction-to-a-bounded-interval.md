You can use `clip`. For example if you use the layers API
```python
z = Sequential([ Dense(500), Dense(200), Dense(4), clip(Placeholder(), 0, 224) ])
```
will create a deep network with four outputs whose predictions are limited in the interval [0,224]. This could be used to predict bounding boxes for images of size 224 x 224.