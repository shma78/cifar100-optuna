# CIFAR-100 Hyperparameter Search with Optuna

Exploration of CNN architecture and hyperparameter search on CIFAR-100 using TensorFlow and Optuna.

**Author:** Shideh Maleki · Graduate Deep Learning coursework

## What I worked on

- Defined a search space over convolutional/dense layers, filters, neurons, learning rate and optimizer.
- Ran Optuna search notebooks with and without a MedianPruner configuration.
- Compared best trial parameters and accuracy from the original experiments.

## Getting started

Install dependencies with `pip install -r requirements.txt`, then open `optuna_without_pruning.ipynb` or `optuna_with_pruning.ipynb`. CIFAR-100 downloads through Keras. GPU recommended.

