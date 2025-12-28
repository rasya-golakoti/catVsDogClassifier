## Dataset
This project uses the Kaggle Cats vs Dogs dataset.

Download link:
https://www.kaggle.com/datasets/salader/dogs-vs-cats

After downloading, place the dataset in:
dataset/
  ├── training_set/
  └── test_set/

## Models
This repository contains training and inference code.
Trained model files are not uploaded due to size limitations.

To reproduce results:
1. Download dataset
2. Run training script
3. Saved model will be generated locally

## Single Image Prediction

To test on a custom image:
```bash
python test.py path/to/image.jpg
python test.py dataset/single_prediction/cat_or_dog_1.jpg
python test.py dataset/single_prediction/cat_or_dog_2.jpg
