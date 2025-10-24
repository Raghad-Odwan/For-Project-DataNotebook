# DermAI - AI Model Training Report

## Dataset
- **Total Images**: 19,505
- **Benign**: 13,294
- **Malignant**: 6,211
- **Split**: 70% Train / 15% Val / 15% Test

## Model Architecture
- **Backbone**: ResNet50 (pretrained on ImageNet)
- **Input Size**: 224×224×3
- **Classes**: 2 (Benign / Malignant)
- **Optimizer**: Adam (lr=1e-4)
- **Loss**: Sparse Categorical Crossentropy

## Training Strategy
- **3-Fold Stratified Cross Validation**
- **Data Augmentation**: Rotation, Shift, Zoom, Flip, Brightness
- **Class Weighting**: Applied to handle imbalance
- **Early Stopping**: Patience=6 on val_loss
- **Batch Size**: 16
- **Epochs**: 30 (max)

## Results
| Metric    | Mean  | Std   |
|-----------|-------|-------|
| Accuracy  | 0.XXX | 0.XXX |
| Precision | 0.XXX | 0.XXX |
| Recall    | 0.XXX | 0.XXX |
| F1-Score  | 0.XXX | 0.XXX |

## Files
- `best_resnet_fold1.h5` - Model from Fold 1
- `best_resnet_fold2.h5` - Model from Fold 2  
- `best_resnet_fold3.h5` - Model from Fold 3
- `resnet3fold_metrics.csv` - Metrics summary
- `gradcam_example.png` - Explainability visualization

## Limitations
- Dataset imbalance (benign >> malignant)
- Limited skin tone diversity
- Not a medical device - for research only