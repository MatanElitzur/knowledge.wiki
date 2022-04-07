* kubectl apply -f <File Name> --> kubectl apply -f k8s/client-deplyment.yaml
* kubectl apply -f <Directory Name> --> kubectl apply -f k8s  --> Apply all config files IN k8s folder at the same time. 
* kubectl get deployments
* kubectl get pods
* kubectl get services
* kubectl get storageclass --> We get all the options for K8's to create a persistence volume.
* kubectl get pv --> get persistence volumes (gets the actual volume instances)
* kubectl get pvc --> get all the difference volumes claims
* kubectl get secrets
* kubectl create secret <secret_type> <secret_name> --from-literal key=value --> Kubectl create secret generic mypassword --from-literal  password=abcd1234
* kubectl delete deployment < Deployment Name > --> kubectl delete deployment client-deplyment --> remove an object
* kubectl delete service < Service Name > --> kubectl delete service client-node-port
* kubectl logs < Pod Name > --> kubectl logs server-deployment-58f77c7889-5gjl4
* kubectl describe storageclass --> We will get more info
* kubectl describe pod <Pod Name>
