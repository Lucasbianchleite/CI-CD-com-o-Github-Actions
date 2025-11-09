# 🚀 CI/CD com FastAPI + Docker + GitHub Actions + Argo CD

Este projeto demonstra uma pipeline completa de **Integração Contínua (CI)** e **Entrega Contínua (CD)** para uma API **FastAPI**, utilizando:

- 🐳 **Docker** e **Docker Hub**
- ⚙️ **GitHub Actions**
- ☸️ **Kubernetes (Rancher Desktop)**
- 🔁 **Argo CD (GitOps)**

---

## 📦 Estrutura do Projeto

```
api-fastapi/
├── .github/
│   └── workflows/
│       └── ci-cd.yml         # Pipeline GitHub Actions
├── app/
│   ├── main.py               # API principal
│   ├── requirements.txt      # Dependências
│   └── Dockerfile            # Build da imagem
└── README.md                 # Documentação
```

---

## ⚙️ Tecnologias

| Tecnologia | Função |
|-------------|--------|
| **FastAPI** | Framework web para API Python |
| **Docker** | Containerização da aplicação |
| **Docker Hub** | Registro remoto de imagens |
| **GitHub Actions** | CI/CD automatizado |
| **Argo CD** | Entrega contínua (GitOps) |
| **Rancher Desktop** | Ambiente Kubernetes local |

---

## 🧠 Conceito da Pipeline

A pipeline executa as seguintes etapas automaticamente:

1. **Build da imagem Docker**
2. **Push da imagem para o Docker Hub**
3. **Atualização do repositório `k8s-deploy`**
4. **Argo CD detecta a mudança e aplica o novo deploy no cluster Kubernetes**

---

## 🔑 Secrets necessárias no GitHub

Adicione no repositório `api-fastapi` os seguintes **Secrets**:

| Nome | Valor | Descrição |
|------|--------|-----------|
| `DOCKER_USERNAME` | seu usuário Docker Hub | para login no Docker Hub |
| `DOCKER_PASSWORD` | token de acesso Docker | para push da imagem |
| `GH_PAT` | Personal Access Token do GitHub | permite atualizar `k8s-deploy` |

> 🔒 **Importante:** O `GH_PAT` deve ter permissão `repo:contents` (gravação em repositórios).

---

## 🧩 Arquivo `.github/workflows/ci-cd.yml`

```yaml
name: build-and-deploy

on:
  push:
    branches:
      - main

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout código
        uses: actions/checkout@v4

      - name: Login no Docker Hub
        run: echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin

      - name: Obter short SHA
        id: vars
        run: echo "SHORT_SHA=$(git rev-parse --short HEAD)" >> $GITHUB_ENV

      - name: Build e push da imagem Docker
        run: |
          docker build -t ${{ secrets.DOCKER_USERNAME }}/lucas-repositore:${{ env.SHORT_SHA }} .
          docker push ${{ secrets.DOCKER_USERNAME }}/lucas-repositore:${{ env.SHORT_SHA }}

      - name: Atualizar repositório de manifests
        env:
          GH_PAT: ${{ secrets.GH_PAT }}
        run: |
          git clone https://${GH_PAT}@github.com/Lucasbianchleite/k8s-deploy.git
          cd k8s-deploy
          sed -i "s#image: .*\$#image: ${{ secrets.DOCKER_USERNAME }}/lucas-repositore:${{ env.SHORT_SHA }}#" deployment.yaml
          git config user.name "github-actions"
          git config user.email "actions@github.com"
          git add .
          git commit -m "Atualiza imagem para ${{ secrets.DOCKER_USERNAME }}/lucas-repositore:${{ env.SHORT_SHA }}" || echo "Nada para commitar"
          git push
```

---

## ⚙️ Deploy com Argo CD

1. Acesse o Argo CD (`http://localhost:8080`).
2. Crie um novo **App**:
   - **Repo URL:** `https://github.com/Lucasbianchleite/k8s-deploy`
   - **Path:** `.`
   - **Cluster:** `https://kubernetes.default.svc`
   - **Namespace:** `default`
3. Sincronize a aplicação.

---

## 🧪 Teste

Após sincronizar, execute:

```bash
kubectl get pods
kubectl port-forward svc/hello-service 8080:80
```

Acesse: http://localhost:8080/

---

## 🖼️ Evidências Esperadas

- ✅ Build e push da imagem no Docker Hub
- ✅ Atualização automática dos manifests (`deployment.yaml`)
- ✅ Aplicação sincronizada no Argo CD
- ✅ Pod rodando (`kubectl get pods`)
- ✅ API acessível com nova mensagem
