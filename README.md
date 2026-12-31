# MLLMFireDetectionEval

Size-binned recall data of Table 5 of the manuscript Electronics-4789744:
what was originally reported, what the current values are, and where each
comes from.

## Original data (as submitted in Table 5)

| Model | Tiny | Small | Medium | Large |
|---|---:|---:|---:|---:|
| YOLOv8n | 0.583 | 0.724 | 0.743 | 0.901 |
| Qwen3.5-9B SFT | 0.476 | 0.627 | 0.664 | 0.878 |
| Qwen3.5-9B GRPO | 0.432 | 0.617 | 0.653 | 0.895 |
| GLM-4.6V-Flash SFT | 0.376 | 0.566 | 0.578 | 0.855 |
| GLM-4.6V-Flash GRPO | 0.312 | 0.578 | 0.605 | 0.888 |

Source: `data/table5_submitted.csv`.

## Current data (recomputed with the checkpoints of Table 3)

| Model | Tiny | Small | Medium | Large |
|---|---:|---:|---:|---:|
| YOLOv8n | 0.583 | 0.724 | 0.743 | 0.900 |
| Qwen3.5-9B SFT | 0.514 | 0.666 | 0.718 | 0.896 |
| Qwen3.5-9B GRPO | 0.526 | 0.663 | 0.719 | 0.898 |
| GLM-4.6V-Flash SFT | 0.412 | 0.618 | 0.665 | 0.876 |
| GLM-4.6V-Flash GRPO | 0.409 | 0.613 | 0.650 | 0.881 |

Source: `data/table5_corrected.csv`.

## Sources

| Model row | Submitted values | Current values |
|---|---|---|
| YOLOv8n | same run as Table 3, `data/current_metrics/yolov8n.json` | `data/current_metrics/yolov8n.json` |
| Qwen3.5-9B SFT | 1-epoch SFT, checkpoint-442: `data/old_checkpoint_results.json` (`qwen35_9b_sft`) | 4-epoch SFT, `q35-9b_ep4_cap1600`: `data/current_metrics/qwen35_9b_sft_ep4.json` |
| Qwen3.5-9B GRPO | earlier GRPO, checkpoint-250: `data/old_checkpoint_results.json` (`qwen35_9b_grpo`) | 4-epoch SFT + GRPO, `q35-9b-grpo-sft4ep`: `data/current_metrics/qwen35_9b_grpo_sft4ep.json` |
| GLM-4.6V-Flash SFT | 1-epoch SFT, checkpoint-442: `data/old_checkpoint_results.json` (`glm_sft`) | 4-epoch SFT, `glm_ep4_cap1600`: `data/current_metrics/glm46v_flash_sft_ep4.json` |
| GLM-4.6V-Flash GRPO | GRPO, checkpoint-250: `data/old_checkpoint_results.json` (`glm_grpo`) | 4-epoch SFT + GRPO, `glm_grpo_sft4ep`: `data/current_metrics/glm46v_flash_grpo_sft4ep.json` |

The submitted values were taken from earlier checkpoints, while Table 3
reports the final checkpoints listed above. Two printed values differ from the
archived numbers at the third decimal: the YOLOv8n Large cell is printed as
0.901 (the unrounded value is 941/1045 = 0.900478, i.e. 0.900), and the
GLM-4.6V-Flash SFT Medium cell is printed as 0.578 (the archived value is
436/755 = 0.57748, i.e. 0.577).

## Data definition

Recall is computed on the 4,306-image test split (5,189 ground-truth boxes)
with same-class, per-image, one-to-one matching at IoU >= 0.5; boxes are
binned by ground-truth box area as a fraction of the image area: tiny < 0.01,
small 0.01-0.05, medium 0.05-0.20, large >= 0.20.
