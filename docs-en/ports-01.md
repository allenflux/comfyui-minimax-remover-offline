# MiniMax Remover · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MiniMax Image Object Remover](#node-1) | `MinimaxImageRemover` | 7 / 1 | `IMAGE` |
| [MiniMax Image Size Adjuster](#node-2) | `ImageSizeAdjuster` | 5 / 1 | `IMAGE` · `MASK` |
| [MiniMax Model Loader](#node-3) | `MinimaxModelLoader` | 0 / 4 | `VAE` · `TRANSFORMER` · `SCHEDULER` |
| [MiniMax Video Loader](#node-4) | `MinimaxVideoLoader` | 1 / 5 | `IMAGE` · `INT` |
| [MiniMax Video Object Remover](#node-5) | `MinimaxVideoRemover` | 7 / 1 | `IMAGE` |

<a name="node-1"></a>

### MiniMax Image Object Remover

Workflow ID `MinimaxImageRemover` · Menu `🧪AILab/🧼MiniMax-Remover`

![MiniMax Image Object Remover · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Required | `mask_dilation_iterations` | `INT` | 0 to 20 |
| Required | `num_inference_steps` | `INT` | 1 to 50 |
| Required | `scheduler` | `SCHEDULER` | — |
| Required | `transformer` | `TRANSFORMER` | — |
| Required | `vae` | `VAE` | VAE |
| Optional | `seed` | `INT` | Integer |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-2"></a>

### MiniMax Image Size Adjuster

Workflow ID `ImageSizeAdjuster` · Menu `🧪AILab/🧼MiniMax-Remover`

![MiniMax Image Size Adjuster · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `adjustment_mode` | `COMBO` | Dropdown |
| Required | `divisible_by` | `COMBO` | Dropdown |
| Required | `image` | `IMAGE` | Image batch |
| Required | `pad_color` | `COMBO` | Dropdown |
| Required | `scale_by` | `FLOAT` | 0.1 to 10.0 |
| Optional | `mask` | `MASK` | Mask |
| Output 1 | `adjusted_image` | `IMAGE` | Image batch |
| Output 2 | `adjusted_mask` | `MASK` | Mask |

<a name="node-3"></a>

### MiniMax Model Loader

Workflow ID `MinimaxModelLoader` · Menu `🧪AILab/🧼MiniMax-Remover`

![MiniMax Model Loader · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `device` | `COMBO` | `auto` / `cuda` / `cpu` |
| Optional | `local_files_only` | `BOOLEAN` | Boolean |
| Optional | `scheduler` | `COMBO` | Dropdown |
| Optional | `torch_dtype` | `COMBO` | Dropdown |
| Output 1 | `vae` | `VAE` | VAE |
| Output 2 | `transformer` | `TRANSFORMER` | — |
| Output 3 | `scheduler` | `SCHEDULER` | — |

<a name="node-4"></a>

### MiniMax Video Loader

Workflow ID `MinimaxVideoLoader` · Menu `🧪AILab/🧼MiniMax-Remover`

![MiniMax Video Loader · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `video_file` | `COMBO` | Dropdown |
| Optional | `frame_step` | `INT` | 1 to 10 |
| Optional | `max_frames` | `INT` | 1 to 1000 |
| Optional | `start_frame` | `INT` | 0 to 10000 |
| Optional | `target_height` | `INT` | 0 to 2048 |
| Optional | `target_width` | `INT` | 0 to 2048 |
| Output 1 | `video_frames` | `IMAGE` | Image batch |
| Output 2 | `frame_count` | `INT` | Integer |

<a name="node-5"></a>

### MiniMax Video Object Remover

Workflow ID `MinimaxVideoRemover` · Menu `🧪AILab/🧼MiniMax-Remover`

![MiniMax Video Object Remover · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask_dilation_iterations` | `INT` | 0 to 20 |
| Required | `masks` | `MASK` | Mask |
| Required | `num_inference_steps` | `INT` | 1 to 50 |
| Required | `scheduler` | `SCHEDULER` | — |
| Required | `transformer` | `TRANSFORMER` | — |
| Required | `vae` | `VAE` | VAE |
| Required | `video_frames` | `IMAGE` | Image batch |
| Optional | `seed` | `INT` | Integer |
| Output 1 | `video_frames` | `IMAGE` | Image batch |

[Node index](nodes.md)
