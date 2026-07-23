Now use the command for managing Pods

kubectl apply -f pod.yaml  [ To create a Pod using commands ]
kubectl get pods [ see all the pods ]
kubectl create deployment pizza-deployment –image=kubebase/echo-server:1.0 [ create deployment ]
kubectl scale deployment pizza-deployment –replicas=3  
kubectl get pods [ see all the pods ]
kubectl delete deployment pizza-deployment 

// create service for k8s
kubectl apply -f deployment.yaml  [ to run pod ]
kubectl apply -f service-nodeport.yaml  [ to run service ]
kubectl get svc [ to see whether the services are running or not ]
minikube service welcome-service [ open and access welcome service in browser ]
kubectl delete -f deployment.yaml [ delete pods ]
kubectl delete -f service-nodeport.yaml [ remove ports from pods ]


