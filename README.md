## Run the workflow

Create a cluster and connect to it by installing the kubeconfig to your working directory and setting it as env:
```bash
export KUBECONFIG=$(pwd)/kubeconfig
```

When you have Argo Workflows CLI and Kubectl installed on your terminal:

```bash
kubectl create namespace argo
kubectl apply -n argo --server-side -f https://github.com/argoproj/argo-workflows/releases/download/v4.0.1/install.yaml
kubectl apply -f manifests/
```

Submit the workflow
```bash
argo submit -n argo simple-read-write-workflow.yaml
```
