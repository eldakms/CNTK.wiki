There are a few "gotchas" with models trained on images. At this point the transformations are not part of the model so subtracting the mean has to be done manually. Another issue is that PIL loads images in a different order than what was used during training and a transposition is required. 

Assuming that: 
* during training you subtracted 128 from all channels
* the image you want to predict on is "foo.jpg"
* you saved your model with 
```python
save_model(z,"mycnn.dnn")
```
then you can do the following:
```python
from cntk import load_model
from PIL import Image 
import numpy as np

z = load_model("mycnn.dnn")
pic = np.array(Image.open("foo.jpg"), dtype=np.float32) - 128
pic = np.ascontiguousarray(np.transpose(pic, (2, 0, 1)))

predictions =  np.squeeze(z.eval({z.arguments[0]:pic}))
top_class = np.argmax(predictions)
```