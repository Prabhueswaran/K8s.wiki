# `Installing kubeadm, kubelet and kubectl`
Ref: [Ref Link](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
## `Debian Based Distribution` 
> `swapoff -a`

- Update the apt package index and install packages needed to use the Kubernetes apt repository:

> `sudo apt-get update`
>
> `sudo apt-get install -y apt-transport-https ca-certificates curl`

- Download the Google Cloud public signing key:

> `sudo curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg`

- Add the Kubernetes apt repository:

> `echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list`

- Update apt package index, install kubelet, kubeadm and kubectl, and pin their version:

> `sudo apt-get update`
>
> `sudo apt-get install -y kubelet kubeadm kubectl`
>
> `sudo apt-mark hold kubelet kubeadm kubectl`
>
> `sudo systemctl enable kubectl`


