# Install argocd

setup:
https://medium.com/@wadexu007/mastering-argocd-installation-github-integration-and-rbac-configuration-for-seamless-continuous-627674c3d747


testing:
```
export KUBECONFIG=<path>    #/dummy/dummy/new-config.yaml
kind create cluster

```


```
helm repo add argo https://argoproj.github.io/argo-helm


kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```


but declarativ setup:
https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/


```
#after port forward the corresponding service
#username: admin
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

#login with argocd cli:
argocd login localhost:8080 --username admin

#to change pw
argocd account update-password
```


## GitHub integration

Create a fine-grained GitHub personal access token for the `HomeProjectSandbox`
organization with read-only **Contents** access to `basicsetup_kubernetes_config`.
Argo CD accesses the public `basicsetup_kubernetes` chart repository anonymously.

From `kubernetes/argocd`, run the Make target and enter your GitHub username and
token. The token prompt hides your input.

```sh
make create_repo_secrets
```

The target writes `.secrets/repositories.yaml` with owner-only permissions
(`0600`). Git ignores the `.secrets/` directory. The manifest contains two
repository Secrets for the Argo CD `default` project.

- `private-repo-chart` registers the public `basicsetup_kubernetes` repository.
- `private-repo-config` registers `basicsetup_kubernetes_config` with the GitHub
  username and token you entered.

After installing Argo CD, apply both Secrets to the `argocd` namespace in your
current Kubernetes context.

```sh
make apply_repo_secrets
```

If a token is exposed, revoke it in GitHub and create a replacement. Run both
targets again to update the local manifest and the cluster.

```
k port-forward -n argocd svc/myargo-argocd-server 8080:80

```
