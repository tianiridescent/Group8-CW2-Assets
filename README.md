# AIP304 CW2 - Group 8 model checkpoints

For Option 1, we use RGB photographs from [PlantSeg v7](https://zenodo.org/records/17719108) to classify 43 plant host-disease combinations across nine hosts. We test whether horizontal flipping improves a basic CNN and whether training ResNet-18's final residual stage improves validation Macro-F1 over a frozen backbone. The five trained models are a basic CNN, its horizontal-flip and class-weighted variants, and frozen and fine-tuned ResNet-18 models. The coursework also includes a majority-class baseline.

This repository provides the model weights, training configurations and checksums that accompany the submitted Notebook and Report. The submitted Notebook contains the experiment code and data preparation workflow.

## Run the submitted Notebook

- **Demo (default).** Open the submitted `.ipynb` in a fresh Google Colab CPU runtime, or in Kaggle with Internet access enabled. Keep `MODE = "demo"` and choose **Run all**. The notebook verifies and restores its embedded experiment bundle, downloads and checks the official PlantSeg archive (about 1.1 GB), and extracts the required RGB images. It reconstructs the recorded test metrics and report figures and tables. It also downloads and verifies the fine-tuned checkpoint and runs single-image RGB inference. The default workflow requires no manual asset uploads or GitHub credentials.
- **Full experiment.** In a GPU runtime, set `MODE = "full_experiment"` in the first code cell and choose **Run all**. Section 13 retrains the five models, selects checkpoints using validation Macro-F1, then evaluates them on the fixed test split. New outputs are stored separately from the recorded results.

## Checkpoints and training configurations

Download the weights from the [reviewed-v2 release](https://github.com/tianiridescent/Group8-CW2-Assets/releases/tag/reviewed-v2).

| Model | Best epoch | Validation Macro-F1 | Checkpoint | Configuration |
| --- | ---: | ---: | --- | --- |
| Basic CNN (`cnn`) | 10 | 9.08% | [Download](https://github.com/tianiridescent/Group8-CW2-Assets/releases/download/reviewed-v2/basic_cnn_reviewed_v2_best.pt) | [JSON](configs/basic_config.json) |
| CNN + horizontal flip (`cnn_aug`) | 6 | 8.96% | [Download](https://github.com/tianiridescent/Group8-CW2-Assets/releases/download/reviewed-v2/basic_cnn_hflip_reviewed_v2_best.pt) | [JSON](configs/flip_config.json) |
| Class-weighted CNN (`cnn_weighted`) | 7 | 7.14% | [Download](https://github.com/tianiridescent/Group8-CW2-Assets/releases/download/reviewed-v2/cnn_weighted_best.pt) | [JSON](configs/cnn_weighted_config.json) |
| Frozen ResNet-18 (`resnet_frozen`) | 10 | 43.12% | [Download](https://github.com/tianiridescent/Group8-CW2-Assets/releases/download/reviewed-v2/resnet_frozen_best.pt) | [JSON](configs/resnet_frozen_config.json) |
| Fine-tuned ResNet-18 (`resnet_finetune`) | 7 | 60.60% | [Download](https://github.com/tianiridescent/Group8-CW2-Assets/releases/download/reviewed-v2/resnet_finetune_best.pt) | [JSON](configs/resnet_finetune_config.json) |

Each model's checkpoint was selected by its highest validation Macro-F1, with ties resolved in favour of the earlier epoch. The fine-tuned ResNet-18 had the highest validation Macro-F1 and was selected before test evaluation.

All five runs used Adam, seed 42, batch size 32 and ten epochs. Horizontal flipping was applied during training with probability 0.5, and class weights were computed from training counts. Both ResNet-18 models started from ImageNet V1 weights. The frozen model trained only the classification head, while the fine-tuned model trained the head and `layer4`. BatchNorm running statistics stayed fixed in both runs.

## File verification and dataset

The Notebook verifies the checkpoint's SHA-256 before loading it. To check the five downloaded checkpoint files together, place them beside [SHA256SUMS](SHA256SUMS) and run:

```sh
sha256sum -c SHA256SUMS
```

[model_manifest.json](model_manifest.json) lists the exact scores, file sizes, checkpoint hashes and configuration hashes.

The [official PlantSeg v7 archive](https://zenodo.org/records/17719108) is distributed under CC BY-NC 4.0 and has MD5 `9358a66dff88cdd15c4fe009763c40a3`. The frozen coursework split `plantseg_v7_reviewed_v2_f0057_20261128` contains 2,385 training, 447 validation and 774 test images. The submitted Notebook includes the frozen manifest, class mapping and image attribution.
