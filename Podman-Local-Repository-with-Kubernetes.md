### Setup local repository
* `sudo mkdir -p /var/lib/registry`
* `sudo podman run --privileged -d --name registry -p 5000:5000 -v /var/lib/registry:/var/lib/registry --restart=always registry:2`
* `sudo vi /etc/containers/registries.conf`
* In section `[registries.insecure]`
* Change `registries = []` to `registries = ['localhost:5000']`
* `sudo systemctl restart podman`

### Enable Kubernetes Docker access
* This also captured in the node [Playbooks](https://github.com/franknaw/devops-ansible-kubernetes/tree/master/kubernetes/kubernetes-setup)
* Edit/Create file `/etc/docker/daemon.json`
  * Add `{"insecure-registries": ["192.168.1.160:5000"]}` 
* Edit file `/etc/default/docker`
  * Add `DOCKER_OPTS="--config-file=/etc/docker/daemon.json"`
* Restart docker `sudo service docker restart`
  * Check for new config `docker info`

### Test Kubernetes access
* Create a private registry pod
* Get template from `wget -O my-private-reg-pod.yaml https://k8s.io/examples/pods/private-reg-pod.yaml`
```
apiVersion: v1
kind: Pod
metadata:
  name: private-reg
spec:
  containers:
  - name: private-reg-container
    image: hello-world:latest
    ports:
      - containerPort: 5000

  imagePullSecrets:
  - name: TheAuthKey # replace with "TheAuthKey" from results below 
```
* Create secret registry 
```
kubectl create secret docker-registry regcred --docker-server=192.168.2.160 --docker-username=userName --docker-password=thePass
```
* Get the encoded secret
  * `kubectl get secret regcred --output="jsonpath={.data.\.dockerconfigjson}" | base64 --decode`
  * Output: `{"auths":{"192.168.2.160":{"username":"myUser","password":"myPass","auth":"TheAuthKey"}}`
* Apply pod: `kubectl apply -f my-private-reg-pod.yaml`
* Get status `kubectl describe pod private-reg`

### Create image and push to repository
* Image template "for my specif needs"
```
FROM centos:latest
RUN yum -y update && yum -y upgrade
RUN yum -y install java wget net-tools
RUN java -version
WORKDIR /opt/tomcat/webapps
EXPOSE 8080
CMD ["/opt/tomcat/bin/catalina.sh", "run"]
```
* Build image: `sudo podman build --format docker -t localhost:5000/web-tomcat8 -f Dockerfile.centos`
* Push image to local repo: `podman push --creds=user:pass 497e66e0b856 localhost:5000/web-tomcat8:latest`




### References 
* https://www.techrepublic.com/article/how-to-set-up-a-local-image-repository-with-podman/
* https://thenewstack.io/tutorial-host-a-local-podman-image-registry/
* https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/
* https://www.mankier.com/package/podman
* https://www.middlewareinventory.com/blog/docker-tomcat-example-dockerfile-sample/
* https://www.sitepoint.com/how-to-build-an-image-with-the-dockerfile/

