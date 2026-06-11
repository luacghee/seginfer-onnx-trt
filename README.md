# Seginfer-onnx-trt

Simple repo for running segmentation inference with ONNX / TensorRT models.

## Requirements

- CUDA 12.6
- TensorRT 10.4.0
- Python 3.10

Recommended versions may vary depending on your system setup, installed CUDA version, and TensorRT compatibility. 

Update these as needed in environment.yaml.

## Setup

Create the conda environment from `environment.yaml`:

```sh
conda env create -f environment.yaml
```

Activate it:

```sh
conda activate seginfer
```

## Usage

Open one of the notebooks in `notebooks/`. 

Ensure Jupyter kernel is using the conda environment and run:

The notebooks expect models under `assets/` and sample data under `data/`.


## Notes

To include FastSAM