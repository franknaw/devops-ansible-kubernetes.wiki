### Install Kubernetes Dashboard


* Install dashboard
  * `kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/master/aio/deploy/recommended.yaml`
* Update service with NodePort attribute. This provides a Service on each host IP address on a static port. 
  * `wget https://raw.githubusercontent.com/kubernetes/dashboard/master/aio/deploy/recommended.yaml`
* Rename downloaded file and edit to add "NodePort"
  * `mv recommended.yaml kubernetes-dashboard-deployment.yml`  
```
kind: Service
apiVersion: v1
metadata:
  labels:
    k8s-app: kubernetes-dashboard
  name: kubernetes-dashboard
  namespace: kubernetes-dashboard
spec:
  ports:
    - port: 443
      targetPort: 8443
  selector:
    k8s-app: kubernetes-dashboard
  type: NodePort
```

* Apply update
  * `kubectl apply -f kubernetes-dashboard-deployment.yml`
* Check status
  * `kubectl get deployments -n kubernetes-dashboard`
* Create modules
  * `kubectl get pods -n kubernetes-dashboard`
* Check service
  * `kubectl get services -n kubernetes-dashboard`
* Create manifest file.  This creates a service account for administrator user.
  * `vi admin-sa.yml`
```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: kube-admin
  namespace: kube-system
```
* Apply
  * `kubectl apply -f admin-sa.yml`

* Create cluster admin role
  * `vi admin-rbac.yml`
```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kube-admin
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: kube-admin
    namespace: kube-system
```
* Apply
  * `kubectl apply -f admin-rbac.yml`

* Create auth token
  * `SA_NAME="kube-admin"`
  * `kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep ${SA_NAME} | awk '{print $1}')`

```
Name:         ttl-controller-token-dfkhh
Namespace:    kube-system
Labels:       <none>
Annotations:  kubernetes.io/service-account.name: ttl-controller
              kubernetes.io/service-account.uid: cebacc75-6566-4e1f-9bc4-d9099fe8ac3a

Type:  kubernetes.io/service-account-token

Data
====
ca.crt:     1066 bytes
namespace:  11 bytes
token:      eyJhbGciOiJSUzI1NiIsImtpZCI6IktBNW5SblZhYnBZUFJNazcycmJ6bkhYc3JvQ0hvTDhyWkNUS0MzWFdDbmcifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlLXN5c3RlbSIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJ0dGwtY29udHJvbGxlci10b2tlbi1kZmtoaCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50Lm5hbWUiOiJ0dGwtY29udHJvbGxlciIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50LnVpZCI6ImNlYmFjYzc1LTY1NjYtNGUxZi05YmM0LWQ5MDk5ZmU4YWMzYSIsInN1YiI6InN5c3RlbTpzZXJ2aWNlYWNjb3VudDprdWJlLXN5c3RlbTp0dGwtY29udHJvbGxlciJ9.1OQVswBjBdu4L0Pmeuj0ggzUOtMbuxTZrzB0QmW9Bf7F4xjhb_874a2Vvvirb-7p79U_y_qK3Q168cA5zPhIDdLCy_SdeulwffP_JJGIfrSeSE0iYjXZYxQt72QMBxq4UFgbLvrjF5z6930ED4ZejS3VLUhofyZ1wwyfeM3pL9vupObD2smuEYQNAknWt7IwBryprFQE8oXQAxQLaaVG887Pb5IJFGcmqduh3-AK5WAdv0bmvtNd5cbBXNJHUVfKwANnUhI6rZzpUna86pXNUrQlGLgJHCY6eAxOwFwvbyGjL4v3eoWGWk7up8n4-yI9G6leTRgYQ9kOI7iQHqugGQ
```
* Show dashboard specs.
  * `kubectl get service -n kubernetes-dashboard | grep dashboard`

* Check pods status
  * `kubectl get pods -o wide --all-namespaces`
* Ensure dashboard runs on master and not any nodes. In My Case.
```
$ kubectl get pods -o wide -n kubernetes-dashboard
kubernetes-dashboard   dashboard-metrics-scraper-79c5968bdc-wkgmp   1/1     Running   0          19s   192.168.1.2     node-1       <none>           <none>
kubernetes-dashboard   kubernetes-dashboard-7448ffc97b-rfxtw        1/1     Running   0          19s   192.168.2.2     node-2       <none>           <none>
```
```
$ kubectl drain node-1 node-2 -n kubernetes-dashboard --ignore-daemonsets --delete-emptydir-data
$ kubectl get pods -o wide -n kubernetes-dashboard
kubernetes-dashboard   dashboard-metrics-scraper-79c5968bdc-rwhlh   1/1     Running   0          43s   192.168.0.4     k8s-master   <none>           <none>
kubernetes-dashboard   kubernetes-dashboard-7448ffc97b-lkxq8        1/1     Running   0          35s   192.168.0.5     k8s-master   <none>           <none>

```

* Start proxy for access
  * `kubectl proxy`
* Create SSH tunnel to master for dashboard access.
  * `ssh -i /home/tnaw/.vagrant.d/insecure_private_key -L 8001:localhost:8001 vagrant@192.168.50.10`
* Open following URL in browser.
  * `http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/`
* Authenticate using token from prior step.


***

### References
* https://github.com/kubernetes/dashboard
* https://www.liquidweb.com/kb/how-to-install-and-configure-the-kubernetes-dashboard/
