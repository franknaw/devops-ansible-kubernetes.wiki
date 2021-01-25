### Install Kubernetes Dashboard


* Install dashboard
  * `kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0/aio/deploy/recommended.yaml`

* Check pods status
  * `kubectl get pods -o wide --all-namespaces`
* Ensure dashboard runs on master and not any nodes.
```
In my case.
$ kubectl drain node-1 node-2 -n kubernetes-dashboard --ignore-daemonsets --delete-emptydir-data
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
