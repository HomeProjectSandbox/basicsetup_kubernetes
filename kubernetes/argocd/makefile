repo_secrets_file := .secrets/repositories.yaml

install:
	helm repo add argo https://argoproj.github.io/argo-helm
	helm repo update

check:
	kubectl config view --minify

install_mychart:
	cd myargo && helm dependency update
	cd myargo && helm dependency build
	cd myargo && helm install myargo . --namespace argocd --create-namespace

.PHONY: update_mychart
update_mychart:
	cd myargo && helm dependency update
	cd myargo && sudo helm upgrade myargo . --namespace argocd --kubeconfig /etc/rancher/k3s/k3s.yaml

uninstall_mychart:
	cd myargo && helm uninstall myargo -n argocd

.PHONY: create_repo_secrets apply_repo_secrets

create_repo_secrets: SHELL := /bin/bash
create_repo_secrets:
	@set -eu; \
	manifest='$(repo_secrets_file)'; \
	printf 'Create Argo CD repository secrets in %s\n' "$$manifest"; \
	IFS= read -r -p 'GitHub username: ' username; \
	IFS= read -rs -p 'GitHub personal access token: ' token; \
	printf '\n'; \
	if [[ -z "$$username" || -z "$$token" ]]; then \
		printf 'A GitHub username and token are required.\n' >&2; \
		exit 1; \
	fi; \
	umask 077; \
	mkdir -p "$${manifest%/*}"; \
	temporary=$$(mktemp "$$manifest.XXXXXX"); \
	trap 'rm -f -- "$$temporary"' EXIT; \
	printf '%s\n' \
		'apiVersion: v1' \
		'kind: Secret' \
		'metadata:' \
		'  name: private-repo-chart' \
		'  namespace: argocd' \
		'  labels:' \
		'    argocd.argoproj.io/secret-type: repository' \
		'stringData:' \
		'  type: git' \
		'  url: https://github.com/HomeProjectSandbox/basicsetup_kubernetes.git' \
		'  project: default' \
		"  username: '$${username//\'/\'\'}'" \
		"  password: '$${token//\'/\'\'}'" \
		'---' \
		'apiVersion: v1' \
		'kind: Secret' \
		'metadata:' \
		'  name: private-repo-config' \
		'  namespace: argocd' \
		'  labels:' \
		'    argocd.argoproj.io/secret-type: repository' \
		'stringData:' \
		'  type: git' \
		'  url: https://github.com/HomeProjectSandbox/basicsetup_kubernetes_config.git' \
		'  project: default' \
		"  username: '$${username//\'/\'\'}'" \
		"  password: '$${token//\'/\'\'}'" > "$$temporary"; \
	mv -f -- "$$temporary" "$$manifest"; \
	printf 'Saved %s\n' "$$manifest"

apply_repo_secrets:
	@test -f '$(repo_secrets_file)' || { printf 'Run make create_repo_secrets first.\n' >&2; exit 1; }
	sudo kubectl apply --server-side -f '$(repo_secrets_file)'
