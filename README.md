# 🧩 Automação de Deploy com FastAPI, Docker e Argo CD

Este projeto demonstra um pipeline completo de integração e entrega contínua (CI/CD) para uma API FastAPI. Ele utiliza **Docker**, **GitHub Actions** e **Argo CD** para automatizar todo o ciclo de build, push e deploy em um ambiente Kubernetes local via **Rancher Desktop**.

---

## 🧠 Visão Geral

A ideia central é que cada alteração feita no código da API gere automaticamente uma nova imagem Docker publicada no **Docker Hub**. Essa nova imagem é referenciada por um repositório de manifests Kubernetes que o **Argo CD** monitora, garantindo que o cluster sempre reflita a versão mais recente do código.

---

## ⚙️ Stack Utilizada

- **Python 3.10 + FastAPI** — API base.
- **Docker** — Criação e empacotamento da aplicação.
- **Docker Hub** — Armazenamento das imagens.
- **GitHub Actions** — Pipeline CI/CD.
- **Kubernetes (Rancher Desktop)** — Cluster local.
- **Argo CD** — Entrega contínua com GitOps.

---

## 📦 Estrutura dos Repositórios

| Repositório | Função |
|--------------|--------|
| `api-fastapi` | Código da API, Dockerfile e workflow do GitHub Actions |
| `k8s-deploy` | Manifests Kubernetes versionados e sincronizados pelo Argo CD |

---

## 🚀 Passo a Passo

### 1️⃣ Configuração da API
Crie uma API simples com FastAPI:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"status": "Aplicação rodando!"}
```

**Requisitos:**
```
fastapi
uvicorn
```

**Dockerfile:**
```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
```

Teste localmente:
```bash
docker build -t api-fastapi .
docker run -p 8080:8080 api-fastapi
```

---

### 2️⃣ Publicação no Docker Hub
Crie um repositório público no Docker Hub, por exemplo: `usuario/api-fastapi`.

Tags automáticas criadas via pipeline:
- `latest`
- `sha-commit` (hash curto do commit Git)

---

### 3️⃣ Manifests Kubernetes
**Deployment:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-fastapi
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api-fastapi
  template:
    metadata:
      labels:
        app: api-fastapi
    spec:
      containers:
        - name: api-fastapi
          image: usuario/api-fastapi:latest
          ports:
            - containerPort: 8080
```

**Service:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-fastapi
spec:
  selector:
    app: api-fastapi
  ports:
    - port: 8080
      targetPort: 8080
  type: ClusterIP
```

---

### 4️⃣ Pipeline CI/CD (GitHub Actions)

**Secrets obrigatórios:**
- `DOCKER_USERNAME` — usuário do Docker Hub
- `DOCKER_PASSWORD` — token do Docker Hub
- `GH_TOKEN` — token pessoal com permissão de escrita

Pipeline executa:
1. Build e push da imagem no Docker Hub.
2. Atualização automática do repositório `k8s-deploy` com a nova tag.
3. O Argo CD detecta a atualização e sincroniza o cluster.

---

### 5️⃣ Instalação do Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Acesse o painel:
```bash
kubectl port-forward -n argocd svc/argocd-server 9090:443
```
Abra [http://localhost:9090](http://localhost:9090) e faça login com a senha inicial obtida via:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

---

### 6️⃣ Configuração no Argo CD
- **App Name:** api-fastapi
- **Repo URL:** `https://github.com/usuario/k8s-deploy`
- **Path:** `/`
- **Cluster:** `in-cluster`
- **Namespace:** `default`
- **Auto-Sync:** ativado

---

### 7️⃣ Teste Final
Exponha o serviço:
```bash
kubectl port-forward svc/api-fastapi 8080:8080
```
Acesse: [http://localhost:8080](http://localhost:8080)

Cada novo commit no repositório da API resultará em:
1. Build da nova imagem;
2. Push para o Docker Hub;
3. Atualização dos manifests Kubernetes;
4. Deploy automático via Argo CD.

---

## 💡 Benefícios
- Pipeline CI/CD real, simples e totalmente automatizado.
- Deploy contínuo com GitOps.
- Integração entre Docker, GitHub Actions e Argo CD.
- Zero intervenção manual após a configuração inicial.

---

## 👨‍💻 Autor
**Otávio Lana** — Estudante de Segurança da Informação e entusiasta de DevSecOps, Cloud e automação.  
Apaixonado por aprender, aplicar e compartilhar conhecimento sobre infraestrutura moderna e práticas de segurança em nuvem.
