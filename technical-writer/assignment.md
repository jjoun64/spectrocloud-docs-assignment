# Debug Operations in Kubernetes

Kubernetes, also known as K8s, is an open source system that automates the operation, scaling, and management of workloads of containerized applications.

A Kubernetes installation consists of at least one cluster, which executes containerized applications through worker machines called nodes. A Kubernetes cluster has two main components: A control plane and one or more worker nodes. Each node represents a physical machine or a virtual machine that a cloud provider hosts. 

A node controls one or more Pods. Each Pod can hold one or more containers. A container bundles the code for an application and its dependencies. It also launches the application.

The control plane, also known as the master node, controls the nodes and pods through the Kubernetes API server.

## Kubernetes Command Line Interface Tool

`kubectl` is a Command Line Interface (CLI) tool that communicates with the Kubernetes API server. It enables administrators to manage and interact with Kubernetes. You can use `kubectl` CLI commands to perform the following key functions.

- Deploy applications to the cluster
- Inspect and manage Kubernetes resources like Pods, Services, and Deployments
- View logs

## Troubleshoot Pods and Containers

A good command to know is kubectl get pods which is used to get a list of all pods that are available and what their status is. Just rememember that when you use this command that you may have to specify the `namespace`.

```shell
kubectl get pods --namespace 
```

Another command that is helpful is the kubectl logs command. This command is used to retrive the logs of a specific pod - do use this when you have to review logs or need to debug a container. Another we will dicuss is the `kubectl exec` command. A command that we can use to debug a container from the inside or to explore the the enviroment of the container itself.  I recommend when debugging you start with kubectl get pods, then `kubectl logs` and lastly we can use `kubectl exec` to explore the inside of the container and review other log files or configurations. 

**Note:** The command `kubectl debug` is another option to considering when debugging a container. This command can be used to create a clone of a pod that does not terminate if an error is experienced inside the container. 



# References

- [What is Kubernetes](https://kubernetes.io/docs/concepts/overview/)
- [Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes Node Vs. Pod Vs. Cluster: What’s The Difference?](https://www.geeksforgeeks.org/devops/kubernetes-node-vs-pod-vs-cluster/)
- [Command line tool (kubectl)](https://kubernetes.io/docs/reference/kubectl/)
- [Kubectl Cheat Sheet](https://www.k8s.guide/kubectl-cheatsheet)
- [Troubleshooting Kubernetes](https://www.k8s.guide/troubleshooting)
- [Kubernetes troubleshooting: 6 ways to find and fix issues](https://www.redhat.com/en/blog/kubernetes-troubleshooting)
- [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)
- [How To kubectl Exec Into Pod?](https://www.geeksforgeeks.org/devops/how-to-kubectl-exec-into-pod/)
- [kubectl debug](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/)
