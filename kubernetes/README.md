# ☸️ Kubernetes Workshop with Minikube

Learn Kubernetes fundamentals using Minikube - local Kubernetes that makes it easy to learn and develop for Kubernetes.

## 📋 What you'll need

- 2 CPUs or more
- 2GB of free memory
- 20GB of free disk space
- Internet connection
- Container or virtual machine manager, such as: Docker, QEMU, Hyperkit, Hyper-V, KVM, Parallels, Podman, VirtualBox, or VMware Fusion/Workstation

## 🚀 Step 1 – Installation

### Windows Installation

To install the latest minikube stable release on x86-64 Windows using PowerShell:

```powershell
# Create minikube directory
New-Item -Path 'c:\' -Name 'minikube' -ItemType Directory -Force

# Download minikube
$ProgressPreference = 'SilentlyContinue'; Invoke-WebRequest -OutFile 'c:\minikube\minikube.exe' -Uri 'https://github.com/kubernetes/minikube/releases/latest/download/minikube-windows-amd64.exe' -UseBasicParsing

# Add to PATH (Run PowerShell as Administrator)
$oldPath = [Environment]::GetEnvironmentVariable('Path', [EnvironmentVariableTarget]::Machine)
if ($oldPath.Split(';') -inotcontains 'C:\minikube'){
  [Environment]::SetEnvironmentVariable('Path', $('{0};C:\minikube' -f $oldPath), [EnvironmentVariableTarget]::Machine)
}
```

**Important**: If you used a terminal for the installation, please close the terminal and reopen it before running minikube.

### Alternative: Download and Install
1. [Download the installer](https://github.com/kubernetes/minikube/releases/latest/download/minikube-installer.exe) for the latest release
2. Run the installer
3. Add `minikube.exe` to your PATH

### Linux Installation

```bash
# Download and install minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
```

### macOS Installation

```bash
# Using Homebrew
brew install minikube

# Or download directly
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64
sudo install minikube-darwin-amd64 /usr/local/bin/minikube
```

## 🚀 Step 2 – Start Your Cluster

From a terminal with administrator access (but not logged in as root), run:

```bash
minikube start
```

If minikube fails to start, see the [drivers page](https://minikube.sigs.k8s.io/docs/drivers/) for help setting up a compatible container or virtual-machine manager.

## 🔗 Step 3 – Interact with Your Cluster

If you already have kubectl installed, you can now use it to access your shiny new cluster:

```bash
kubectl get po -A
```

Alternatively, minikube can download the appropriate version of kubectl and you should be able to use it like this:

```bash
minikube kubectl -- get po -A
```

You can also make your life easier by adding the following to your shell config:

```bash
alias kubectl="minikube kubectl --"
```

Initially, some services such as the storage-provisioner, may not yet be in a Running state. This is a normal condition during cluster bring-up, and will resolve itself momentarily. 

For additional insight into your cluster state, minikube bundles the Kubernetes Dashboard, allowing you to get easily acclimated to your new environment:

```bash
minikube dashboard
```

## 🚀 Step 4 – Deploy Applications

### Create a Sample Deployment

Create a sample deployment and expose it on port 8080:

```bash
# Create deployment
kubectl create deployment hello-minikube --image=kicbase/echo-server:1.0

# Expose the deployment
kubectl expose deployment hello-minikube --type=NodePort --port=8080
```

It may take a moment, but your deployment will soon show up when you run:

```bash
kubectl get services hello-minikube
```

### Access Your Application

The easiest way to access this service is to let minikube launch a web browser for you:

```bash
minikube service hello-minikube
```

Alternatively, use kubectl to forward the port:

```bash
kubectl port-forward service/hello-minikube 7080:8080
```

🎉 **Tada!** Your application is now available at **http://localhost:7080/**.

You should be able to see the request metadata in the application output. Try changing the path of the request and observe the changes. Similarly, you can do a POST request and observe the body show up in the output.

## 🛠 Step 5 – Manage Your Cluster

### Cluster Management Commands

```bash
# Pause Kubernetes without impacting deployed applications
minikube pause

# Unpause a paused instance
minikube unpause

# Halt the cluster
minikube stop

# Change the default memory limit (requires a restart)
minikube config set memory 9001

# Browse the catalog of easily installed Kubernetes services
minikube addons list

# Create a second cluster running an older Kubernetes release
minikube start -p aged --kubernetes-version=v1.28.0

# Delete all of the minikube clusters
minikube delete --all
```

## 🔎 Useful Kubernetes Commands

| Action | Command |
|--------|---------|
| Get all pods | `kubectl get pods -A` |
| Get services | `kubectl get services` |
| Get deployments | `kubectl get deployments` |
| Describe pod | `kubectl describe pod <pod-name>` |
| Get pod logs | `kubectl logs <pod-name>` |
| Delete deployment | `kubectl delete deployment <deployment-name>` |
| Apply YAML config | `kubectl apply -f <file.yaml>` |

## 🧹 Cleanup

When you're done with the workshop:

```bash
# Delete the deployment
kubectl delete deployment hello-minikube

# Delete the service
kubectl delete service hello-minikube

# Stop minikube
minikube stop

# (Optional) Delete the cluster completely
minikube delete
```

## 🛠 Troubleshooting

### Minikube Won't Start
```bash
# Check status
minikube status

# Delete and recreate cluster
minikube delete
minikube start

# Use specific driver
minikube start --driver=docker
```

### kubectl Command Not Found
```bash
# Use minikube's kubectl
minikube kubectl -- get pods

# Or install kubectl separately
# Windows: choco install kubernetes-cli
# macOS: brew install kubectl
# Linux: See kubectl installation docs
```

### Dashboard Won't Open
```bash
# Get dashboard URL
minikube dashboard --url

# Then open the URL manually in your browser
```

## 🎯 Summary

In this workshop, you learned how to:
- Install and set up Minikube
- Start a local Kubernetes cluster
- Deploy applications to Kubernetes
- Expose services and access them
- Manage your cluster with basic commands

## 🎯 Next Steps

- Learn about Kubernetes YAML manifests
- Explore ConfigMaps and Secrets
- Try multi-container applications
- Learn about Kubernetes networking
- Explore Helm package manager
- Practice with different deployment strategies

## 📚 Additional Resources

- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Kubernetes Interactive Tutorials](https://kubernetes.io/docs/tutorials/)
