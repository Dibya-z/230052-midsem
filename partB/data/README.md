# MNIST Subset Dataset

This dataset (`mnist_0_1.npz`) is a customized subset of the original MNIST handwritten digits dataset downloaded via `sklearn.datasets.fetch_openml`.

It contains exactly 1000 samples of the digits '0' (labeled internally as -1) and '1' (labeled internally as 1) to simulate binary classification.

It is used uniformly in Question 2 and Question 3 to act as an image-oriented testbed to demonstrate the process of building invariant classifiers (via spatial translations/rotations) as formally described in the COFFIN paper.
