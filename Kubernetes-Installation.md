
### kubectl
* curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
* sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
* echo "source <(kubectl completion bash)" >> ~/.bashrc

### minikube
* curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
* sudo install minikube-linux-amd64 /usr/local/bin/minikube
* minikube start
* minikube kubectl -- get po -A

### eksctl
* curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
* sudo mv /tmp/eksctl /usr/local/bin


***
### References
* https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/
* https://kubernetes.io/docs/setup/
* https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/
* https://minikube.sigs.k8s.io/docs/start/#what-youll-need



***
### Notes
* `invalid apiVersion client.authentication.k8s.io/v1alpha1`
* Run `pip3 install awscli --upgrade --user`
