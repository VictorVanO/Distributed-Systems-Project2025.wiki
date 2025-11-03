"Dashboard is a web-based Kubernetes user interface. You can use Dashboard to deploy containerized applications to a Kubernetes cluster, troubleshoot your containerized application, and manage the cluster resources. You can use Dashboard to get an overview of applications running on your cluster, as well as for creating or modifying individual Kubernetes resources (such as Deployments, Jobs, DaemonSets, etc). For example, you can scale a Deployment, initiate a rolling update, restart a pod or deploy new applications using a deploy wizard.

Dashboard also provides information on the state of Kubernetes resources in your cluster and on any errors that may have occurred." - [Kubernetes Documentation](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)

## Installation Steps
- Install Helm using chocolatey
```
choco install kubernetes-helm
```
After installation, check for version using `helm version`.
- Install Kubernetes Dashboard
```
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/
helm repo update
helm install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard -n kubernetes-dashboard --create-namespace
```
- Start Kubernetes dashboard using port-forwarding:
```
kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard-kong-proxy 8443:443
```
- Get service account name:
```
kubectl get sa -n kubernetes-dashboard
```
If there is NOT a "admin-user" service account, create a **"dashboard-admin.yaml"** file then apply it:
```
kubectl apply -f k8s/dashboard-admin.yaml
```
- Then generate the admin-user token to login into the dashboard:
```
kubectl -n kubernetes-dashboard create token admin-user
```
