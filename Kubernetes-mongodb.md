
* Create namespace
```
kubectl create namespace mongodb
git clone https://github.com/mongodb/mongodb-kubernetes-operator.git
cd mongodb-kubernetes-operator
kubectl create -f deploy/crds/mongodb.com_mongodb_crd.yaml
kubectl create -f deploy/ --namespace mongodb
```

```
vagrant@k8s-master:~/mongodb-kubernetes-operator$
 kubectl create -f deploy/crds/mongodb.com_mongodb_crd.yaml
Warning: apiextensions.k8s.io/v1beta1 CustomResourceDefinition is deprecated in v1.16+, unavailable in v1.22+; 
use apiextensions.k8s.io/v1 CustomResourceDefinition customresourcedefinition.apiextensions.k8s.io/mongodb.mongodb.com created
```

```
kubectl create -f deploy/ --namespace mongodb
error: unable to recognize "deploy/kustomization.yaml": no matches for kind "Kustomization" in version "kustomize.config.k8s.io/v1beta1"
```
