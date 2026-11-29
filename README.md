# Group8 CW2 model checkpoints

Model checkpoints for AIP304 Coursework 2, Option 1: PlantSeg RGB classification.
This repository provides the five Validation-selected weights, their training
configurations and checksums for assessment and reproduction. The coursework
notebook, report and data-review materials are supplied separately.

## Download

Open the [reviewed-v2 release](https://github.com/tianiridescent/Group8-CW2-Assets/releases/tag/reviewed-v2).
Files can be downloaded without signing in. The default notebook Demo uses
resnet_finetune_best.pt (epoch 7). Keep that filename when uploading it to the
notebook's runtime Files panel. The separately supplied group8_assets.zip contains
the frozen metadata and recorded results; this repository does not host it.

| Model | Best epoch | Validation Macro-F1 | Checkpoint |
|---|---:|---:|---|
| cnn | 10 | 0.090829 | [basic_cnn_reviewed_v2_best.pt](https://github.com/tianiridescent/Group8-CW2-Assets/releases/download/reviewed-v2/basic_cnn_reviewed_v2_best.pt) |
| cnn_aug | 6 | 0.089649 | [basic_cnn_hflip_reviewed_v2_best.pt](https://github.com/tianiridescent/Group8-CW2-Assets/releases/download/reviewed-v2/basic_cnn_hflip_reviewed_v2_best.pt) |
| cnn_weighted | 7 | 0.071366 | [cnn_weighted_best.pt](https://github.com/tianiridescent/Group8-CW2-Assets/releases/download/reviewed-v2/cnn_weighted_best.pt) |
| resnet_frozen | 10 | 0.431210 | [resnet_frozen_best.pt](https://github.com/tianiridescent/Group8-CW2-Assets/releases/download/reviewed-v2/resnet_frozen_best.pt) |
| resnet_finetune | 7 | 0.605989 | [resnet_finetune_best.pt](https://github.com/tianiridescent/Group8-CW2-Assets/releases/download/reviewed-v2/resnet_finetune_best.pt) |

Checkpoint selection used Validation, before final Test. The default model is
the layer4 fine-tuned ResNet-18. Frozen ResNet trains its classifier only;
fine-tuning trains the classifier and layer4 with fixed BatchNorm statistics.
The class-weighted CNN uses weights computed from Training counts only.

[model_manifest.json](model_manifest.json) records the exact file sizes,
SHA-256 values, selected epochs and configuration checksums.
The original training parameters are in [configs/](configs/).

## Verify files

Download SHA256SUMS with the checkpoints. From the download directory:

~~~text
sha256sum -c SHA256SUMS
~~~

Alternatively, verify an individual file with Python:

~~~python
from pathlib import Path
import hashlib
path = Path("resnet_finetune_best.pt")
with path.open("rb") as stream:
    actual = hashlib.file_digest(stream, "sha256").hexdigest()
assert actual == "c36615cfa6fb9d9f352bfd4ae10751d172c493c0b93ddf22c6443713047cf789"
~~~

SHA256SUMS covers the five checkpoint files. Configuration hashes are listed in
model_manifest.json.

## Use with the submitted notebook

Upload group8_assets.zip and resnet_finetune_best.pt to /content/ through the
Colab Files panel before executing the separately submitted notebook.
Leave MODE="demo" and use the supplied setup paths. No GitHub token, Drive mount
or student account credential is needed for the checkpoint download or this
local-file loading route.

Checkpoints are PyTorch dictionaries with model_state_dict, epoch, validation
score, configuration and data-release metadata. Use the notebook's existing
checkpoint verification and model restoration functions, strict state loading,
eval mode and disabled gradients. Full ResNet best files include backbone and
43-class head; inference loading needs no additional ImageNet download.

Inputs use deterministic RGB letterboxing to 224x224 and [0,1] scaling.
Only the ResNet models add the recorded ImageNet normalisation. Softmax scores
have not been calibrated as correctness probabilities. Do not change a model
or its parameters after viewing Test results.

## Data

Original images are available from [PlantSeg v7 on Zenodo](https://zenodo.org/records/17719108),
DOI 10.5281/zenodo.17719108, under CC BY-NC 4.0.
Official archive MD5: 9358a66dff88cdd15c4fe009763c40a3.
The coursework uses the frozen release plantseg_v7_reviewed_v2_f0057_20261128:
2,385 Training, 447 Validation and 774 Test records over 43 classes.
The frozen Manifest and mapping accompany the submitted notebook.
No original images, masks, coursework notebook, review records or personal
student details are distributed in this repository.
