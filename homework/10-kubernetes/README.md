# Homework 10 - Kubernetes and Model Serving

Task: [homework.md](homework.md) · Manifests: [deployment.yaml](deployment.yaml),
[service.yaml](service.yaml), [hpa.yaml](hpa.yaml)

## Answers

| Question | Answer |
|---|---|
| Q1. `conversion_probability` from the local container | 0.770 |
| Q2. Tool versions | Not graded (see below) |
| Q3. Smallest deployable unit | Pod |
| Q4. Type of the `kubernetes` service | `ClusterIP` |
| Q5. Command that loads the image | `kind load docker-image` |
| Q6. Container port | 9696 |
| Q7. Service selector | `app: subscription` |
| Q8. `maxReplicas` in `hpa.yaml` | 3 |

## Steps and outputs

Build the image from Homework 5:

```bash
cd ../05-deployment
docker build -t zoomcamp-model:2026-hw10 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10
python q6_test.py
# {'conversion_probability': 0.769799, 'conversion': True}
```

Q2, environment check:

```text
$ kind --version
kind version 0.33.0
$ kubectl version --client
Client Version: v1.36.1
Kustomize Version: v5.8.1
```

Create the cluster and check the default service (Q4):

```text
$ kind create cluster --name mlzoomcamp-2026
$ kubectl get services --context kind-mlzoomcamp-2026
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   5s
```

Load the image and deploy (Q5, Q6):

```text
$ kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026
$ kubectl apply -f deployment.yaml --context kind-mlzoomcamp-2026
$ kubectl rollout status deployment/subscription --context kind-mlzoomcamp-2026
deployment "subscription" successfully rolled out
$ kubectl get pods --context kind-mlzoomcamp-2026
NAME                            READY   STATUS    RESTARTS   AGE
subscription-7c9c5d48f4-6l6h4   1/1     Running   0          7s
```

Expose the deployment and call it through the service (Q7):

```text
$ kubectl apply -f service.yaml --context kind-mlzoomcamp-2026
$ kubectl get service subscription --context kind-mlzoomcamp-2026
NAME           TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)   AGE
subscription   ClusterIP   10.96.33.59   <none>        80/TCP    0s
$ kubectl port-forward service/subscription 9696:80 --context kind-mlzoomcamp-2026
$ python ../05-deployment/q6_test.py
{'conversion_probability': 0.769799, 'conversion': True}
```

Autoscaling (Q8):

```text
$ kubectl apply -f hpa.yaml --context kind-mlzoomcamp-2026
$ kubectl get hpa subscription-hpa --context kind-mlzoomcamp-2026
NAME               REFERENCE                 TARGETS              MINPODS   MAXPODS   REPLICAS
subscription-hpa   Deployment/subscription   cpu: <unknown>/20%   1         3         1
```

The CPU target is `<unknown>` because the kind cluster has no metrics-server. This is expected
and not graded.

Clean up:

```bash
kind delete cluster --name mlzoomcamp-2026
```

## What I learned

<!-- TODO: write a few lines in my own words -->
