Now use the command for managing Pods


// create service for k8s
kubectl get pv

kubectl get pvc

kubectl get pods

NAME               READY   STATUS    RESTARTS   AGE
pod-with-storage   1/1     Running   0          19m


kubectl exec -it pod-with-storage -- sh

echo "Hello Kubernetes" > /data/test.txt

kubectl delete pod pod-with-storage

kubectl apply -f pod-with-volume.yaml

kubectl exec -it pod-with-storage -- sh

cat /data/test.txt // it will show Hello Kubernetes because data is persistent
