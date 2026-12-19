**English** | [中文](#chinese)

<a id="top"></a>

# YOLO-Toys

A FastAPI service for trying several vision models through one HTTP and WebSocket interface. It covers YOLOv8, DETR, OWL-ViT, Grounding DINO, and BLIP, and includes a small browser frontend for live inference.

![YOLO-Toys interface](docs/screenshot.png)

## API

| Endpoint | Purpose |
| --- | --- |
| `POST /infer` | Detection, segmentation, pose, and open-vocabulary inference |
| `POST /caption` | BLIP image captioning |
| `POST /vqa` | BLIP visual question answering |
| `GET /models` | Available models |
| `GET /labels` | Class labels |
| `WS /ws` | Streaming inference |
| `GET /metrics` | Prometheus metrics |
| `GET /health` | Health check |

## Models and hardware

The built-in examples include:

- YOLOv8 detection, segmentation, and pose models
- `facebook/detr-resnet-50`
- `google/owlvit-base-patch32` and Grounding DINO for zero-shot / open-vocabulary detection
- BLIP captioning and visual question answering models

CPU-only use is practical for small YOLO and BLIP models, but latency depends heavily on the host and input size. OWL-ViT and Grounding DINO are much heavier on CPU and benefit much more from a CUDA GPU.

Memory use grows with concurrency and with the number of cached models. On small machines, keep `MAX_CONCURRENCY` low and reduce `MODEL_CACHE_MAXSIZE` if needed.

## Local development

Requires Python 3.11 or newer.

```bash
git clone https://github.com/holtwood-projects/yolo-toys.git
cd yolo-toys
bash scripts/dev.sh setup
. .venv/bin/activate
make run
```

Useful checks:

```bash
make lint
make format
make test
make typecheck
```

## Docker

Release images are published to GHCR. Pull and run the CPU image:

```bash
docker pull ghcr.io/holtwood-projects/yolo-toys:0.1.1
docker run --rm -p 8000:8000 -e SKIP_WARMUP=1 ghcr.io/holtwood-projects/yolo-toys:0.1.1
```

To build it locally instead:

```bash
docker build -f deployments/docker/Dockerfile --target runtime -t yolo-toys:cpu .
docker run --rm -p 8000:8000 -e SKIP_WARMUP=1 yolo-toys:cpu
```

Or use the compose file, which also keeps the model cache in a named volume:

```bash
docker compose up -d --build
```

For a CUDA host with the NVIDIA Container Toolkit installed:

```bash
docker pull ghcr.io/holtwood-projects/yolo-toys:0.1.1-cuda
docker run --rm --gpus all -p 8000:8000 -e SKIP_WARMUP=1 ghcr.io/holtwood-projects/yolo-toys:0.1.1-cuda
```

Or build the CUDA image locally:

```bash
docker build -f deployments/docker/Dockerfile.cuda --target runtime -t yolo-toys:cuda .
docker run --rm --gpus all -p 8000:8000 -e SKIP_WARMUP=1 yolo-toys:cuda
```

The CUDA image uses PyTorch's cu121 wheels, so the host NVIDIA driver must support CUDA 12.1 or newer.

Model weights are downloaded on first use unless a registered YOLO weight file with the same name already exists under `weights/`; compose stores later downloads in its `model-cache` volume. `SKIP_WARMUP=1` makes the container start quickly and defers model loading to the first inference request.

## License

[MIT](LICENSE)

---

<a id="chinese"></a>
[English](#top) | **中文**

# YOLO-Toys

一个用 FastAPI 写的多模型视觉推理服务，把 YOLOv8、DETR、OWL-ViT、Grounding DINO 和 BLIP 放到同一组 HTTP / WebSocket 接口后面，并带一个简单的浏览器实时推理页面。

![YOLO-Toys 界面](docs/screenshot.png)

## API

| 接口 | 用途 |
| --- | --- |
| `POST /infer` | 检测、分割、姿态和开放词汇推理 |
| `POST /caption` | BLIP 图像描述 |
| `POST /vqa` | BLIP 视觉问答 |
| `GET /models` | 可用模型列表 |
| `GET /labels` | 类别标签 |
| `WS /ws` | 流式推理 |
| `GET /metrics` | Prometheus 指标 |
| `GET /health` | 健康检查 |

## 模型和硬件

内置示例包括：

- YOLOv8 检测、分割和姿态模型
- `facebook/detr-resnet-50`
- 用于零样本 / 开放词汇检测的 `google/owlvit-base-patch32` 和 Grounding DINO
- BLIP 图像描述与视觉问答模型

小规模 YOLO 和 BLIP 模型可以在纯 CPU 环境下试用，但延迟很受机器性能和输入尺寸影响。OWL-ViT 和 Grounding DINO 在 CPU 上重得多，更适合使用 CUDA GPU。

内存占用会随并发数和缓存模型数增加。机器较小时，可以降低 `MAX_CONCURRENCY`，必要时再调小 `MODEL_CACHE_MAXSIZE`。

## 本地开发

需要 Python 3.11 或更高版本。

```bash
git clone https://github.com/holtwood-projects/yolo-toys.git
cd yolo-toys
bash scripts/dev.sh setup
. .venv/bin/activate
make run
```

常用检查：

```bash
make lint
make format
make test
make typecheck
```

## Docker

发布镜像在 GHCR 上。拉取并运行 CPU 镜像：

```bash
docker pull ghcr.io/holtwood-projects/yolo-toys:0.1.1
docker run --rm -p 8000:8000 -e SKIP_WARMUP=1 ghcr.io/holtwood-projects/yolo-toys:0.1.1
```

如果想本地构建：

```bash
docker build -f deployments/docker/Dockerfile --target runtime -t yolo-toys:cpu .
docker run --rm -p 8000:8000 -e SKIP_WARMUP=1 yolo-toys:cpu
```

也可以使用 compose；它会用命名卷保存模型缓存：

```bash
docker compose up -d --build
```

如果 CUDA 主机已经安装 NVIDIA Container Toolkit：

```bash
docker pull ghcr.io/holtwood-projects/yolo-toys:0.1.1-cuda
docker run --rm --gpus all -p 8000:8000 -e SKIP_WARMUP=1 ghcr.io/holtwood-projects/yolo-toys:0.1.1-cuda
```

也可以本地构建 CUDA 镜像：

```bash
docker build -f deployments/docker/Dockerfile.cuda --target runtime -t yolo-toys:cuda .
docker run --rm --gpus all -p 8000:8000 -e SKIP_WARMUP=1 yolo-toys:cuda
```

CUDA 镜像使用 PyTorch cu121 版本，宿主机 NVIDIA 驱动需要支持 CUDA 12.1 或更新版本。

模型权重默认在首次使用时下载；如果 `weights/` 下已经有同名的已注册 YOLO 权重文件，则优先使用它。compose 会把后续下载保存在 `model-cache` 卷里。`SKIP_WARMUP=1` 可以让容器快速启动，把模型加载推迟到第一次推理请求。

## 许可证

[MIT](LICENSE)
