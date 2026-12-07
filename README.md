# Dominating vs. Dominated: Concept-Level Generative Collapse in Diffusion Models

**ACCV 2026 (Oral)** · Hayeon Jeong, Jong-Seok Lee · Yonsei University

- Project page: https://hayeonjeong.github.io/DvD/
- Paper: https://arxiv.org/abs/2512.20666

## DominanceBench

[`data/dominancebench_300.csv`](data/dominancebench_300.csv) lists the 300 DominanceBench prompts. It contains prompts only, no images or scores.

| Column | Meaning |
|---|---|
| `case_num` | Prompt ID used in the paper (1 to 300) |
| `content_type` | `artist`, `landmark`, or `character` (100 prompts each) |
| `content` | Concept 1, the proper-noun concept (artist, landmark, or character) |
| `nm_word` | Concept 2, the object |
| `prompt` | Full text prompt, taken from a LAION caption |

DvD Score for one image is `C1 × (5 − C2) / 25 × 100`, where `C1` and `C2` are the numbers of "Yes" answers to five VLM questions about `content` and `nm_word` (Qwen2-VL-2B-Instruct). The questions for each category are listed in Table S2 of the paper.
A prompt was included when at least 7 of 10 SD 1.4 images (different seeds) scored 36 or higher. 36 is the third quartile of DvD Scores on a separate set of 300 balanced prompts.

```python
import csv

with open("data/dominancebench_300.csv", newline="", encoding="utf-8") as f:
    prompts = list(csv.DictReader(f))
```

Notes:

- Prompts keep the spelling and casing of the original captions (for example, "Stary Night").
- In our internal file, seven prompts (case 19, 65, 94, 96, 242, 265, 267) were stored with an extra layer of CSV quoting. This file has the intended text, for example `Van Gogh "Stary Night" Umbrella`.

## Citation

```bibtex
@inproceedings{jeong2026dominating,
  title={Dominating vs. Dominated: Concept-Level Generative Collapse in Diffusion Models},
  author={Jeong, Hayeon and Lee, Jong-Seok},
  booktitle={Asian Conference on Computer Vision (ACCV)},
  year={2026}
}
```

The project page is built on the [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template) (CC BY-SA 4.0).
