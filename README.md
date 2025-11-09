# LibreChat on Kind - Research Project

This project contains research and documentation on deploying LibreChat on Kubernetes in Docker (kind).

## Overview

LibreChat is an open-source ChatGPT clone. This repository explores how to deploy it on a local kind cluster for development and testing purposes.

## Prerequisites

- Docker installed and running
- kubectl installed
- kind installed (`brew install kind` or see [kind installation guide](https://kind.sigs.k8s.io/docs/user/quick-start/#installation))
- Basic knowledge of Kubernetes

## Setup

### 1. Install Docker

Ensure Docker is installed and running on your system:

```bash
# Check Docker version
docker --version

# Verify Docker is running
docker ps
```

**Installation guides:**
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (macOS/Windows)
- [Docker Engine](https://docs.docker.com/engine/install/) (Linux)

### 2. Install kubectl

Install kubectl, the Kubernetes command-line tool:

**macOS:**
```bash
brew install kubectl
```

**Linux:**
```bash
# Download latest release to /tmp
curl -L -o /tmp/kubectl "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 /tmp/kubectl /usr/local/bin/kubectl
rm /tmp/kubectl
```

**Windows:**
```powershell
# Using Chocolatey
choco install kubernetes-cli
```

Verify installation:
```bash
kubectl version --client
```

### 3. Install kind

Install kind (Kubernetes in Docker):

**macOS:**
```bash
brew install kind
```

**Linux:**
```bash
# Download binary to /tmp
curl -Lo /tmp/kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x /tmp/kind
sudo mv /tmp/kind /usr/local/bin/kind
```

**Windows:**
```powershell
# Using Chocolatey
choco install kind
```

Or using Go:
```bash
go install sigs.k8s.io/kind@v0.20.0
```

Verify installation:
```bash
kind version
```

### 4. Clone and Setup Project

```bash
# Clone LibreChat repository into project subdirectory (shallow clone, no full history)
git clone --depth 1 https://github.com/danny-avila/LibreChat.git librechat/
```

### 5. Create kind Cluster

Create a new kind cluster for LibreChat:

```bash
kind create cluster --name librechat
```

### 6. Verify Cluster Setup

```bash
# Check cluster status
kubectl cluster-info --context kind-librechat

# List nodes
kubectl get nodes

# Verify kubectl context
kubectl config current-context
```

### 7. Switch kubectl Context (if needed)

If you have multiple clusters, ensure you're using the correct context:

```bash
# List all contexts
kubectl config get-contexts

# Switch to kind-librechat context
kubectl config use-context kind-librechat
```

### 8. Reset Cluster

To reset the cluster (delete and recreate):

```bash
# Delete the existing cluster
kind delete cluster --name librechat

# Recreate the cluster
kind create cluster --name librechat
```

## Project Structure

```
.
├── README.md           # This file
├── .gitignore         # Git ignore rules
├── docs/              # Documentation and research notes
├── manifests/         # Kubernetes manifests
└── scripts/           # Helper scripts for deployment
```

## Getting Started

After completing the setup steps above, you're ready to deploy LibreChat:

### 1. Ensure Cluster is Running

```bash
# Verify cluster is running
kubectl cluster-info --context kind-librechat
kubectl get nodes
```

### 2. Deploy LibreChat

(Instructions to be added as research progresses)

Deployment manifests will be added to the `manifests/` directory as the research progresses.

## Resources

- [LibreChat GitHub](https://github.com/LibreChat/LibreChat)
- [kind Documentation](https://kind.sigs.k8s.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

## Notes

This is a research project. Findings and deployment strategies will be documented in the `docs/` directory.

## License

This research project is for educational purposes.

