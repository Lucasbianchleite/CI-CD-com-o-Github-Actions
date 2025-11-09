# 🚀 CI/CD com FastAPI, Docker, GitHub Actions e Argo CD (Rancher Desktop)

Este projeto demonstra a implementação **completa de um pipeline CI/CD** com **GitHub Actions**, **Docker Hub** e **Argo CD** (GitOps) para implantar uma API **FastAPI** em um cluster Kubernetes local utilizando o **Rancher Desktop**.

---

## 🎯 Objetivo

Automatizar o ciclo completo de desenvolvimento, build, deploy e execução de uma aplicação FastAPI simples, usando:

- **GitHub Actions** → CI/CD
- **Docker Hub** → Container Registry
- **Argo CD** → Entrega Contínua (GitOps)
- **Rancher Desktop** → Cluster Kubernetes local

---

## ⚙️ Tecnologias Utilizadas

| Tecnologia | Função |
|-------------|--------|
| **Python 3.10+** | Linguagem da API |
| **FastAPI + Uvicorn** | Framework web |
| **Docker / Docker Hub** | Containerização e registro |
| **GitHub Actions** | Automação de build e deploy |
| **Kubernetes (Rancher Desktop)** | Cluster local |
| **Argo CD** | Gerenciamento GitOps |

---

## ✅ Pré-requisitos

- Windows 10/11 com WSL2
- Conta no **GitHub**
- Conta no **Docker Hub**
- **Rancher Desktop** com Kubernetes habilitado (v1.28+)
- **kubectl** configurado (`kubectl get nodes`)
- **Argo CD** instalado no cluster
- **Git** e **Python** instalados

---

## 📁 Estrutura dos Repositórios

| Repositório | Função |
|--------------|--------|
| [api-fastapi](https://github.com/Lucasbianchleite/api-fastapi) | Contém o código da API, Dockerfile e workflow do GitHub Actions |
| [k8s-deploy](https://github.com/Lucasbianchleite/k8s-deploy) | Contém os manifests Kubernetes (Deployment, Service) observados pelo Argo CD |

---
api-fastapi
## 🧩 Etapa 1 – Criação da Aplicação FastAPI

**Arquivo `main.py`**
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"message": "Hello World!"}
```

**Arquivo `requirements.txt`**
```
fastapi
uvicorn
```

**Arquivo `Dockerfile`**
```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
```

**Teste local**
```bash
docker build -t hello-app .
docker run -p 8082:8080 hello-app
# → http://localhost:8082
```

📸 *Print esperado:* Navegador exibindo `{"message": "Hello World!"}`

---

## 🧰 Etapa 2 – Pipeline CI/CD com GitHub Actions

Crie os segredos no repositório `api-fastapi`:

| Nome | Valor |
|------|--------|
| `DOCKER_USERNAME` | lucasdockerrp |
| `DOCKER_PASSWORD` | Token do Docker Hub |
| `GH_PAT` | Personal Access Token com permissão `repo:contents write` |

**Arquivo `.github/workflows/cicd.yaml`**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ "main" ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout do código
        uses: actions/checkout@v4

      - name: Login no Docker Hub
        run: echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin

      - name: Build e push da imagem
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/lucas-repositore:latest
            ${{ secrets.DOCKER_USERNAME }}/lucas-repositore:${{ github.sha }}

      - name: Atualizar manifestos no repositório k8s-deploy
        env:
          GH_PAT: ${{ secrets.GH_PAT }}
        run: |
          git clone https://${GH_PAT}@github.com/Lucasbianchleite/k8s-deploy.git
          cd k8s-deploy
          SHORT_SHA=$(git rev-parse --short HEAD)
          sed -i "s#image: .*#image: ${{ secrets.DOCKER_USERNAME }}/lucas-repositore:${{ github.sha }}#g" deployment.yaml
          git config user.name "github-actions"
          git config user.email "actions@github.com"
          git add .
          git commit -m "Atualiza imagem para ${{ secrets.DOCKER_USERNAME }}/lucas-repositore:${{ github.sha }}"
          git push origin main
```

📸 *Print esperado:* Pipeline `build-and-deploy` finalizado com sucesso no GitHub Actions.

---

## ☸️ Etapa 3 – Criação dos Manifests Kubernetes

Repositório: [k8s-deploy](https://github.com/Lucasbianchleite/k8s-deploy)

**Arquivo `deployment.yaml`**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-app
  annotations:
    ci.lastUpdate: "manual"
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello-app
  template:
    metadata:
      labels:
        app: hello-app
    spec:
      containers:
        - name: hello-app
          image: lucasdockerrp/lucas-repositore:latest
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 10
```

**Arquivo `service.yaml`**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-app
spec:
  selector:
    app: hello-app
  ports:
    - port: 8080
      targetPort: 8080
      protocol: TCP
  type: ClusterIP
```

📸 *Print esperado:* Commit automático de atualização de tag da imagem pelo GitHub Actions.

---

## 🧭 Etapa 4 – Instalação e Configuração do Argo CD

**Instalação no Rancher Desktop**
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
```

**Acessar o painel**
```bash
kubectl port-forward -n argocd svc/argocd-server 9090:443
```

Acesse: [http://localhost:9090](http://localhost:9090)  
Login: `admin`  
Senha:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 --decode
```

📸 *Print esperado:* Dashboard do Argo CD acessível e mostrando todos os pods como *Running*.

---

## 🌐 Etapa 5 – Criar a Aplicação no Argo CD

No painel do Argo CD:
- **Application Name:** hello-app  
- **Project:** default  
- **Repository URL:** https://github.com/Lucasbianchleite/k8s-deploy  
- **Revision:** main  
- **Path:** /  
- **Cluster:** in-cluster  
- **Namespace:** default  
- **Sync Policy:** Auto-Sync ✅

📸 *Print esperado:* Aplicação `hello-app` sincronizada e com status **Healthy / Synced**.

---

## 🔁 Etapa 6 – Testar a Aplicação

**Encaminhar a porta do serviço**
```bash
kubectl port-forward svc/hello-app 8080:8080
```

Acesse: [http://localhost:8080](http://localhost:8080)

📸 *Print esperado:* Navegador exibindo `{"message": "Hello World!"}`

**Atualize a mensagem no código (`main.py`)** e faça push →  
O pipeline executará automaticamente:
1. Build e push da nova imagem
2. Atualização do repositório `k8s-deploy`
3. Sincronização automática pelo Argo CD
4. Novo pod criado com a nova versão

📸 *Print esperado:*  
- Pipeline `build-and-deploy` rodando com sucesso  
- Argo CD detectando a nova versão e aplicando update  
- Navegador mostrando a nova mensagem

---

## 🏁 Conclusão

Com este projeto, foi possível implementar **CI/CD completo com GitOps** utilizando:
- Build e publicação automática com **GitHub Actions**
- Deploy automatizado no **Kubernetes via Argo CD**
- Integração entre **Docker Hub, GitHub e Rancher Desktop**
- Sincronização contínua entre código e infraestrutura

📸 *Print esperado:*  
- Argo CD com aplicação *Healthy*  
- `kubectl get pods` mostrando o novo pod atualizado  
- Navegador exibindo mensagem modificada

---

**Autor:** Lucas Bianch Leite  
**Contato:** [github.com/Lucasbianchleite](https://github.com/Lucasbianchleite)
