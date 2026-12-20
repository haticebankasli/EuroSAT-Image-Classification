# EuroSAT Satellite Image Classification

An academic team project exploring satellite image classification using convolutional neural networks and transfer learning with PyTorch.

## Dataset

EuroSAT RGB contains 27,000 satellite images across 10 land-use and land-cover classes.

## Models

- SimpleCNN — baseline convolutional neural network
- ResNet-50 — transfer learning
- MobileNetV2 — lightweight transfer learning architecture

## Methodology

- Data preprocessing and training, validation, and test splits
- Feature extraction and fine-tuning
- Model evaluation using accuracy, macro F1-score, and confusion matrices
- Comparison of model performance and training curves

## Results

One of the evaluated models achieved the following verified test results:

| Metric | Score |
| --- | ---: |
| Accuracy | 96.06% |
| Macro F1-score | 95.95% |

The recorded metrics were reproduced during evaluation of the saved model. See the notebook for detailed results and visualizations.

## Technologies

Python, PyTorch, Torchvision, NumPy, Google Colab, CUDA.

## Getting Started

1. Open `EuroSAT_Classification.ipynb` in Google Colab.
2. Select a GPU runtime (T4 GPU recommended).
3. Run the notebook cells in order.
4. To evaluate saved models, keep `RETRAIN = False` and upload the three required experiment ZIP archives when prompted.
5. To train the models again, set `RETRAIN = True`. Results may vary.

The saved experiment archives are required for the recorded-results workflow and are not assumed to be included in this repository.

## Contributors

Developed collaboratively as an academic team project.

## Reference

Helber et al. (2019). *EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification*.

[DOI: 10.1109/JSTARS.2019.2918242](https://doi.org/10.1109/JSTARS.2019.2918242)
