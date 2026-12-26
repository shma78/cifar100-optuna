# CIFAR-100 Hyperparameter Search with Optuna

Exploration of CNN architecture and hyperparameter search on CIFAR-100 using TensorFlow and Optuna.

**Author:** Shideh Maleki · Graduate Deep Learning coursework

## What I worked on

- Defined a search space over convolutional/dense layers, filters, neurons, learning rate and optimizer.
- Ran Optuna search notebooks with and without a MedianPruner configuration.
- Compared best trial parameters and accuracy from the original experiments.

## Getting started

Install dependencies with `pip install -r requirements.txt`, then open `optuna_without_pruning.ipynb` or `optuna_with_pruning.ipynb`. CIFAR-100 downloads through Keras. GPU recommended.

## Notes

The historical notebooks evaluate trial choices using CIFAR-100 test data; these scores are not independent test results. In the pruning notebook, pruning is checked after training without intermediate trial.report() calls, so this is a configuration experiment, not a verified effective early-pruning comparison. No performance claim is made.

This repository documents coursework and hands-on experiments, not a peer-reviewed result or a claim of a novel method.
