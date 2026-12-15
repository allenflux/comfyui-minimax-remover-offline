# MiniMax Remover

简体中文 · [English](README.en.md)

## 简介

使用 MiniMax Remover 移除图片或视频中被遮罩覆盖的内容。

**主要功能**

- 图像和视频各有独立的移除节点
- 图像与遮罩可同步缩放或补边
- 用 `mask_dilation_iterations` 调整遮罩边缘的扩张次数

<details>
<summary>常用参数的可选值</summary>

- [MiniMax Image Size Adjuster](docs-cn/ports-01.md#node-2) · `adjustment_mode`  
  `crop` · `pad` · `resize`
- [MiniMax Model Loader](docs-cn/ports-01.md#node-3) · `scheduler`  
  `Auto` · `UniPC` · `FlowMatch`
- [MiniMax Model Loader](docs-cn/ports-01.md#node-3) · `torch_dtype`  
  `float16` · `float32` · `bfloat16`

</details>

<a name="catalog"></a>

[查看全部 5 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>移除图片中的指定物体</summary>

将待移除的物体画进遮罩，缩放素材时同步调整遮罩尺寸。遇到边缘残留时，可以略微扩张遮罩，重新检查原物体轮廓附近的纹理。

相关节点　[MiniMax Image Size Adjuster](docs-cn/ports-01.md#node-2) · [MiniMax Model Loader](docs-cn/ports-01.md#node-3) · [MiniMax Image Object Remover](docs-cn/ports-01.md#node-1)

![移除图片中的指定物体](docs-cn/art/workflow.svg)

![MiniMax Image Size Adjuster 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>按网格倍数裁剪</summary>

以 `crop` 模式裁剪 `80 × 80` 图像，让宽高都能被 `32` 整除。

示例节点　[MiniMax Image Size Adjuster](docs-cn/ports-01.md#node-2)

![按网格倍数裁剪](docs-cn/art/node-002.svg)

</details>

## ComfyUI 工作流

[按网格倍数裁剪 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/067-remover-grid-crop.json)

预览图尺寸应为 `64 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-minimax-remover-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `MiniMax Image Object Remover`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-minimax-remover-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-MiniMax-Remover](https://github.com/1038lab/ComfyUI-MiniMax-Remover.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`13` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `7` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
