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
No repositório `API-FastAPI`, devemos ter os seguintes arquivos essenciais:

| Arquivo          | Função / Descrição                                      |
|-----------------|--------------------------------------------------------|
| `ci-cd.yml`      | Define o workflow de CI/CD no GitHub Actions, automatizando testes, build e deploy. |
| `Dockerfile`     | Contém as instruções para criar a imagem Docker da API. |
| `main.py`        | Arquivo principal da API FastAPI.                    |
| `requirements.txt` | Lista de dependências Python necessárias para rodar a API. |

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


---
## ☸️ Etapa 3 – Criação dos Manifests Kubernetes

Repositório: [k8s-deploy](https://github.com/Lucasbianchleite/k8s-deploy)

No repositório, os principais arquivos para o deploy no Kubernetes são:

| Arquivo             | Função / Descrição                                                                 |
|--------------------|-----------------------------------------------------------------------------------|
| `deployment.yaml`  | Define o Deployment da aplicação, incluindo número de réplicas, container e probes. |
| `service.yaml`     | Define o Service que expõe a aplicação dentro do cluster Kubernetes.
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

📸 <img width="1916" height="990" alt="image" src="https://github.com/user-attachments/assets/fb73c720-3bda-4283-aa6a-bcb04c2551c4" />


---

## 🌐 Etapa 5 – Criar a Aplicação no Argo CD

No painel do **Argo CD**, você deve criar uma nova aplicação.  
⚙️ **Importante:** Substitua os valores abaixo pelos **dados do seu próprio repositório e ambiente** (como nome da aplicação, URL do repositório, branch e namespace, se forem diferentes).

---

### 🧭 Configurações da Aplicação

| Campo | Valor de Exemplo | Descrição |
|-------|------------------|-----------|
| **Application Name** | `hello-app` | Nome da aplicação dentro do Argo CD. Use um nome curto e sem espaços. |
| **Project** | `default` | Projeto padrão do Argo CD. Pode ser alterado se você tiver múltiplos projetos configurados. |
| **Repository URL** | `https://github.com/Lucasbianchleite/k8s-deploy` | URL do repositório Git onde estão os manifests Kubernetes (`deployment.yaml`, `service.yaml`, etc.). Substitua pelo seu repositório. |
| **Revision** | `main` | Branch do repositório que o Argo CD deve monitorar. Pode ser `main`, `master` ou outra branch. |
| **Path** | `/` | Caminho dentro do repositório onde estão os arquivos YAML. Se estiverem em uma subpasta (ex: `/k8s`), ajuste aqui. |
| **Cluster** | `in-cluster` | Define em qual cluster Kubernetes a aplicação será implantada. “in-cluster” indica o cluster onde o Argo CD está instalado. |
| **Namespace** | `default` | Namespace onde a aplicação será criada dentro do cluster. Pode ser outro, como `dev`, `prod` etc. |
| **Sync Policy** | `Auto-Sync ✅` | Faz com que o Argo CD sincronize automaticamente as alterações no repositório Git com o cluster Kubernetes (GitOps). |

---

### 💡 Dica

Após configurar todos os campos, clique em **Create**.  
O Argo CD irá:
1. Ler os manifests YAML do repositório.
2. Implantar automaticamente sua aplicação no cluster Kubernetes.
3. Manter o estado sincronizado com o Git — ou seja, qualquer mudança feita no Git será refletida automaticamente no cluster.

📸 <img width="1864" height="953" alt="image" src="https://github.com/user-attachments/assets/d9e31aaf-b8d1-467d-89ed-2753c0a9266b" />


---

## 🔁 Etapa 6 – Testar a Aplicação

**Encaminhar a porta do serviço**
```bash
kubectl port-forward svc/hello-app 8080:8080
```

Acesse: [http://localhost:8080](http://localhost:8080)

📸 <img width="1920" height="918" alt="image" src="https://github.com/user-attachments/assets/16c46d90-9063-40ce-805f-25c7722322ce" />


**Atualize a mensagem no código (`main.py`)** e faça push →  
O pipeline executará automaticamente:
1. Build e push da nova imagem
2. Atualização do repositório `k8s-deploy`
3. Sincronização automática pelo Argo CD
4. Novo pod criado com a nova versão

📸 <img width="1920" height="984" alt="image" src="https://github.com/user-attachments/assets/c9556980-4b72-45a1-ad61-015876cec173" />
  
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
- Argo CD com aplicação *Healthy*  
- `kubectl get pods` mostrando o novo pod atualizado  
- Navegador exibindo mensagem modificada


