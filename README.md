# Netron for Takosumi / Takoform Edge

A browser-based visualizer for neural network, deep learning, and machine learning models (ONNX, PyTorch, TensorFlow, CoreML, Safetensors, GGUF, and more).

This repository is a Takosumi-packaged fork of [lutzroeder/netron](https://github.com/lutzroeder/netron) by Lutz Roeder, licensed under the **MIT** license.

## Deployment Architecture (Static-Only `WorkerVersion`)

This package deploys Netron to [Takosumi](https://takosumi.com) / Takoform Edge using a **true static-only `WorkerVersion`** (`handlers = []`, `run_worker_first = false`, zero Worker code bundles, zero WfP scripts):

- Built directly from upstream source into `deploy/takoform-edge-v1/artifacts/assets/`.
- Pinned via an immutable SHA-256 `StaticAssetBundle/1.0.0` manifest (`deploy/takoform-edge-v1/artifacts/assets-manifest.json`).
- OpenTofu module in `deploy/takoform-edge-v1/` targeting `registry.opentofu.org/takos-inc/edge` (`~> 1.0`).
- Runs 100% client-side in your browser — no backend server or external storage required.

## Upstream & License

- **Upstream repository**: https://github.com/lutzroeder/netron
- **Upstream author / copyright**: Lutz Roeder
- **License**: MIT (see upstream license file in this repository)
