# Cat vs Non-Cat Image Classification

This project implements **neural networks** to classify images as cat or non-cat using a dataset of labeled images. Both a **two-layer neural network** and a **deep L-layer network** are implemented from scratch in Python using NumPy.

---

## Features

* Data preprocessing: flattening and normalization of images.
* Two-layer neural network model.
* L-layer deep neural network model.
* Forward propagation, cost computation, backward propagation, and parameter updates implemented manually.
* Model evaluation with training and test accuracies.

---

## Results

* **Two-layer model**: Training accuracy ≈ 100%, Test accuracy ≈ 72%.
* **L-layer deep model**: Training accuracy ≈ 100%, Test accuracy ≈ 74%.

> The deep model performs slightly better on test data, showing improved generalization. Some overfitting is observed.

## Conclusion

The project demonstrates how neural networks can classify images effectively. The L-layer model shows strong performance but could benefit from **regularization, more data, or hyperparameter tuning** to improve generalization.

