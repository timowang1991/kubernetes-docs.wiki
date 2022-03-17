# Installation

## Linux

* Refer to official doc: [Install and Set Up kubectl on Linux](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

<br/><br/>

# Set up kubectl for accessing gcp cluster

## Prerequisite
* `gcloud` command installed (see [official installation guide](https://cloud.google.com/sdk/docs/install-sdk#mac))
```
./google-cloud-sdk/install.sh
./google-cloud-sdk/bin/gcloud init
```

## Configure cluster access for kubectl
* [see official doc](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl)
```
gcloud container clusters get-credentials <cluster_name>
```