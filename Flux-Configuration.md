What is Flux used for, and how to configure it.

Steps:
- Install Flux (using chocolatey)
```
choco install flux
```
- Docker Hub Access Token
  - https://app.docker.com/accounts/[username]/settings/personal-access-tokens
  - Generate a new token with Read, Write, Delete permissions
  - Save this token somewhere (ex: .env)
- GitHub Token 
  - https://github.com/settings/tokens
  - Generate new token (classic) with these permissions: admin:public_key, repo, workflow, write:packages
  - Save this token somewhere (ex: .env)
- GitHub Deploy Key
  - Go on your GitHub project repository
  - Settings, Deploy Key, Add deploy key
  - Give it any name and check Allow write access
  - Use this command in your project to get your Flux ssh public key, and paste it in the Key section:
```
kubectl get secret flux-system -n flux-system -o jsonpath="{.data.identity\.pub}" | base64 --decode
```
- GitHub Secrets
  - Go on your GitHub project repository
  - Settings, Secrets and variables, Actions, New repository secret (2x)
  - Name: DOCKERHUB_USERNAME, Secret: Your Docker Hub username
  - Name: DOCKERHUB_TOKEN, Secret: Your Docker Hub Access Token generated earlier
- Install FluxCD in your cluster, create a namespace "flux-system" and configure Flux to watch your repository:
```
# Définir les variables d'environnement
export GITHUB_TOKEN=your-github-token-generated-earlier
export GITHUB_USER=your-github-username
export GITHUB_REPO=your-github-repository-name

# Bootstrap Flux
flux bootstrap github \
  --owner=$GITHUB_USER \
  --repository=$GITHUB_REPO \
  --branch=main \
  --path=./flux \
  --personal
```