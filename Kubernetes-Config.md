#### Vagrant and Ansible configs

* Vagrant file for provisioning virtual machine environments.
  * https://github.com/franknaw/devops-ansible-kubernetes/blob/master/kubernetes/Vagrantfile

* Ansible file for provisioning Kubernetes master node.
  * https://github.com/franknaw/devops-ansible-kubernetes/blob/master/kubernetes/kubernetes-setup/master-playbook.yml

* Ansible file for provisioning Kubernetes secondary nodes.
  * https://github.com/franknaw/devops-ansible-kubernetes/blob/master/kubernetes/kubernetes-setup/node-playbook.yml

***

#### Managing the cluster

* Bring cluster up.
  * `vagrant up`
* Stop cluster.
  * `vagrant halt`
* Destroy cluster
  * `vagrant destroy`

* Connect to master node
  * `vagrant ssh k8s-master`
* Connect to secondary nodes
  * `vagrant ssh node-1`
  * `vagrant ssh node-2`

* Connect to master node and run some Kubernetes commands 
  * `kubectl get nodes`
  * `kubectl cluster-info`
  * `kubectl describe node node-1`
* List all services in the namespace
  * `kubectl get services`
* List all pods in all namespaces
  * `kubectl get pods --all-namespaces`
* List all pods in the current namespace, with more details
  * `kubectl get pods -o wide`
* List a particular deployment
  * `kubectl get deployment my-dep`
* List all pods in the namespace
  * `kubectl get pods`
* Get a pod's YAML
  * `kubectl get pod my-pod -o yaml`
* `https://192.168.50.10:6443/api/v1/namespaces/kube-public/configmaps/cluster-info?timeout=10s`
* Get list of APIS
  * `kubectl api-resources -o wide`
* Get list of sub APIS
```
for kind in `kubectl api-resources | tail +2 | awk '{ print $1 }' | sort`; do kubectl explain $kind ; done | grep -e "KIND:" -e  "VERSION:" | awk '{print $2}' | paste -sd' \n'
```
```
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/node.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/coordination.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/rbac.authorization.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/crd.projectcalico.org/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/authorization.k8s.io/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/authorization.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/scheduling.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/authorization.k8s.io/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/storage.k8s.io/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/authentication.k8s.io/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/flowcontrol.apiserver.k8s.io/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/coordination.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/authorization.k8s.io/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/authorization.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/scheduling.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/node.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/extensions/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/apiextensions.k8s.io/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/certificates.k8s.io/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/certificates.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/scheduling.k8s.io/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/admissionregistration.k8s.io/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/discovery.k8s.io/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/node.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/apiextensions.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/crd.projectcalico.org/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/policy/v1beta1?timeout=32s
GET:https://192.168.50.10:6443/apis/node.k8s.io/v1?timeout=32s
GET:https://192.168.50.10:6443/apis/scheduling.k8s.io/v1?timeout=32s
```

***

#### TODO Provision Mongos and Web stacks.

***

#### References
* https://kubernetes.io/blog/2019/03/15/kubernetes-setup-using-ansible-and-vagrant/
* https://docs.projectcalico.org/archive/v3.17/getting-started/kubernetes/quickstart
* https://kubernetes.io/docs/reference/kubectl/cheatsheet/
