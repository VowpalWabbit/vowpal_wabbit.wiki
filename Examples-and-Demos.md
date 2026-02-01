# Examples and Demos

Vowpal Wabbit includes example code and demos in several locations across the repository. This page provides an index organized by VW feature.

## Command-Line Demos ([`demo/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo))

### Getting Started

| Directory | Description |
|-----------|-------------|
| [`cmd_getting_started/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/cmd_getting_started) | Interactive Jupyter notebook introduction to VW |

### Classification

| Directory | Description |
|-----------|-------------|
| [`dbpedia/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/dbpedia) | Multi-class classification on DBpedia ontology categories |
| [`mnist/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/mnist) | Handwritten digit recognition with various neural network configurations |
| [`ocr/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/ocr) | Optical character recognition |

### Contextual Bandits

| Directory | Description |
|-----------|-------------|
| [`cats/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/cats) | Contextual bandits with continuous actions (CATS) |
| [`advertising/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/advertising) | Ad serving simulation |

### Search / Structured Prediction

| Directory | Description |
|-----------|-------------|
| [`entityrelation/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/entityrelation) | Entity-relation extraction using the Search subsystem |
| [`dependencyparsing/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/dependencyparsing) | Dependency parser using the Search subsystem |

### Tree-Based Methods

| Directory | Description |
|-----------|-------------|
| [`memory_tree/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/memory_tree) | Memory tree reduction for nearest-neighbor classification |
| [`recall_tree/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/recall_tree) | Logarithmic-time multiclass prediction with recall trees |
| [`plt/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/plt) | Probabilistic Label Trees for extreme multi-label classification |

### Recommendation / Matrix Factorization

| Directory | Description |
|-----------|-------------|
| [`movielens/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/movielens) | Low-rank collaborative filtering on the MovieLens dataset |

### Neural Networks / Feature Engineering

| Directory | Description |
|-----------|-------------|
| [`dna/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/dna) | Splice-site recognition with neural networks and parallel training |
| [`normalized/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/normalized) | Comparison of normalized vs. unnormalized learning rules across datasets |
| [`random-noise/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/random-noise) | Signal separation from noise |

### Performance Analysis

| Directory | Description |
|-----------|-------------|
| [`performance/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/demo/performance) | Performance measurement and benchmarking |

## Python Tutorials ([`python/docs/source/tutorials/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/python/docs/source/tutorials))

| File | Description |
|------|-------------|
| `cmd_first_steps.md` | First steps with VW from the command line |
| `cmd_linear_regression.md` | Linear regression walkthrough |
| `cmd_csv_with_iris_dataset.md` | CSV input with the Iris dataset |
| `off_policy_evaluation.md` | Off-policy evaluation for contextual bandits |

## Python Notebook Examples ([`python/docs/source/examples/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/python/docs/source/examples))

Jupyter notebooks covering contextual bandits, classification, the Search subsystem, and the Python API.

## Other Language Examples

| Location | Description |
|----------|-------------|
| [`c_test/sample.c`](https://github.com/VowpalWabbit/vowpal_wabbit/blob/master/c_test/sample.c) | C API usage example |
| [`java/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/java) | Java bindings with examples |
| [`cs/examples/simulator/`](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/cs/examples/simulator) | C# contextual bandit simulator |

## Wiki Examples

The wiki also has several worked examples:

- [Logged Contextual Bandit example](Logged-Contextual-Bandit-Example)
- [One Against All (oaa) multi class example](One-Against-All-(oaa)-multi-class-example)
- [Weighted All Pairs (wap) multi class example](Weighted-All-Pairs-(wap)-multi-class-example)
- [Cost Sensitive One Against All (csoaa) multi class example](Cost-Sensitive-One-Against-All-(csoaa)-multi-class-example)
- [Multiclass classification](Multiclass-classification)
- [Error Correcting Tournament (ect) multi class example](Error-Correcting-Tournament-(ect)-multi-class-example)
- [Malicious URL example](Malicious-URL-example)
- [Daemon example](Daemon-example)
- [Matrix factorization example](Matrix-factorization-example)
- [Rcv1 example](Rcv1-example)
- [Truncated gradient descent example](Truncated-gradient-descent-example)
