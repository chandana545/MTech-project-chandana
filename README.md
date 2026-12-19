# Step 1: Import required libraries

import numpy as np
import pandas as pd
import matplotlib
import seaborn as sns
import cv2
import sklearn
import tensorflow as tf
import torch

# Step 2: Connect Google Drive

from google.colab import drive
drive.mount('/content/drive')

# Step 3: Print library versions

print("NumPy Version:", np.__version__)
print("Pandas Version:", pd.__version__)
print("Matplotlib Version:", matplotlib.__version__)
print("Seaborn Version:", sns.__version__)
print("OpenCV Version:", cv2.__version__)
print("Scikit-learn Version:", sklearn.__version__)
print("TensorFlow Version:", tf.__version__)
print("PyTorch Version:", torch.__version__)

print("Setup Completed Successfully!")
