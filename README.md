# CI/CD com FastAPI, Docker e Argo CD

Este guia conecta três repositórios:

| Repositório | Papel |
| --- | --- |
| [api-fastapi](https://github.com/Lucasbianchleite/api-fastapi) | Código, testes, Dockerfile e GitHub Actions |
| [k8s-deploy](https://github.com/Lucasbianchleite/k8s-deploy) | Deployment e Service observados pelo Argo CD |
| Este repositório | Documentação do fluxo |

## Fluxo

```text
Pull request → testes e build da imagem
Push em main → testes → imagem no Docker Hub → atualização do manifesto
Argo CD → sincronização do manifesto → Kubernetes
```

A imagem recebe a **SHA completa do commit**, permitindo identificar a versão implantada. O workflow só publica depois da validação e não envia imagens em pull requests.

## Pré-requisitos

- Docker Hub e segredos `DOCKER_USERNAME` e `DOCKER_PASSWORD` em `api-fastapi`.
- Token `GH_PAT` com permissão de escrita no repositório `k8s-deploy`.
- Cluster Kubernetes local, `kubectl` e Argo CD configurados.
- Uma aplicação Argo CD apontando para a branch `main` e a raiz de `k8s-deploy`.

Evite expor o token em URLs de clone ou nos logs do workflow. Revise a permissão mínima e a validade dos segredos.

## Testar a API localmente

```bash
git clone https://github.com/Lucasbianchleite/api-fastapi.git
cd api-fastapi
python -m pip install -r requirements.txt httpx pytest
python -m pytest -q
docker build -t hello-app:local .
docker run --rm -p 8080:8080 hello-app:local
```

Em outro terminal, abra `http://localhost:8080/docs` ou execute `curl http://localhost:8080/health`.

## Validar o deploy

```bash
kubectl apply -f https://raw.githubusercontent.com/Lucasbianchleite/k8s-deploy/main/deployment.yaml
kubectl apply -f https://raw.githubusercontent.com/Lucasbianchleite/k8s-deploy/main/service.yaml
kubectl rollout status deployment/hello-app
kubectl port-forward service/hello-app 8080:8080
```

Quando Argo CD gerencia os manifests, aplique alterações pelo Git e acompanhe a sincronização no painel, evitando mudanças manuais permanentes no cluster. A imagem inicial do manifesto deve apontar para uma versão que já ofereça `/health`.

## Diagnóstico rápido

| Sintoma | Verificação |
| --- | --- |
| Testes falham | `python -m pytest -q` no repositório da API |
| Imagem não publica | Segredos do Docker Hub e logs do job `publish` |
| Manifesto não atualiza | Permissão do token `GH_PAT` e estado de `k8s-deploy` |
| Pod não fica pronto | `kubectl describe pod`, logs e endpoint `/health` |
| Argo CD não sincroniza | URL, branch, path e permissões do repositório |
