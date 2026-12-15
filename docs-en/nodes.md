# MiniMax Remover · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### 🧪AILab/🧼MiniMax-Remover

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [MiniMax Image Object Remover](ports-01.md#node-1) | `MinimaxImageRemover` | 7 / 1 | `IMAGE` |
| [MiniMax Image Size Adjuster](ports-01.md#node-2) | `ImageSizeAdjuster` | 5 / 1 | `IMAGE` · `MASK` |
| [MiniMax Model Loader](ports-01.md#node-3) | `MinimaxModelLoader` | 0 / 4 | `VAE` · `TRANSFORMER` · `SCHEDULER` |
| [MiniMax Video Loader](ports-01.md#node-4) | `MinimaxVideoLoader` | 1 / 5 | `IMAGE` · `INT` |
| [MiniMax Video Object Remover](ports-01.md#node-5) | `MinimaxVideoRemover` | 7 / 1 | `IMAGE` |
