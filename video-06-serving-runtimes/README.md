# Video 06 – Understanding KServe Serving Runtimes

This tutorial explores how KServe selects a model server and how to serve the same scikit-learn Iris model using KServe ModelServer and MLServer.

## Learning objectives

- Understand ServingRuntime and ClusterServingRuntime.
- Explore model format, protocol, autoSelect, priority and explicit runtime selection.
- Compare ModelServer and MLServer with V1 and V2 inference.
- Understand custom predictors and reusable custom runtimes.

## Prerequisites

Complete [Video 03](../video-03-kserve-installation/README.md) and [Video 04](../video-04-first-model-deployment/README.md). You need a working KServe installation, kubectl, curl and cluster access to the public Google Cloud Storage sample model. Runtime availability and service names depend on your installed version and deployment mode.

## 1. What is a ServingRuntime?

A model artifact stores learned parameters; a model server loads the artifact, receives requests and executes inference. A ServingRuntime describes the server image, supported formats and configuration. ServingRuntime is namespace-scoped; ClusterServingRuntime is cluster-scoped.

```mermaid
flowchart LR
  A[Same Iris model artifact] --> B[KServe sklearn server]
  A --> C[MLServer]
  D[V1 request] --> B
  E[V2 request] --> C
  B --> F[Predictions]
  C --> G[Outputs and metadata]
```

## 2. Inspect runtime definitions

```bash
kubectl get clusterservingruntimes
kubectl get clusterservingruntime kserve-sklearnserver -o yaml
kubectl get clusterservingruntime kserve-mlserver -o yaml
```

Inspect supportedModelFormats, protocolVersions, containers, autoSelect and priority. When no runtime is specified, KServe selects a compatible runtime whose matching format permits automatic selection; higher priority takes precedence among eligible candidates. Explicit selection uses spec.predictor.model.runtime. A named namespace-scoped runtime takes precedence over a cluster-scoped runtime of the same name. Where supported, runtimeVersion overrides the image version; pin compatible versions for repeatability.

The original sklearn-iris.yaml is an example of automatic selection. For the side-by-side demo below, the explicit manifests avoid depending on automatic selection.

## 3. Deploy both servers

Run commands from this directory:

```bash
kubectl create namespace kserve-test --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f sklearn-iris-modelserver.yaml
kubectl apply -f sklearn-iris-mlserver.yaml
kubectl get inferenceservice -n kserve-test
kubectl wait --for=condition=Ready inferenceservice/sklearn-iris-modelserver inferenceservice/sklearn-iris-mlserver -n kserve-test --timeout=300s
kubectl get pods -n kserve-test -o 'custom-columns=NAME:.metadata.name,IMAGES:.spec.containers[*].image'
```

Both point to gs://kfserving-examples/models/sklearn/1.0/model. Compare the predictor container images.

## 4. Send inference requests

```bash
kubectl get svc -n kserve-test
```

Run each port-forward in a separate terminal:

```bash
kubectl port-forward -n kserve-test svc/sklearn-iris-modelserver-predictor 8081:80
```

```bash
kubectl port-forward -n kserve-test svc/sklearn-iris-mlserver-predictor 8082:80
```

If service names or ports differ, inspect your installation and use the appropriate predictor endpoint or configured ingress. Serverless deployments scaled to zero may need ingress to activate the predictor.

### V1: ModelServer

```bash
curl -sS --fail-with-body -H 'Content-Type: application/json' --data-binary @iris-input-v1.json http://localhost:8081/v1/models/sklearn-iris-modelserver:predict
```

### V2: MLServer

```bash
curl -sS --fail-with-body -H 'Content-Type: application/json' --data-binary @iris-input-v2.json http://localhost:8082/v2/models/sklearn-iris-mlserver/infer
```

The V1 payload uses instances. V2 specifies the input name, shape [2, 4], datatype FP32 and data. Both contain the same two feature rows. Compare prediction values, not response envelopes: V1 uses predictions, whereas V2 uses outputs with metadata. Equivalent predictions are expected for compatible versions. If V2 rejects nested data, try a flat array of eight values with the same shape and inspect model metadata at /v2/models/sklearn-iris-mlserver.

**Recording note:** The explicit ModelServer manifest and V1 URL here consistently use sklearn-iris-modelserver. The original automatic-selection manifest uses sklearn-iris instead. If following that original manifest, use its corresponding service and model name.

## 5. ModelServer vs MLServer

| Feature | ModelServer | MLServer |
|---|---|---|
| Project | KServe Python server | Separate open-source inference server integrated with KServe |
| Runtime in this lab | kserve-sklearnserver | kserve-mlserver |
| Protocol in this lab | V1 REST | V2 REST |
| Custom logic | KServe Python Model API | MLServer inference runtimes |

Check installed definitions for supported protocols. MLServer supports V2 REST and gRPC.

## 6. Custom predictor vs custom runtime

When built-in servers cannot load your model or provide its prediction logic, implement a custom predictor with KServe's Python SDK using Model, load and predict. Package it in a container and reference it directly in an InferenceService. If the same server configuration is needed across deployments, move it into a reusable ServingRuntime or ClusterServingRuntime. Building a custom predictor is covered in later videos.

## Troubleshooting

```bash
kubectl describe inferenceservice sklearn-iris-modelserver -n kserve-test
kubectl describe inferenceservice sklearn-iris-mlserver -n kserve-test
kubectl get events -n kserve-test --sort-by=.lastTimestamp
kubectl get pods -n kserve-test
```

Check runtime compatibility, storage access, dependencies and memory. Inspect the failing pod and its container logs. For HTTP 404, verify endpoint name and protocol; for HTTP 400, check input metadata and payload shape.

## Cleanup

Stop the port-forwards with Ctrl+C, then delete only the two demo deployments:

```bash
kubectl delete -f sklearn-iris-modelserver.yaml -f sklearn-iris-mlserver.yaml
```

If you separately applied sklearn-iris.yaml, clean it up only if it is not needed by another lab.

## Files

| File | Purpose |
|---|---|
| sklearn-iris.yaml | Original automatic runtime selection example |
| sklearn-iris-modelserver.yaml | Explicit sklearn runtime and V1 protocol |
| sklearn-iris-mlserver.yaml | Explicit MLServer runtime and V2 protocol |
| iris-input.json | Original V1 payload |
| iris-input-v1.json | V1 payload using the recording's filename |
| iris-input-v2.json | V2 payload |

References: [KServe](https://kserve.github.io/website/) · [MLServer](https://mlserver.readthedocs.io/)

[Back to the series](../README.md)
