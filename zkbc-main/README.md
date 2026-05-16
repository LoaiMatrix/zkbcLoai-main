# Verifiable Evaluation Attestations for Machine Learning Models

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![arXiv](https://img.shields.io/badge/arXiv-2402.02675-b31b1b.svg)](https://arxiv.org/abs/2402.02675)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-green.svg)](https://www.python.org/downloads/)

This repository introduces a method for verifiable evaluation of machine learning models using zero-knowledge succinct non-interactive arguments of knowledge (zkSNARKs) via [ezkl](https://docs.ezkl.xyz/) toolkit. The approach enables transparent evaluation of closed-source ML models, providing computational proofs of a model's performance metrics without exposing its internal weights. This technique ensures evaluation integrity and promotes trust in ML applications, applicable to any standard neural network model across various real-world examples.

## Table of Contents
- [Overview](#overview)
- [The Paper](#the-paper)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Examples](#examples)
- [Building & Running](#build-and-run)
- [Contributing](#contributing)
- [Citation](#cite-this-work)

## Overview

This tool enables **transparent verification of ML model performance** without exposing internal weights. By leveraging zero-knowledge proofs, you can generate cryptographic evidence that a model achieves specific performance metrics on given datasets.

### Key Features
✅ Verify closed-source model performance  
✅ Generate zero-knowledge proofs of model outputs  
✅ Create verifiable evaluation attestations  
✅ Support for any standard neural network  
✅ Real-world model examples included  

## Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.8+**
- **PyTorch** - for model definition and inference
- **ONNX** - for model serialization
- **ezkl** - for zero-knowledge proof generation
- **NumPy & Pandas** - for data processing

### Installation

```bash
# Clone the repository
git clone https://github.com/Microsoft-AI-Lab/zkbc.git
cd zkbc

# Install Python dependencies
pip install torch pytorch onnx ezkl numpy pandas

# Install ezkl CLI
cd path/to/ezkl && cargo install --path .
```

## Project Structure

```
zkbc/
├── src/
│   ├── *.py                     # Model examples (MNIST, GPT, LSTM, VAE, etc.)
│   ├── models/
│   │   ├── VariableMLP.py       # Multi-layer perceptron definitions
│   │   ├── VariableLSTM.py      # LSTM model variants
│   │   ├── VariableCNN.py       # CNN architectures
│   │   └── SimpleTransformer.py # Transformer implementation
│   ├── experiments/
│   │   ├── accuracy/            # Accuracy measurement experiments
│   │   ├── benchmarking/        # Speed benchmarking
│   │   └── model_size/          # Model size and FLOPS analysis
│   ├── analysis/
│   │   └── MNIST_analysis.py    # Analysis tools
│   ├── utils/
│   │   └── export.py            # Model export utilities
│   └── nanoGPT/                 # GPT implementation examples
├── README.md
├── LICENSE
└── CODE_OF_CONDUCT.md
```

## Quick Start

### 1. Run a Simple Example

```bash
cd src
python MNIST_example.py
```

### 2. Convert Model to ONNX

```bash
from utils.export import model_to_onnx
model_to_onnx(your_model, input_shape=(1, 28, 28), output_path="model.onnx")
```

### 3. Generate Zero-Knowledge Proof

```bash
ezkl gen-model-params --model model.onnx
ezkl prove --model model.onnx --data input_data.json --output proof.json
ezkl verify --proof proof.json --vk vk.json
```

## Examples

The repository includes examples for:
- **MNIST** - Classic digit classification
- **GPT** - Language models
- **LSTM** - Sequence models
- **VAE** - Generative models
- **Diffusion** - Diffusion models
- **CelebA** - Image recognition
- **Whisper** - Speech recognition
- **GNN** - Graph neural networks
- **MoE** - Mixture of experts
- **nanoGPT** - Simplified GPT implementation

## The Paper
The paper to accompany this repo can be found on [arxiv](https://arxiv.org/abs/2402.02675).

### Full Abstract
In a world of increasing closed-source commercial machine learning models, model evaluations from developers must be taken at face value. These benchmark results---whether over task accuracy, bias evaluations, or safety checks---are traditionally impossible to verify by a model end-user without the costly or impossible process of re-performing the benchmark on black-box model outputs. This work presents a method of verifiable model evaluation using model inference through zkSNARKs. The resulting zero-knowledge computational proofs of model outputs over datasets can be packaged into verifiable evaluation attestations showing that models with fixed private weights achieve stated performance or fairness metrics over public inputs. These verifiable attestations can be performed on any standard neural network model with varying compute requirements. For the first time, we demonstrate this across a sample of real-world models and highlight key challenges and design solutions. This presents a new transparency paradigm in the verifiable evaluation of private models. 


## Build and Run

### Setup

1. Install the **ezkl** CLI and Python package from [`https://github.com/zkonduit/ezkl.git`](https://github.com/zkonduit/ezkl.git). Note: The CLI or Python interfaces may be out of date in the latest versions, but proof generation speed will be improved in newer releases.

### Running Examples

2. Simple model examples can be found in `/src`. They run using the ezkl CLI and PyTorch.
3. Experiments to replicate the paper results can be found in `/src/experiments`.

### Custom Models

4. To use a new model or dataset:
   - Follow the example process in the relevant example file
   - Export your model to ONNX format
   - Generate inference proofs using ezkl
   - Verify the proofs with the verifier

## Contributing

This project welcomes contributions and suggestions.  Most contributions require you to agree to a
Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us
the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

When you submit a pull request, a CLA bot will automatically determine whether you need to provide
a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions
provided by the bot. You will only need to do this once across all repos using our CLA.

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or
contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## Cite this work
If you use this work or the ideas in it, please cite:
```
@misc{south2024verifiableevals,
      title={Verifiable evaluations of machine learning models using zkSNARKs}, 
      author={Tobin South and Alexander Camuto and Shrey Jain and Shayla Nguyen and Robert Mahari and Christian Paquin and Jason Morton and Alex 'Sandy' Pentland},
      year={2024},
      eprint={2402.02675}
}
```
