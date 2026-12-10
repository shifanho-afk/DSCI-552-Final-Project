# DSCI 552 Final Project
## Transfer Learning for Image Classification

Author: Shifan Hou

This project classifies images into seven categories: buildings, desert, forest, glacier, mountain, sea, and street.

## Methods

- Use 20% of each training class for validation.
- Resize images to 224 × 224.
- Apply training data augmentation.
- Use ImageNet-pretrained ResNet50, ResNet101, EfficientNetB0, and VGG16 with frozen pretrained layers.
- Train replacement classification heads for 20 epochs and retain the weights with the lowest validation error.
- Report training, validation, and test macro Precision, Recall, F1, and one-vs-rest AUC.

ResNet101 is used in place of the ResNet100 listed in the assignment.

## Data and Model Checkpoints

The dataset (`data/`) and trained model weights (`results/*.weights.h5`) are excluded from this repository because they are too large to upload to GitHub.

All other assignment components are included: the notebook with saved outputs, code, training curves, training histories, evaluation tables, written analysis, and dependency requirements. The saved results can be reviewed without downloading the dataset or model weights.

To rerun the project, place the dataset in the following locations relative to the project root:

- `data/Data/seg_train/seg_train/<class_name>/`
- `data/Data/seg_test/seg_test/<class_name>/`

Each directory should contain these seven class folders: buildings, desert, forest, glacier, mountain, sea, and street.

Run the notebook in order to regenerate the model checkpoints. Running the evaluation section without retraining requires the corresponding `.weights.h5` files in `results/`.

## Installation and Execution

Install the dependencies:


python -m pip install -r requirements.txt


Open the submitted `.ipynb` notebook in Jupyter or PyCharm and execute the cells in order. Internet access is required for the initial download of pretrained ImageNet weights.

Saved outputs are included in the notebook and can be reviewed without rerunning training. Rerunning training may overwrite existing model checkpoints and training logs.

## Results

EfficientNetB0 achieved the best test performance, with macro Precision of 0.9235, Recall of 0.9246, F1 of 0.9232, and AUC of 0.9939.