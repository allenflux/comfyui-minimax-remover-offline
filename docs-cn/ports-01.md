# MiniMax Remover · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [MiniMax Image Object Remover](#node-1) | `MinimaxImageRemover` | 7 / 1 | `IMAGE` |
| [MiniMax Image Size Adjuster](#node-2) | `ImageSizeAdjuster` | 5 / 1 | `IMAGE` · `MASK` |
| [MiniMax Model Loader](#node-3) | `MinimaxModelLoader` | 0 / 4 | `VAE` · `TRANSFORMER` · `SCHEDULER` |
| [MiniMax Video Loader](#node-4) | `MinimaxVideoLoader` | 1 / 5 | `IMAGE` · `INT` |
| [MiniMax Video Object Remover](#node-5) | `MinimaxVideoRemover` | 7 / 1 | `IMAGE` |

<a name="node-1"></a>

### MiniMax Image Object Remover

工作流标识 `MinimaxImageRemover`　·　菜单 `🧪AILab/🧼MiniMax-Remover`

![MiniMax Image Object Remover · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `mask_dilation_iterations` | `INT` | 0 ～ 20 |
| 必填 | `num_inference_steps` | `INT` | 1 ～ 50 |
| 必填 | `scheduler` | `SCHEDULER` | — |
| 必填 | `transformer` | `TRANSFORMER` | — |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `seed` | `INT` | 整数 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-2"></a>

### MiniMax Image Size Adjuster

工作流标识 `ImageSizeAdjuster`　·　菜单 `🧪AILab/🧼MiniMax-Remover`

![MiniMax Image Size Adjuster · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `adjustment_mode` | `COMBO` | 下拉选项 |
| 必填 | `divisible_by` | `COMBO` | 下拉选项 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `pad_color` | `COMBO` | 下拉选项 |
| 必填 | `scale_by` | `FLOAT` | 0.1 ～ 10.0 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `adjusted_image` | `IMAGE` | 图像批次 |
| 输出 2 | `adjusted_mask` | `MASK` | 遮罩 |

<a name="node-3"></a>

### MiniMax Model Loader

工作流标识 `MinimaxModelLoader`　·　菜单 `🧪AILab/🧼MiniMax-Remover`

![MiniMax Model Loader · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `device` | `COMBO` | `auto` / `cuda` / `cpu` |
| 可选 | `local_files_only` | `BOOLEAN` | 布尔值 |
| 可选 | `scheduler` | `COMBO` | 下拉选项 |
| 可选 | `torch_dtype` | `COMBO` | 下拉选项 |
| 输出 1 | `vae` | `VAE` | 图像编解码器 |
| 输出 2 | `transformer` | `TRANSFORMER` | — |
| 输出 3 | `scheduler` | `SCHEDULER` | — |

<a name="node-4"></a>

### MiniMax Video Loader

工作流标识 `MinimaxVideoLoader`　·　菜单 `🧪AILab/🧼MiniMax-Remover`

![MiniMax Video Loader · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `video_file` | `COMBO` | 下拉选项 |
| 可选 | `frame_step` | `INT` | 1 ～ 10 |
| 可选 | `max_frames` | `INT` | 1 ～ 1000 |
| 可选 | `start_frame` | `INT` | 0 ～ 10000 |
| 可选 | `target_height` | `INT` | 0 ～ 2048 |
| 可选 | `target_width` | `INT` | 0 ～ 2048 |
| 输出 1 | `video_frames` | `IMAGE` | 图像批次 |
| 输出 2 | `frame_count` | `INT` | 整数 |

<a name="node-5"></a>

### MiniMax Video Object Remover

工作流标识 `MinimaxVideoRemover`　·　菜单 `🧪AILab/🧼MiniMax-Remover`

![MiniMax Video Object Remover · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask_dilation_iterations` | `INT` | 0 ～ 20 |
| 必填 | `masks` | `MASK` | 遮罩 |
| 必填 | `num_inference_steps` | `INT` | 1 ～ 50 |
| 必填 | `scheduler` | `SCHEDULER` | — |
| 必填 | `transformer` | `TRANSFORMER` | — |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `video_frames` | `IMAGE` | 图像批次 |
| 可选 | `seed` | `INT` | 整数 |
| 输出 1 | `video_frames` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)
