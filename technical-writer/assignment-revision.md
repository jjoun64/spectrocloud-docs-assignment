# Debug Operations in Kubernetes

`kubectl` is a Command Line Interface (CLI) tool that communicates with the Kubernetes API server. Administrators manage and interact with Kubernetes (also known as K8s) through it.

The `kubectl` CLI tool provides several commands that perform the following key functions:

- Deploy applications to the cluster
- Inspect and manage Kubernetes resources
- Troubleshoot Kubernetes resources like Pods and containers
- View logs

## Commands to Troubleshoot Pods and Containers

Use the following `kubectl` CLI commands to troubleshoot Pods and containers.

| Command | Description |
| ------------- | --------------- |
| `kubectl get pods` | Lists all Pods with their status |
| `kubectl logs` | Retrieves and displays logs from main container |
| `kubectl exec` | Executes commands inside a container, which enables interacting with its internal processes |
| `kubectl debug` | Creates an interactive debugging session to manually perform debugging tasks |

**Table 1:** Information for selected `kubectl` CLI debugging commands

## Troubleshoot Pods and Containers

Use the following `kubectl` CLI commands to debug Pods and containers.
- `kubectal get pods`
- `kubectl logs`
- `kubectl exec`

### `kubectal get pods`

Start with the `kubectal get pods` command. Use it to identify the Pods that are malfunctioning. 

**Note**: You might need to add `namespace` to the `kubectal get pods` command to  successfully execute it:

```shell
kubectl get pods --namespace <namespace>
kubectl get pods --namespace <namespace>
```
### `kubectl logs`
### `kubectl logs`

Next, use the `kubectl logs` command to retrieve the logs for a specific pod. Execute this command if you need to review what happened when a Pod malfunctioned.  

### `kubectl exec`

Finally, use the `kubectl exec` command to debug the container for the Pod from the inside and explore its environment. 

Also, review other log files and the configurations for your Kubernetes installation.

**Note:** The `kubectl debug` command is another option to consider when you debug a container. You can use it to create a clone of a Pod that does not terminate if an error occurs inside of the container.

# References

- [What is Kubernetes](https://kubernetes.io/docs/concepts/overview/)
- [Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes Node Vs. Pod Vs. Cluster: What’s The Difference?](https://www.geeksforgeeks.org/devops/kubernetes-node-vs-pod-vs-cluster/)
- [Command line tool (kubectl)](https://kubernetes.io/docs/reference/kubectl/)
- [Kubectl Cheat Sheet](https://www.k8s.guide/kubectl-cheatsheet)
- [Troubleshooting Kubernetes](https://www.k8s.guide/troubleshooting)
- [Kubernetes troubleshooting: 6 ways to find and fix issues](https://www.redhat.com/en/blog/kubernetes-troubleshooting)
- [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)
- [How To kubectl Exec Into Pod?](https://www.geeksforgeeks.org/devops/how-to-kubectl-exec-into-pod/)
- [kubectl debug](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/)
- [Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes Node Vs. Pod Vs. Cluster: What’s The Difference?](https://www.geeksforgeeks.org/devops/kubernetes-node-vs-pod-vs-cluster/)
- [Command line tool (kubectl)](https://kubernetes.io/docs/reference/kubectl/)
- [Kubectl Cheat Sheet](https://www.k8s.guide/kubectl-cheatsheet)
- [Troubleshooting Kubernetes](https://www.k8s.guide/troubleshooting)
- [Kubernetes troubleshooting: 6 ways to find and fix issues](https://www.redhat.com/en/blog/kubernetes-troubleshooting)
- [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)
- [How To kubectl Exec Into Pod?](https://www.geeksforgeeks.org/devops/how-to-kubectl-exec-into-pod/)
- [kubectl debug](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/)
- [Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes Node Vs. Pod Vs. Cluster: What’s The Difference?](https://www.geeksforgeeks.org/devops/kubernetes-node-vs-pod-vs-cluster/)
- [Command line tool (kubectl)](https://kubernetes.io/docs/reference/kubectl/)
- [Kubectl Cheat Sheet](https://www.k8s.guide/kubectl-cheatsheet)
- [Troubleshooting Kubernetes](https://www.k8s.guide/troubleshooting)
- [Kubernetes troubleshooting: 6 ways to find and fix issues](https://www.redhat.com/en/blog/kubernetes-troubleshooting)
- [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)
- [How To kubectl Exec Into Pod?](https://www.geeksforgeeks.org/devops/how-to-kubectl-exec-into-pod/)
- [kubectl debug](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/)
