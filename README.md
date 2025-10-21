# Kubernetes Commands

This README provides a list of basic Kubernetes commands to help you get started.

## Prerequisites

- Ensure you have `kubectl` installed and configured to interact with your Kubernetes cluster.

## Basic Commands

### Cluster and nodes

#### Get Cluster Information

```sh
kubectl cluster-info
```

#### List All Nodes

```sh
kubectl get nodes
```

### Apply a taint to a node in a Kubernetes cluster

The taint consists of a key-value pair and a taint effect, which can be one of the following:

- NoSchedule:
  - Effect: Pods that do not tolerate this taint will not be scheduled on the node.
  - Use Case: This is used when you want to prevent any new pods from being scheduled on a node, but existing pods are not affected.
  - Example: If a node has a taint with the effect NoSchedule, only pods with a matching toleration will be scheduled on that node.
  
- PreferNoSchedule:
  - Effect: Kubernetes will try to avoid scheduling pods that do not tolerate this taint on the node, but it is not a strict requirement.
  - Use Case: This is used when you prefer that pods are not scheduled on a node, but it is acceptable if they are.
  - Example: If a node has a taint with the effect PreferNoSchedule, Kubernetes will prefer to schedule pods on other nodes, but it will still schedule pods on this node if necessary.
  
- NoExecute:
  - Effect: Pods that do not tolerate this taint will be evicted from the node if they are already running on it, and new pods that do not tolerate the taint will not be scheduled on the node.
  - Use Case: This is used when you want to ensure that no pods that do not tolerate the taint are running on the node, both now and in the future.
  - Example: If a node has a taint with the effect NoExecute, any existing pods on that node that do not have a matching toleration will be evicted, and new pods without the toleration will not be scheduled on that node.

Taints are used to repel pods from being scheduled on nodes unless the pods have a matching toleration.

``` sh
kubectl taint nodes <node-name> <key>=<value>:<taint-effect>
```

#### Label Nodes
``` sh
kubectl label nodes <node-name> <label-key>=<label-value>
```

### Pods, Replicasets & Deployments

#### List All Pods in All Namespaces

```sh
kubectl get pods --all-namespaces
```

#### Create a Pod

```sh
kubectl create -f <file_name>.yaml
kubectl run <pod_name> --image <image_name>
```

#### Delete a Pod

``` sh
kubectl delete pod <pod_name>
```

#### Update a Pod

``` sh
kubectl apply -f <file_name>.yaml
```

#### Open a container terminal

``` sh
kubectl exec <pod_name> -c <container_name> -it -- bash
```

#### Expose a Pod

``` sh
kubectl proxy
kubectl port-forward <pod_name> <host_port>:<container_port>
kubectl expose pod <pod_name> --port=80 --name=<service_name> --type=LoadBalancer ## LoadBalancer only works with minikube, use Nodeport instead
```

#### Logs of a pod

``` sh
kubectl logs <pod_name>
kubectl logs <pod_name> -f ## -f to see live logs
```

#### Describe a Pod

```sh
kubectl describe pod <pod_name>
kubectl get pod <pod_name> -o wide
kubectl get pod <pod_name> -o yaml
kubectl get pod <pod_name> -o yaml > <file_name>.yaml
```

#### Show labels

``` sh
kubectl get pods --show-labels
```

#### Selectors

``` sh
kubectl get pods --show-labels -l <key>=<value>
kubectl get pods --show-labels -l '<key> in (<value>, <value>)'
```

#### Create a Deployment

```sh
kubectl create deployment <deployment-name> --image=<image-name>
```

#### Scale a Deployment

```sh
kubectl scale deployment <deployment-name> --replicas=<number-of-replicas>
```

#### Delete a Deployment

```sh
kubectl delete deployment <deployment-name>
```

#### Rollout status

```sh
kubectl rollout status deployment/<deployment-name>
kubectl rollout history deployment/<deployment-name>
```

#### Rollback a Deployment

```sh
kubectl rollout undo deployment/<deployment-name>
```

### Namespace

#### Switch to Another Namespace

```sh
kubectl config set-context --current --namespace=<namespace_name>
```

### Service

#### Expose a service

``` sh
kubectl port-forward <service_name> <host_port>:<container_port>
```

### Service Account

#### Create a service account

``` sh
kubectl create serviceaacount <svcaccount-name>
```

### Metrics Server

#### Enable metrics server on minikube

``` sh
minikube addons enable metrics-server
```

#### Enable metrics server on others

``` sh
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

## Additional Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

Feel free to explore more commands and customize this README as needed.