There are a few "gotchas" with models trained on images. At this point the transformations are not part of the model so subtracting the mean has to be done manually. Assuming that 
* during training you subtracted 128 from all channels
* you saved your model with 
* the image you want to predict on is "foo.jpg"
```python
save_model(z,"mycnn.dnn")
```
then you can do the following
```python
import PIL
import numpy as np

z = load_model("mycnn.dnn")
pic = np.array(Image.open("foo.jpg"), dtype=np.float32).T - 128
predictions =  np.squeeze(z.eval({z.arguments[0]:pic}))
top_class = np.argmax(predictions)
```