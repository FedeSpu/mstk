# Post-training VLMs for Video Mistake Detection

> **Code release:** Training and evaluation code will be released soon. The benchmarks are available now.

**BMVC 2026** · Federico Spurio, Olga Zatsarynna, Lars Doorenbos,
Emad Bahrami, Gianpiero Francesca, and Juergen Gall

[Paper](https://www.bmva.org/bmvc/2026/proceedings/papers/paper_00211.html)
· [arXiv](https://arxiv.org/abs/2608.28406)
· [CC-VQA](https://huggingface.co/datasets/FedeSpu/CC-VQA)
· [EP-VQA](https://huggingface.co/datasets/FedeSpu/EP-VQA)

We introduce **Mistake Detection Video Question Answering (MD-VQA)**:
given a video clip and an instructional step, determine whether the execution
contains a mistake relative to the instruction. Our benchmarks evaluate both
seen and unseen recipes, and our method post-trains a video-language model
for this task.

**YES means a mistake is present; NO means correct execution.**

## Released benchmarks

| Benchmark | Source dataset | Available on Hugging Face |
|---|---|---|
| [CC-VQA](https://huggingface.co/datasets/FedeSpu/CC-VQA) | [CaptainCook4D](https://captaincook4d.github.io/captain-cook/) | 5,413 video clips and annotations |
| [EP-VQA](https://huggingface.co/datasets/FedeSpu/EP-VQA) | [EgoPER](https://www.khoury.northeastern.edu/home/eelhami/egoper.htm) | Derived annotations, timing manifest, and local clip-extraction script |

EP-VQA videos must be obtained through the EgoPER authors. They are not
redistributed on Hugging Face. The annotation release is authorized by the
EgoPER authors; please cite both our paper and the source dataset you use.

### Split sizes

Counts below refer to **unique clips**.

| Benchmark | Train | Test seen | Test unseen | Total |
|---|---:|---:|---:|---:|
| CC-VQA | 4,263 | 591 | 559 | 5,413 |
| EP-VQA | 3,841 | 656 | 592 | 5,089 |

The released training files retain the experimental upsampling and question
variants: CC-VQA has **6,417 training rows** (each mistake clip appears three
times), and EP-VQA has **7,081 training rows** (each mistake clip appears
13 times). Each correct clip appears once. Test examples are not upsampled.

## Download CC-VQA

Install the Hugging Face CLI in your Python environment:

```bash
pip install -U huggingface_hub
```

Download the complete CC-VQA release, including approximately **633 GB of
videos**:

```bash
hf download FedeSpu/CC-VQA \
  --type dataset \
  --local-dir data/CC-VQA
```

To download only the annotations:

```bash
hf download FedeSpu/CC-VQA \
  --type dataset \
  --include "annotations/*.json" \
  --local-dir data/CC-VQA
```

The full release has this layout:

```text
data/CC-VQA/
├── annotations/
│   ├── train.json
│   ├── test_seen.json
│   └── test_unseen.json
├── videos/
│   └── *.mp4
├── README.md
├── LICENSE
└── NOTICE
```

Resolve annotation filenames relative to `data/CC-VQA/videos/`.
See the [CC-VQA dataset card](https://huggingface.co/datasets/FedeSpu/CC-VQA)
for the field definitions and benchmark details.

## Download and reconstruct EP-VQA

Download the annotations and reconstruction tools:

```bash
hf download FedeSpu/EP-VQA \
  --type dataset \
  --local-dir data/EP-VQA
```

Obtain the original videos through the
[EgoPER project website](https://www.khoury.northeastern.edu/home/eelhami/egoper.htm),
following the [official access instructions](https://github.com/robert80203/EgoPER_official#preparation).
Unpack the **distributed trimmed videos** into a local EgoPER directory.
The manifest timestamps refer to those `trim_videos` files, not untrimmed
recordings. A typical source layout is:

```text
/path/to/EgoPER/
├── Coffee/coffee_videos/trim_videos/*.mp4
├── Oatmeal/oatmeal_videos/trim_videos/*.mp4
├── Pinwheels/pinwheels_videos/trim_videos/*.mp4
├── Quesadilla/quesadilla_videos/trim_videos/*.mp4
└── Tea/tea_videos/trim_videos/*.mp4
```

The extraction script requires **Python 3.9+**, **ffmpeg**, and **ffprobe**
(with H.264/libx264 encoding available). It needs no additional Python packages.
Replace `/path/to/EgoPER` below with the directory containing your downloaded
source videos.

Check that the required source files can be found:

```bash
python3 data/EP-VQA/extract_clips.py \
  --source-dir /path/to/EgoPER \
  --output-dir data/EP-VQA/videos \
  --dry-run
```

Reconstruct all **5,089 unique clips** locally:

```bash
python3 data/EP-VQA/extract_clips.py \
  --source-dir /path/to/EgoPER \
  --output-dir data/EP-VQA/videos
```

Use `--limit 5` for a small trial or `--split test_unseen` to extract just
one split. Rerunning the command checks and skips existing clips.
The script also supports alternative directory layouts when the source
filenames are unambiguous beneath `--source-dir`.

After reconstruction:

```text
data/EP-VQA/
├── train.json
├── test_seen.json
├── test_unseen.json
├── clips.csv
├── extract_clips.py
├── videos/                  # Generated locally; not part of the hosted release
│   └── *.mp4
├── README.md
└── NOTICE
```

The manifest preserves the original whole-second cut boundaries. Output
filenames match the JSON annotations, including training `opp_path` references.
Encoding may vary across FFmpeg versions, so byte-identical MP4 files are
not guaranteed. Keep the reconstructed videos local.

See the [EP-VQA dataset card](https://huggingface.co/datasets/FedeSpu/EP-VQA)
for annotation fields, timing provenance, and additional extraction details.

## Evaluation protocol

Evaluate test-seen and test-unseen separately, reporting precision, recall,
and F1 with **mistakes as the positive class**. Supply the video and the
instruction to the model; keep labels, mistake descriptions, and error-category
indicators as evaluation targets.

Training annotations use `path`, `problem`, and `solution`. Evaluation files
use `video_name` and `has_error`, with the instruction in `step_descr` for
CC-VQA and `description` for EP-VQA. The three JSON files in each benchmark
are arrays and retain their original training/evaluation schemas.

Clip filenames are disjoint across splits. CC-VQA train and test-seen can
contain different clips from the same source recording. Test-unseen holds
out recipes: IDs 3, 8, and 25 for CC-VQA, and quesadilla for EP-VQA.

## Licensing and attribution

CC-VQA is distributed under Apache License 2.0; see its
[LICENSE](https://huggingface.co/datasets/FedeSpu/CC-VQA/blob/main/LICENSE)
and [NOTICE](https://huggingface.co/datasets/FedeSpu/CC-VQA/blob/main/NOTICE).

EP-VQA's derived annotations are released with permission from the EgoPER
authors. See its [NOTICE](https://huggingface.co/datasets/FedeSpu/EP-VQA/blob/main/NOTICE)
and dataset card. No standard license identifier has been assigned to that
release; CC-VQA's Apache license does not apply to EP-VQA. Obtain EgoPER
videos from their authors and follow the source dataset's access terms.

## Acknowledgements

We used [lmms-eval](https://github.com/EvolvingLMMs-Lab/lmms-eval) to run
our evaluations and obtain the results reported in the paper. We thank the
lmms-eval authors and contributors for their evaluation framework.

## Citation

Please cite our paper and the source dataset corresponding to the benchmark
you use.

### MSTK / MD-VQA

```bibtex
@inproceedings{spurio2026mstk,
  title     = {Post-training {VLMs} for Video Mistake Detection},
  author    = {Spurio, Federico and Zatsarynna, Olga and Doorenbos, Lars and Bahrami, Emad and Francesca, Gianpiero and Gall, Juergen},
  booktitle = {Proceedings of the 37th British Machine Vision Conference},
  year      = {2026},
  doi       = {10.5244/C.40.47},
  url       = {https://www.bmva.org/bmvc/2026/proceedings/papers/paper_00211.html}
}
```

### CaptainCook4D (CC-VQA)

```bibtex
@inproceedings{NEURIPS2024_f4a04396,
  author = {Peddi, Rohith and Arya, Shivvrat and Challa, Bharath and Pallapothula, Likhitha and Vyas, Akshay and Gouripeddi, Bhavya and Zhang, Qifan and Wang, Jikai and Komaragiri, Vasundhara and Ragan, Eric and Ruozzi, Nicholas and Xiang, Yu and Gogate, Vibhav},
  booktitle = {Advances in Neural Information Processing Systems},
  editor = {A. Globerson and L. Mackey and D. Belgrave and A. Fan and U. Paquet and J. Tomczak and C. Zhang},
  pages = {135626--135679},
  publisher = {Curran Associates, Inc.},
  title = {CaptainCook4D: A Dataset for Understanding Errors in Procedural Activities},
  url = {https://proceedings.neurips.cc/paper_files/paper/2024/file/f4a04396c2ed1342a5d8d05e94cb6101-Paper-Datasets_and_Benchmarks_Track.pdf},
  volume = {37},
  year = {2024}
}
```

### EgoPER (EP-VQA)

```bibtex
@inproceedings{Lee_2024_CVPR,
  title     = {Error Detection in Egocentric Procedural Task Videos},
  author    = {Lee, Shih-Po and
               Lu, Zijia and
               Zhang, Zekun and
               Hoai, Minh and
               Elhamifar, Ehsan},
  booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  month     = {June},
  year      = {2024},
  pages     = {18655--18666}
}
```
