Instructions for using the self-contained notebook:

1. The file is located at `demos/self_contained_weekdays.ipynb`.
2. To run it, you simply need a Python environment with `torch`, `pyvene`, `transformers`, `pandas`, `numpy`, `scikit-learn`, `matplotlib`, and `seaborn` installed.
3. It does not import anything from the `causalab` repository; all data generation, intervention configuration, PCA computation, and plotting are contained entirely within the notebook code cells.
4. Settings such as `MODEL_ID`, `DEVICE`, `DTYPE`, and the target layers/dimensions are clearly marked at the top of the notebook for easy editing.
