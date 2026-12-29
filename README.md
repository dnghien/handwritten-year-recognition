# Reading Handwritten Years with a CNN-LSTM Encoder-Decoder

This project reads a four-digit year from an image of a historical handwritten record. The model combines a CNN encoder, an LSTM decoder and attention.

**Main result:** the model reads all four digits correctly in **94.53%** of 1,535 test images. The test images come from register volumes that the model never saw during training.

## Data

The project uses the digit string part of [ARDIS](https://ardisdataset.github.io/ARDIS), a dataset of handwritten digits from Swedish church records. It has 10,000 images, each labelled with a year.

**Terms of use:** the authors allow ARDIS to be used for research only, do not allow redistribution, and require credit to their paper (see [Reference](#reference)). For this reason, the images and label files are not included here. This repository contains only code and results from a non-commercial learning project. Get the data (DATASET_I, Parts I to III) from the ARDIS website.

The data is split by register volume (351 in total), so images from one volume never appear in two sets.

| Set | Images |
|---|---|
| Train | 6,702 |
| Validation | 1,763 |
| Test | 1,535 |

## Method

1. Match each image with its year from three Excel files.
2. Convert images to grayscale, resize them to 64 × 128, invert them and scale them to 0–1.
3. Apply small random shifts, rotations and zooms during training.
4. **Encoder:** three CNN blocks turn the image into 32 steps from left to right, followed by a bidirectional LSTM.
5. **Decoder:** an LSTM with attention outputs four digits, each chosen from 10 classes.
6. Train with Adam, early stopping and a learning rate that drops when validation loss stops improving.

The model has about 1.08 million parameters. Training stopped after 23 epochs, and the weights from epoch 15 were kept.

## Results on the test set

| Metric | Value |
|---|---|
| All four digits correct | 94.53% |
| 1st digit correct | 100.00% |
| 2nd digit correct | 99.80% |
| 3rd digit correct | 98.18% |
| 4th digit correct | 95.90% |
| Mean absolute error | 0.493 years |

The last digit is the hardest. The first two digits are easier because they vary little: the years in the label files run from 1891 to 1978.

## Limitations and next steps

- Years outside this range, such as the 1700s or 2000s, were not tested.
- Results come from a single split and a single random seed (42).
- Next step: review the misread images to find common causes, such as faint ink or unusual handwriting.

## How to run

The notebook was created with Python 3.10. Its comments are in Vietnamese.

```bash
pip install "tensorflow>=2.10,<2.16" "numpy<2" pandas openpyxl pillow matplotlib jupyter
```

Place the data next to the notebook with this structure:

```
enco_deco.ipynb
Data Strings/
├── Date Strings Part I/
│   ├── Part I.xlsx
│   └── Part I/        # .jpg images
├── Date Strings Part II/
│   ├── Part II.xlsx
│   └── Part II/
└── Date Strings Part III/
    ├── Part III.xlsx
    └── Part III/
```

Open `enco_deco.ipynb` and choose **Run All**. Training took about 2.5 minutes per epoch on the original machine.

## Reference

H. Kusetogullari, A. Yavariabdi, A. Cheddad, H. Grahn and J. Hall, "ARDIS: A Swedish Historical Handwritten Digit Dataset", *Neural Computing and Applications*, 2019. [doi:10.1007/s00521-019-04163-3](https://doi.org/10.1007/s00521-019-04163-3)
