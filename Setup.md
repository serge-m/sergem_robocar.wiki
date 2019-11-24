# Possible issues

## load_img from keras or Pillow load empty (black) image
Script for reproducing:
```python
from keras_preprocessing.image.utils import load_img, img_to_array

from io import BytesIO
import numpy as np

from PIL import Image, ImageFile

ImageFile.LOAD_TRUNCATED_IMAGES = False

with open("za.jpg", "rb") as f:
    d = f.read()
p = load_img(BytesIO(d))
print(p.getdata()[0])
```

Prints `(0,0,0)` - black pixel

**Solution**
update pillow. Version 6.1.0 doesn't work
Version 6.2.1 works
 
