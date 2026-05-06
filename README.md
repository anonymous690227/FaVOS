---
license: cc-by-nc-4.0
tags:
- video-object-segmentation
- video-segmentation
- evaluation
---

# FaVOS

FaVOS evaluation uses the first annotated frame as the prompt frame. Metrics are
computed on the remaining frames only.

## Evaluation Procedure

Download and extract the dataset:

```bash
huggingface-cli download FaVOSsubmission/FaVOS --repo-type dataset --local-dir data
unzip data/JPEGImages.zip -d data
unzip data/Annotations.zip -d data
```

Dataset files are available at:
https://huggingface.co/datasets/FaVOSsubmission/FaVOS/tree/main

Install dependencies:

```bash
pip install numpy pillow scipy tqdm
```

Prepare predictions with the same IDs and frame names as the annotations:

```text
predictions/Annotations/<video_id>/<frame>.png
```

Run J&F_v evaluation:

```bash
python eval_jnf_v.py --pred-root predictions --output-dir results/jf_v
```

The evaluator uses `favos-20.txt` and `favos-40.txt` automatically.
