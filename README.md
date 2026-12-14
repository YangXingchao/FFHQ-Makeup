# FFHQ-Makeup: Paired Synthetic Makeup Dataset with Facial Consistency Across Multiple Styles

<a href="https://arxiv.org/abs/2508.03241"><img src="https://img.shields.io/badge/arXiv-2508.03241-b31b1b"></a>
<a href="https://yangxingchao.github.io/FFHQ-Makeup-page/"><img src="https://img.shields.io/badge/Project-Page-green"></a>
<a href="https://huggingface.co/datasets/youkoutyou/FFHQ-Makeup-Blended"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-FFHQ--Makeup-yellow"></a>

[Xingchao Yang](https://yangxingchao.github.io/)<sup>1</sup>, Shiori Ueda<sup>2</sup>, Yuantian Huang<sup>1</sup>, Tomoya Akiyama<sup>1</sup>, Takafumi Taketomi<sup>1</sup>

<sup>1</sup>CyberAgent AI Lab &nbsp; <sup>2</sup>Keio University

![teaser](https://raw.githubusercontent.com/YangXingchao/FFHQ-Makeup-page/main/static/images/teaser.jpg)

Each identity is paired with a bare image and five makeup images. Identity and expression stay consistent across all makeup styles.

## Overview

Paired bare–makeup facial images are needed for many beauty-related tasks, such as virtual try-on, facial privacy protection, and facial aesthetics analysis. Collecting such pairs in the real world is hard, and existing synthetic datasets either distort facial geometry (warping-based methods) or change identity and expression (text-to-image methods).

FFHQ-Makeup transfers real-world makeup styles from existing makeup datasets (MT and LADN) onto identities from FFHQ. The transfer method uses 3DMM-guided makeup residuals and facial re-rendering augmentation to disentangle identity from makeup, so the bare and makeup images of each identity keep the same identity and expression. After generation, a mask-guided background blending step takes the facial region from the generated image and keeps the background and clothing from the original image.

## Dataset

**Download:** [youkoutyou/FFHQ-Makeup-Blended](https://huggingface.co/datasets/youkoutyou/FFHQ-Makeup-Blended) on Hugging Face (background-blended release, as described in the paper).

| | |
|---|---|
| Identities | 18,370 (from FFHQ) |
| Images | 110,220 (18,370 bare + 91,850 makeup) |
| Makeup styles per identity | 5 |
| Resolution | 512 × 512, RGB JPEG |
| Format | Parquet with `datasets` `Image` features (one row per identity) |
| License | Inherited from FFHQ (CC BY-NC-SA 4.0), non-commercial use only |

Each row has the following fields:

| Field | Description |
|---|---|
| `id` | Six-digit identity ID (e.g. `000000`) |
| `bare` | Bare face image from FFHQ |
| `makeup_01` … `makeup_05` | The same face with five different makeup styles |

### Usage

```python
from datasets import load_dataset

ds = load_dataset("youkoutyou/FFHQ-Makeup-Blended", split="train")
row = ds[0]
row["bare"].save("bare.jpg")
for k in range(1, 6):
    row[f"makeup_{k:02d}"].save(f"makeup_{k:02d}.jpg")

# Or stream rows without downloading the whole dataset first
ds = load_dataset("youkoutyou/FFHQ-Makeup-Blended", split="train", streaming=True)
row = next(iter(ds))
```

### Earlier release

The first release, [cyberagent/FFHQ-Makeup](https://huggingface.co/datasets/cyberagent/FFHQ-Makeup), was published before the background blending step was added. Its makeup images may show color shifts in the background and clothing. The bare images and identity IDs are the same in both releases. We recommend using the background-blended release above.

## Code

The code and model weights of the data generation pipeline are not released.

## License

We inherit the same license [https://github.com/NVlabs/ffhq-dataset?tab=readme-ov-file#licenses] from FFHQ. Use for commercial purposes is restricted under the dataset's **non-commercial license**.

## Citation

```bibtex
@article{yang2025ffhqmakeup,
  title={FFHQ-Makeup: Paired Synthetic Makeup Dataset with Facial Consistency Across Multiple Styles},
  author={Yang, Xingchao and Ueda, Shiori and Huang, Yuantian and Akiyama, Tomoya and Taketomi, Takafumi},
  journal={arXiv preprint arXiv:2508.03241},
  year={2025}
}
```

## Acknowledgements

FFHQ-Makeup is built on [FFHQ](https://github.com/NVlabs/ffhq-dataset), with makeup styles from the MT (BeautyGAN) and LADN datasets. The generation method builds on [Stable-Makeup](https://github.com/Xiaojiu-z/Stable-Makeup) and [FreeUV](https://github.com/YangXingchao/FreeUV).
