# Video 07 — KServe Framework Runtimes: XGBoost, TensorFlow, PyTorch and Triton

**Episode title:** KServe Framework Runtimes: XGBoost, TensorFlow, PyTorch and Triton Explained

This episode explains how KServe connects a model format to a compatible model server. It compares the framework runtimes used for scikit-learn, XGBoost, TensorFlow, PyTorch and Triton, explains the model artifact layout expected by each runtime, and demonstrates deployments for XGBoost and TensorFlow.

The demonstrations use the local `kind` cluster and KServe installation prepared in Episode 3. PyTorch and Triton are explained conceptually; they are not deployed in this episode.

## What you will learn

- Why a model framework needs a compatible serving runtime.
- Which KServe runtime or model server is commonly used for each framework.
- Which model artifact names and directory layouts each runtime expects.
- How to deploy an XGBoost model with an explicit KServe runtime.
- How to send a V2 inference request to the XGBoost model.
- How to deploy a TensorFlow SavedModel using TensorFlow Serving.
- How to download and submit the sample TensorFlow image-classification request.
- When TorchServe or Triton may be appropriate.

## Prerequisites

- Complete [Episode 3 — Installing KServe locally](../video-03-kserve-installation/README.md).
- A working local `kind` cluster with KServe installed.
- `kubectl` configured for that cluster.
- `curl` available in your terminal.
- Access to the public Google Cloud Storage model examples used in the manifests.
- The `kserve-test` namespace. Create it if it does not already exist:

```bash
kubectl create namespace kserve-test
```

If the namespace already exists, do not create it again.

## Files in this directory

| File | Purpose |
|---|---|
| [`xgboost-iris.yaml`](xgboost-iris.yaml) | XGBoost InferenceService manifest, explicitly selecting `kserve-xgbserver` and V2. |
| [`xgb-input.json`](xgb-input.json) | V2 inference payload containing two Iris feature rows. |
| [`tf-flowers.yaml`](tf-flowers.yaml) | TensorFlow InferenceService manifest for the flower image-classification model. |

The TensorFlow request body is downloaded from the KServe sample repository during the walkthrough as `flower-input.json`.

## 1. Framework, model format and runtime

A model artifact contains the trained model. A serving runtime is the server that loads that artifact, accepts inference requests and returns predictions. KServe uses the model format declared in the InferenceService to find a compatible runtime, or you can select a runtime explicitly.

The script uses this simplified framework-to-runtime map:

| Model / framework | Runtime or model server | Protocols highlighted in the episode |
|---|---|---|
| scikit-learn | KServe sklearn server | V1, V2 |
| XGBoost | KServe XGBoost server | V1, V2 |
| TensorFlow | TensorFlow Serving | V1 and TensorFlow's own API |
| PyTorch | TorchServe | V1, V2 and TorchServe's own API |
| TensorFlow, TorchScript, ONNX | Triton Inference Server | V2 |

TensorFlow Serving and TorchServe also expose framework/server-specific APIs. This episode focuses on the standard KServe inference protocols.

**Important:** Treat the table as the episode's learning guide, not a guarantee that every installed runtime supports every protocol in every KServe release. Check the runtime definitions installed in your cluster.

## 2. Which runtime should you choose?

| If your model is... | Start with... |
|---|---|
| A tree model or classic ML model, such as scikit-learn, XGBoost or LightGBM | The matching KServe server |
| A TensorFlow SavedModel | TensorFlow Serving |
| A PyTorch model you want to serve in the PyTorch ecosystem | TorchServe |
| A mix of frameworks, or a workload needing high GPU performance | Triton |

A useful starting principle from the episode: choose the simplest runtime that fits your model and serving requirements. Consider Triton when you need high performance or one serving system for multiple frameworks.

## 3. Model artifact names and layouts

A frequent deployment problem is that the pod starts but the model server cannot find or load the model. Runtime-specific filenames and directory structures matter.

| Runtime | Model artifact expected |
|---|---|
| scikit-learn | `model.joblib` or a pickle file |
| XGBoost | `model.bst` |
| TensorFlow Serving | A TensorFlow SavedModel directory |
| TorchServe | A packaged `.mar` archive, with a handler and configuration |
| Triton | A model repository: a directory per model, a `config.pbtxt`, and numbered model-version directories |

For Triton, the model repository structure is part of the serving configuration. For TorchServe, the model must be packaged into the archive expected by TorchServe. KServe still uses an InferenceService to describe the model format and model location, but the artifact itself must match the selected server.

## 4. Demo 1 — Deploy an XGBoost model

The XGBoost example uses a ready-made Iris model from the public KServe example bucket.

### 4.1 Inspect the manifest

Open [`xgboost-iris.yaml`](xgboost-iris.yaml). The important settings are:

| Field | Value | Meaning |
|---|---|---|
| `metadata.name` | `xgboost-iris` | InferenceService name |
| `metadata.namespace` | `kserve-test` | Deployment namespace |
| `modelFormat.name` | `xgboost` | Declares the model format |
| `protocolVersion` | `v2` | Uses the V2 inference protocol |
| `runtime` | `kserve-xgbserver` | Explicitly selects the XGBoost runtime |
| `storageUri` | `gs://kfserving-examples/models/xgboost/iris` | Public model artifact location |

The script's key comparison with the earlier scikit-learn example is that the InferenceService structure remains familiar. The model format, runtime selection and model location are the framework-specific details.

Before applying the manifest, check that the runtime name exists in your cluster:

```bash
kubectl get clusterservingruntimes
```

The script asks you to confirm the exact runtime name, including `kserve-xgbserver`, against the installed definitions. Runtime names and availability can vary by KServe installation and version.

### 4.2 Deploy and wait for readiness

```bash
kubectl apply -f xgboost-iris.yaml
kubectl get inferenceservice xgboost-iris -n kserve-test -w
```

Wait for the InferenceService to become ready before sending the request.

### 4.3 Understand the V2 request

The V2 sample is [`xgb-input.json`](xgb-input.json). It sends two records, each with four Iris features. The payload includes:

- `name`: input tensor name, `input-0`.
- `shape`: tensor dimensions, `[2, 4]` (two rows, four features each).
- `datatype`: `FP32`.
- `data`: the two feature vectors.

### 4.4 Port-forward and send the request

Start the port-forward:

```bash
kubectl port-forward -n kserve-test svc/xgboost-iris-predictor 8083:80
```

Keep this terminal running. In another terminal, send the V2 request:

```bash
curl -s -H "Content-Type: application/json" \
  http://localhost:8083/v2/models/xgboost-iris/infer \
  -d @./xgb-input.json
```

The response contains two predictions, one for each Iris feature row, using the V2 response format.

**Port consistency note:** The recording script's port-forward command maps local port `8083`, while its curl example uses `8082`. The commands in this README use `8083` consistently. If you choose a different local port, use that same port in both commands.

### 4.5 Remove the XGBoost demo

After completing the test:

```bash
kubectl delete -f xgboost-iris.yaml
```

The script removes this InferenceService before moving to the next demo.

## 5. Demo 2 — Deploy a TensorFlow model

The second demonstration uses a TensorFlow flower image-classification model. Unlike the XGBoost example, the manifest does not explicitly name a runtime; it declares the TensorFlow model format and model location.

### 5.1 Inspect the manifest

Open [`tf-flowers.yaml`](tf-flowers.yaml).

| Field | Value | Meaning |
|---|---|---|
| `metadata.name` | `flower-sample` | InferenceService name |
| `metadata.namespace` | `kserve-test` | Deployment namespace |
| `modelFormat.name` | `tensorflow` | Declares a TensorFlow model |
| `storageUri` | `gs://kfserving-examples/models/tensorflow/flowers` | Public TensorFlow SavedModel location |

The model format allows KServe to match the model to a compatible TensorFlow runtime available in the cluster. Verify that the installed runtime supports the format before deployment.

### 5.2 Deploy and wait for readiness

```bash
kubectl apply -f tf-flowers.yaml
kubectl get inferenceservice flower-sample -n kserve-test -w
```

Wait until the InferenceService is ready.

### 5.3 Download the sample request

The script downloads a ready-made image-classification input JSON file rather than typing the image payload manually:

```bash
curl -o flower-input.json \
  https://raw.githubusercontent.com/kserve/kserve/release-0.8/docs/samples/v1beta1/tensorflow/input.json
```

This sample URL is the one used in the episode script. If it is no longer available, locate the corresponding TensorFlow input sample in the KServe repository for the version you are using.

### 5.4 Port-forward and send the V1 request

Start the port-forward:

```bash
kubectl port-forward -n kserve-test svc/flower-sample-predictor 8084:80
```

In another terminal, send the request:

```bash
curl -s -H "Content-Type: application/json" \
  http://localhost:8084/v1/models/flower-sample:predict \
  -d @./flower-input.json
```

**Port consistency note:** The recording script maps local port `8084` in the port-forward command but uses `8083` in its curl example. This README uses `8084` consistently. If you choose a different local port, use that same port in both commands.

The response contains scores for the flower classes. The class with the highest score is the model's prediction.

### 5.5 Remove the TensorFlow demo

```bash
kubectl delete -f tf-flowers.yaml
```

## 6. PyTorch and Triton — concepts covered (no live deployment)

The episode explains these runtimes without a live deployment.

### TorchServe for PyTorch

TorchServe expects the PyTorch model to be packaged as a `.mar` archive. The package includes the model and its handler/configuration. Once the model artifact is prepared in the format TorchServe expects, the KServe InferenceService follows the same overall pattern: declare the model format and point to the model location.

### Triton Inference Server

Triton supports multiple model frameworks, including TensorFlow, TorchScript and ONNX. It expects a model repository with a directory for each model, a `config.pbtxt`, and numbered version directories. The episode highlights Triton's V2 inference protocol and its suitability for high-performance and multi-framework serving scenarios.

These two runtimes are introduced conceptually here; the episode does not include PyTorch or Triton deployment manifests or live demonstrations.

## 7. Troubleshooting checklist

If a deployment does not become ready or the model server cannot load the artifact, check the following:

1. **Runtime availability:** Does the named ClusterServingRuntime exist?
2. **Runtime name:** Does the InferenceService use the exact runtime name shown by your cluster?
3. **Model format:** Does the runtime support the declared `modelFormat.name`?
4. **Protocol:** Does the runtime support the protocol selected by the InferenceService?
5. **Artifact layout:** Are the model files named and arranged exactly as the runtime expects?
6. **Model location:** Is the storage URI correct and reachable?
7. **Request payload:** Does the input name, shape and datatype match the model's expected input?
8. **Local port:** Does the curl URL use the same local port as the port-forward command?

Useful inspection commands:

```bash
kubectl get inferenceservice -n kserve-test
kubectl get pods -n kserve-test
kubectl get clusterservingruntimes
kubectl get events -n kserve-test --sort-by=.lastTimestamp
```

## Episode chapters

The script's planned chapter timings are:

| Time | Topic |
|---|---|
| 00:00 | Introduction |
| 00:45 | One framework, one runtime |
| 02:30 | Which runtime should I use? |
| 04:00 | What files does each runtime expect? |
| 05:30 | Demo 1 — XGBoost |
| 08:00 | Demo 2 — TensorFlow |
| 10:30 | PyTorch and Triton (conceptual overview) |
| 11:30 | Recap and next episode |

Adjust these timestamps if the final edit differs.

## Key takeaways

- KServe uses model format and runtime configuration to connect a model artifact to a compatible serving server.
- Each framework runtime expects a specific model file format and directory layout.
- The XGBoost demonstration explicitly selects `kserve-xgbserver` and uses the V2 inference protocol.
- The TensorFlow demonstration deploys a SavedModel using the TensorFlow model format and tests it with a V1 request.
- PyTorch/TorchServe and Triton are introduced as runtime choices, but are not deployed in this episode.
- Start with the simplest compatible runtime; choose more general or performance-oriented serving infrastructure when the workload requires it.

## References

- [KServe documentation](https://kserve.github.io/website/)
- [KServe GitHub repository](https://github.com/kserve/kserve)
- [KServe XGBoost model serving documentation](https://kserve.github.io/website/)
- [TensorFlow Serving documentation](https://www.tensorflow.org/tfx/guide/serving)
- [TorchServe documentation](https://pytorch.org/serve/)
- [NVIDIA Triton Inference Server documentation](https://github.com/triton-inference-server/server)

[Back to the KServe MLOps Zero to Hero series](../README.md)
