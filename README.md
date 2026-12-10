# Pix2Pix: Satellite-to-Map Translation

A **conditional GAN (Pix2Pix)** project that learns to generate 2D map images from satellite images. Each satellite image is paired with its corresponding real map during training.

## How it works

- **Input:** a 256 × 256 RGB satellite image.
- **Generator:** a U-Net translates the satellite image into a map.
- **Discriminator:** a PatchGAN receives the satellite image together with either its real map or the generated map, and learns to distinguish real pairs from generated pairs.
- **Training objective:** adversarial loss encourages realistic-looking maps, while L1 loss encourages the generated map to match its corresponding ground-truth map.

The notebook covers dataset preparation, model implementation, training for 200 epochs, generated-image snapshots during training, loss visualization, and final test evaluation.


## 📥 Download Notebook

If GitHub fails to preview or open the notebook, you can download it directly using the link below:

[Download Pix2Pix-Satellite-to-Map.ipynb](https://raw.githubusercontent.com/aminpouyafar/Pix2Pix-Satellite-to-Map/refs/heads/main/Pix2Pix-Satellite-to-Map.ipynb)

After downloading, open the `.ipynb` file using Jupyter Notebook or Visual Studio Code.

**Note:** If the file opens as raw JSON in your browser, right-click the download link and select **"Save link as..."** to save it as an `.ipynb` file.


## Dataset

[Hugging Face – huggan/maps](https://huggingface.co/datasets/huggan/maps)

The dataset contains **2,194 paired satellite/map images**. It is split into 80% training data (1,755 pairs) and 20% test data (439 pairs).

## Main configuration

| Setting | Value |
|---|---:|
| Image size | 256 × 256 |
| Batch size | 4 |
| Epochs | 200 |
| Optimizer | Adam |
| Learning rate | 0.0002 |
| L1 loss weight (λ) | 100 |

## Training visualization and test evaluation

During training, three fixed images from the test set are periodically passed through the Generator (at selected epochs) to visualize how the generated maps change as training progresses. These snapshots are for qualitative monitoring only: the selected images are not used to calculate training losses, backpropagate gradients, or update model weights.

The final quantitative evaluation is performed separately over all **439 test images**, with MAE, PSNR, and SSIM calculated for each image and then averaged.

## Test results

The following metrics were calculated over **all 439 images in the test set** and averaged per image.

| Metric | Result | Preferred direction |
|---|---:|---|
| MAE | 0.0369 | Lower is better |
| PSNR | 24.99 dB | Higher is better |
| SSIM | 0.7058 | Higher is better |

The results show that the model learned the satellite-to-map translation task and produces meaningful map-like outputs. The metrics provide a quantitative baseline; visual inspection is also important for judging details such as roads, blocks, and boundaries.

## Run the project

Install the required packages:

```bash
pip install torch torchvision datasets pillow matplotlib numpy scikit-image
```

Open `Pix2Pix-Satellite-to-Map.ipynb` and run the cells in order. The dataset is loaded through Hugging Face `datasets`.

**Note:** The dataset is not included in this repository. A CUDA-capable GPU is recommended for training, although the notebook can also run on CPU (more slowly).
