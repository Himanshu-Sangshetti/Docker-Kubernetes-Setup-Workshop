# 🛠 Container & Kubernetes Workshop

Welcome to the comprehensive Container and Kubernetes workshop! This hands-on workshop will take you through the fundamentals of containerization with Docker and orchestration with Kubernetes.

## 🎯 Workshop Overview

This workshop is divided into two main sections:

### 🐳 **Docker Workshop**
Learn containerization fundamentals by building and running a Node.js todo application in Docker containers.

**What you'll learn:**
- Understanding Docker concepts and terminology
- Writing Dockerfiles
- Building container images
- Running containers
- Managing containers and images
- Container networking and port mapping

### ☸️ **Kubernetes Workshop** 
Learn container orchestration using Minikube to run Kubernetes locally.

**What you'll learn:**
- Setting up a local Kubernetes cluster with Minikube
- Deploying applications to Kubernetes
- Exposing services
- Managing deployments
- Using kubectl command-line tool
- Kubernetes dashboard

## 📋 Prerequisites

### ⚠️ **IMPORTANT: Download Before the Workshop**

Please download and install the following software **BEFORE** attending the workshop to save time:

#### 🐳 **Docker Desktop** (Required)
- **Windows**: [Download Docker Desktop for Windows](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe)
- **macOS**: [Download Docker Desktop for Mac](https://desktop.docker.com/mac/main/amd64/Docker.dmg)
- **Linux**: [Install Docker Engine](https://docs.docker.com/engine/install/)

#### 📁 **Git** (Required)
- **Windows**: [Download Git for Windows](https://github.com/git-for-windows/git/releases/latest/download/Git-2.42.0.2-64-bit.exe)
- **macOS**: [Download Git for macOS](https://git-scm.com/download/mac) or use `brew install git`
- **Linux**: Use your package manager (`sudo apt install git` or `sudo yum install git`)

#### 📝 **Visual Studio Code** (Recommended)
- **All Platforms**: [Download VS Code](https://code.visualstudio.com/download)
- **Alternative**: Any text editor (Notepad++, Sublime Text, etc.)

#### ☸️ **Minikube** (For Kubernetes Workshop)
- **Windows**: [Download minikube installer](https://github.com/kubernetes/minikube/releases/latest/download/minikube-installer.exe)
- **macOS**: Use Homebrew `brew install minikube` or [direct download](https://github.com/kubernetes/minikube/releases/latest/download/minikube-darwin-amd64)
- **Linux**: [Installation instructions](https://minikube.sigs.k8s.io/docs/start/)

### System Requirements
- **OS**: Windows 10/11, macOS, or Linux
- **RAM**: 4GB minimum (8GB recommended)
- **Disk Space**: 20GB free space
- **CPU**: 2 cores minimum
- **Internet**: Stable internet connection for downloads

### Verify Installation
Run these commands to verify your setup:

```bash
# Check Docker
docker --version
docker run hello-world

# Check Git
git --version

# Check available resources
docker system df
```

## 🚀 Getting Started

### Clone the Workshop Repository

```bash
git clone <your-workshop-repo-url>
cd docker-workshop
```

### Choose Your Path

Navigate to the workshop section you want to start with:

#### 🐳 Start with Docker
```bash
cd docker
# Follow the README.md in the docker folder
```

#### ☸️ Start with Kubernetes
```bash
cd kubernetes  
# Follow the README.md in the kubernetes folder
```

## 📂 Repository Structure

```
docker-workshop/
│
├── README.md                 # This file - main workshop overview
│
├── docker/                   # Docker workshop
│   ├── README.md            # Docker workshop instructions
│   ├── Dockerfile           # Container configuration
│   ├── package.json         # Node.js dependencies
│   ├── src/                 # Application source code
│   │   ├── index.js
│   │   ├── static/
│   │   └── ...
│   └── ...
│
└── kubernetes/               # Kubernetes workshop
    ├── README.md            # Kubernetes workshop instructions
    └── ...
```

## 🎓 Recommended Learning Path

### Beginner Path
1. **Start with Docker workshop** - Learn containerization basics
2. **Complete all Docker exercises** - Get comfortable with containers
3. **Move to Kubernetes workshop** - Learn orchestration
4. **Practice with both** - Combine Docker and Kubernetes skills

### Experienced Path
- If you're familiar with Docker, jump directly to the Kubernetes workshop
- If you're new to containers, start with Docker

## 🛠 Workshop Support

### Getting Help
- Check the troubleshooting sections in each workshop README
- Ask your instructor during live sessions
- Use the issues section of this repository

### Common Issues
- **Docker not starting**: Ensure Docker Desktop is running
- **Port conflicts**: Use different ports if 3000 or 7080 are in use
- **Permission issues**: Run terminals as administrator when needed
- **Memory issues**: Close other applications to free up RAM

## 🧹 Cleanup

After completing the workshops, clean up your system:

```bash
# Stop all containers
docker stop $(docker ps -q)

# Remove all containers
docker rm $(docker ps -aq)

# Remove all images (optional)
docker rmi $(docker images -q)

# Stop minikube
minikube stop

# Delete minikube cluster (optional)
minikube delete
```

## 🎯 Learning Objectives

By the end of this workshop, you will be able to:

✅ **Docker Skills:**
- Write Dockerfiles for various applications
- Build and manage container images
- Run containers with proper networking
- Debug container issues
- Understand Docker best practices

✅ **Kubernetes Skills:**
- Set up local Kubernetes environments
- Deploy applications to Kubernetes
- Manage pods, services, and deployments
- Use kubectl effectively
- Understand Kubernetes architecture basics

## 📚 Additional Resources

### Docker Resources
- [Docker Official Documentation](https://docs.docker.com/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)

### Kubernetes Resources
- [Kubernetes Official Documentation](https://kubernetes.io/docs/)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

### Practice Platforms
- [Docker Playground](https://labs.play-with-docker.com/)
- [Kubernetes Playground](https://labs.play-with-k8s.com/)
- [Katacoda Interactive Learning](https://www.katacoda.com/)

## 🤝 Contributing

Found an issue or want to improve the workshop? Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This workshop is provided under the MIT License. Feel free to use and modify for educational purposes.

---

**Happy Learning! 🚀**

Ready to dive into containers and Kubernetes? Start with the [Docker Workshop](./docker/README.md) or jump to [Kubernetes Workshop](./kubernetes/README.md)!