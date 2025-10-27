What is Flux used for, and how to configure it.

## Steps
- Install Flux (using chocolatey)
```
choco install flux
```
- Docker Hub Access Token
  - https://app.docker.com/accounts/[username]/settings/personal-access-tokens
  - Generate a new token with Read, Write, Delete permissions
  - Save this token somewhere (ex: .env)
- GitHub Access Token 
  - https://github.com/settings/tokens
  - Generate new token (classic) with these permissions: admin:public_key, repo, workflow, write:packages
  - Save this token somewhere (ex: .env)
- GitHub Secrets
  - Go on your GitHub project repository
  - Settings, Secrets and variables, Actions, New repository secret (2x)
  - Name: DOCKERHUB_USERNAME, Secret: Your Docker Hub username
  - Name: DOCKERHUB_TOKEN, Secret: Your Docker Hub Access Token generated earlier
- Install FluxCD in your cluster, create a namespace "flux-system" and configure Flux to watch your repository:
```
export GITHUB_TOKEN=your-github-access-token
export GITHUB_USER=your-github-username
export GITHUB_REPO=your-github-repository-name

flux bootstrap github \
  --owner=$GITHUB_USER \
  --repository=$GITHUB_REPO \
  --branch=main \
  --path=./flux \
  --personal
```
- Create Docker Hub secret in Kubernetes to pull images
```
# Create secret to allow Kubernetes to pull images
kubectl create secret docker-registry dockerhub-credentials \
  --docker-server=docker.io \
  --docker-username=your-dockerhub-username \
  --docker-password=your-dockerhub-access-token \
  --namespace=flux-system

# Check that the secret has been created
kubectl get secrets -n flux-system
```
- Create flux [image automation file](https://github.com/VictorVanO/Distributed-Systems-Project2025/blob/main/k8s/image-automation.yaml) then apply it:
```
kubectl apply -f k8s/image-automation.yaml
```
- GitHub Deploy Key
  - Go on your GitHub project repository
  - Settings, Deploy Key, Add deploy key
  - Give it any name and check Allow write access
  - Use this command in your project to get your Flux ssh public key, and paste it in the Key section:
```
kubectl get secret flux-system -n flux-system -o jsonpath="{.data.identity\.pub}" | base64 --decode
```
- Force reconciliation to allow Flux to push changes in your repo
```
flux reconcile source git flux-system --namespace flux-system
flux reconcile image update scalable-project-app --namespace flux-system
```

## Debug commands
- Check for every missing/failing pods in flux-system
```
kubectl get pods -n flux-system
```
You are looking for **helm-controller, image-automation-controller, image-reflector-controller, kustomize-controller, notification-controller and source-controller** to be in a **"Running"** state.

- If you see **"CrashLoopBackOff"** status on some components, they could be failing because their CRDs are missing. You need to reinstall the missing CRDs:
```
flux install --components-extra=image-reflector-controller,image-automation-controller, ...[other missing CRDs]

# Restart the controllers
kubectl rollout restart deploy/[controller-name] -n flux-system

# Verify pods are Running
kubectl get pods -n flux-system
```
- Then confirm the CRDs have been installed:
```
kubectl get crds | Select-String "image.toolkit.fluxcd.io"

# Expected output:
imagerepositories.image.toolkit.fluxcd.io
imagepolicies.image.toolkit.fluxcd.io
imageupdateautomations.image.toolkit.fluxcd.io
```

- Others:
```
# Check if image was scanned
flux get image repository scalable-project-app

# Get all images
flux get image policy scalable-project-app                        

# Check image in use
kubectl get deployment scalable-project-deployment -o jsonpath='{.spec.template.spec.containers[0].image}'

# Get CRDs versions
kubectl get deployments -n flux-system -o jsonpath="{range .items[*]}{.metadata.name}: {.spec.template.spec.containers[0].image}{'\n'}{end}"
```