# MiniMax Remover

[简体中文](README.md) · English

## About

Remove masked objects from images or video with MiniMax Remover. Resize the media and mask together to keep their boundaries aligned.

**Features**

- Use separate removal nodes for images and video
- Resize or pad images and masks together
- Set mask dilation passes with `mask_dilation_iterations`

<details>
<summary>Supported options for common parameters</summary>

- [MiniMax Image Size Adjuster](docs-en/ports-01.md#node-2) · `adjustment_mode`  
  `crop` · `pad` · `resize`
- [MiniMax Model Loader](docs-en/ports-01.md#node-3) · `scheduler`  
  `Auto` · `UniPC` · `FlowMatch`
- [MiniMax Model Loader](docs-en/ports-01.md#node-3) · `torch_dtype`  
  `float16` · `float32` · `bfloat16`

</details>

<a name="catalog"></a>

[Browse all 5 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Remove a masked object from an image</summary>

1. Prepare an image and object mask.
2. Resize the image and mask together.
3. Expand the mask over object edges.
4. Inpaint and inspect the area.

Nodes · [MiniMax Image Size Adjuster](docs-en/ports-01.md#node-2) · [MiniMax Model Loader](docs-en/ports-01.md#node-3) · [MiniMax Image Object Remover](docs-en/ports-01.md#node-1)

![Remove a masked object from an image (Chinese diagram)](docs-cn/art/workflow.svg)

![MiniMax Image Size Adjuster wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Crop to a grid multiple</summary>

Crop an `80 × 80` image to dimensions divisible by `32`.

Example node · [MiniMax Image Size Adjuster](docs-en/ports-01.md#node-2)

![Crop to a grid multiple](docs-cn/art/node-002.svg)

</details>

## ComfyUI workflow

[Crop to a grid multiple · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/067-remover-grid-crop.json)

The preview should measure `64 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-minimax-remover-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `MiniMax Image Object Remover`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
