# U-Net Image Denoising (Colab Notebook)

This repo is pared down to a single Colab notebook that runs the full TensorFlow/Keras U-Net denoising pipeline. It expects paired images in:
- `dataset/UNet/input` : noisy images
- `dataset/UNet/GT`    : matching clean images

## How to use
1. Open [colab_unet_denoising.ipynb](colab_unet_denoising.ipynb) in Google Colab.
2. Switch runtime to GPU.
3. Upload or mount data into the expected `dataset/UNet` folders (the notebook creates them under `/content`).
4. Run cells top-to-bottom: installs, model definition, optional noisy-pair generation, training, inference, and zipping outputs.

## Notes
- Notebook is self contained; auxiliary scripts were removed.
- Checkpoints and outputs are ignored by git; keep only the minimal dataset needed for denoising.