   
   
* kubectl create -f D:\Technology\Kubernetes\taskmanager\postgres-deploy.yaml
* kubectl create -f D:\Technology\Kubernetes\taskmanager\springboot-deploy.yaml
* kubectl create -f D:\Technology\Kubernetes\taskmanager\angular-deploy.yaml


* kubectl create -f D:\Technology\Kubernetes\taskmanager\postgres-service.yaml
* kubectl create -f D:\Technology\Kubernetes\taskmanager\springboot-service.yaml

* kubectl create -f D:\Technology\Kubernetes\taskmanager\angular-service.yaml


* kubectl create -f D:\Technology\Kubernetes\taskmanager\postgres-pod.yaml

* kubectl create -f D:\Technology\Kubernetes\taskmanager\springboot-pod.yaml

* kubectl create -f D:\Technology\Kubernetes\taskmanager\postgres-pod.yaml


http://192.168.99.100:30007/api/tasks

https://www.oreilly.com/content/how-to-manage-docker-containers-in-kubernetes-with-java/


docker rm -f $(docker ps -a -q)q
docker container stop $(docker ps -a -q) (Stop all containers)
docker container rm $(docker ps -a -q)
