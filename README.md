# Python coursework | Computer Engineering

A collection of university labs, worked examples and exercises exported from Google Colab. The material includes class notes, starter code and my experiments. Some exercise prompts are open; these are not all finished applications.

## Explore the work

| Topic | Files | What to look for |
| --- | --- | --- |
| Foundations | [Collections](python/fundamentals/01_collections.py) · [NumPy](python/fundamentals/02_numpy.py) | Arrays, sets, dictionaries, matrix operations and plots |
| Clustering | [K-means](python/machine_learning/03_kmeans.py) | Compare generated labels and predicted clusters across ten datasets. The last figure highlights mismatches. |
| Classification | [Support vector machines](python/machine_learning/05_svm.py) | Linear and RBF decision boundaries, followed by exploratory wine data analysis |
| Neural networks | [Playground notes](python/deep_learning/07_playground.md) · [Moons](python/deep_learning/08_moons.py) · [Circles](python/deep_learning/09_circles.py) | Decision boundaries, training parameters and classification metrics |
| Handwritten digits | [MNIST I](python/deep_learning/10_mnist_part1.py) · [MNIST II](python/deep_learning/11_mnist_part2.py) | Feedforward networks with TensorFlow and Keras |
| Computer vision | [OCR](python/computer_vision/ocr.py) | Read text from a local image with Tesseract |

## Quick start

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
- Deep learning exports are designed for interactive use. Use TensorFlow/Keras, pandas, PrettyTable and Pillow in addition to the plotting packages. MNIST downloads on first use. Custom digit examples need local images and edited Drive paths. Run sections separately; notebook expressions may not display in a terminal.
- [Starter versions](python/templates/deep_learning) are kept separate for comparison. The Playground exercise is Markdown because it contains notes and screenshots rather than a training script. Course references are retained in the files.
