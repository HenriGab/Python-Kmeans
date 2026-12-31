# Python scripts

[Interactive notebooks and saved results](../README.md) · [Starter exercises](templates/deep_learning/)

## Run K-means locally

From the repository root, use Python 3.11 and a virtual environment:

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install numpy matplotlib seaborn scikit-learn
python -i python/machine_learning/03_kmeans.py
```

Close each chart to advance. At the Python prompt, run `plt.show()` to display the final comparison grid. These experiments vary several parameters at once, so do not interpret a change in random seed as a causal effect on accuracy.

## Other labs

- For OCR, install the Tesseract executable and `pip install pillow pytesseract`, then run `python python/computer_vision/ocr.py path/to/image.png`. No plate images are included.
- The SVM wine section needs pandas and [wine_fraud.csv](https://www.kaggle.com/datasets/asmaabdolahpoor/wine-fraud) in the working directory.
- Deep learning `.py` exports are designed for interactive use. Use TensorFlow/Keras, pandas, PrettyTable and Pillow in addition to the plotting packages. MNIST downloads on first use. Custom digit examples need local images and edited Drive paths. Run sections separately; notebook expressions may not display in a terminal.
- [Starter versions](templates/deep_learning) are kept separate for comparison. The Playground exercise is Markdown because it contains notes and screenshots rather than a training script. Course references are retained in the files.
