# Debug Operations in Kubernetes

A Kubernetes installation consists of at least one cluster, which executes containerized applications through worker machines called nodes. A Kubernetes cluster has two main components: A control plane and one or more worker nodes. Each node represents a physical machine or a virtual machine that a cloud provider hosts. 

A node controls one or more Pods. Each Pod can hold one or more containers. A container bundles the code for an application and its dependencies. It also launches the application.

The control plane, also known as the master node, controls the nodes and pods through the Kubernetes API server.

An open source project, Kubernetes operates on a wide variety of cloud platforms, including major providers like AWS, Google Cloud, and Azure, and on-premises environments.

## Kubernetes Command Line Interface Tool

Kubernetes contains several commands, sometimes we can use these commands to do things. A good command to know is kubectl get pods which is used to get a list of all pods that are available and what their status is. Just rememember that when you use this command tat you may have to specify the `namespace`.

```shell
kubectl get pods --namespace 
```

Speaking of commands, kubectl is the CLI that is used to interact with k8s. The kubectl cli commmunicates with the kubernettes API server.  Another command that is helpful is the kubectl logs command. In Azure, kubernetess is available, just like other cloud providers. This command is used to retrive the logs of a specific pod - do use this when you have to review logs or need to debug a container. Another we will dicuss is the `kubectl exec` command. A command that we can use to debug a container from the inside or to explore the the enviroment of the container itself.  I recommend when debugging you start with kubectl get pods, then `kubectl logs` and lastly we can use `kubectl exec` to explore the inside of the container and review other log files or configurations. 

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
