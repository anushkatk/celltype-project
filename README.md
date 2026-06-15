# Cell Type Classifier

A small machine learning model that predicts immune cell types from single-cell RNA sequencing data. It reads each cell's gene activity and labels which of eight immune cell types that cell is.

## Data

Trained on the public PBMC 3k dataset of human immune cells. After processing it had 2638 cells measured across 1838 genes, with every cell labeled as one of eight types such as B cells, NK cells, and CD4 T cells.

## Approach

- Loaded the labeled expression data with Scanpy
- Split the cells into 80% for training and 20% held back for testing, keeping each cell type's proportion balanced across both
- Trained a logistic regression classifier to map gene activity to cell type
- Evaluated on the held back cells using overall accuracy plus a per-type precision and recall report

## Results

The model correctly labeled about 96% of the test cells it had never seen during training.

## Notes

This dataset came already normalized and pre-filtered, which makes the task easier than raw data would be. The result shows the full pipeline runs end to end, from loading data through to a graded prediction.
