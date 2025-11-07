# 🚀 CI/CD com o GitHub Actions - Programa de Bolsas - DevSecOps

**Time Compass:**  
Thiago Geremias De Oliveira, Yurisay Josefina Escudero Guevara,  
Davi Santos Cardoso Da Silva, Keila Linhares Alves e Patricia Maria Moura dos Santos

---

## 📘 Introdução

Atualmente, empresas de todos os portes estão adotando práticas de automação no ciclo de desenvolvimento, conhecidas como **CI/CD (Integração Contínua e Entrega Contínua)**.  
O objetivo é simples: entregar código com **velocidade**, **segurança** e **consistência**.

Nesse cenário, ferramentas como **GitHub Actions** e **ArgoCD** ganham destaque:

- **GitHub Actions**: automatiza o build, os testes e a publicação de imagens Docker diretamente a partir dos commits.
- **ArgoCD**: implementa o conceito de **GitOps**, onde o próprio Git é a “fonte de verdade” da infraestrutura e dos deploys em Kubernetes.

Dominar essas ferramentas e práticas é essencial para profissionais que desejam atuar com **DevOps, SRE, Cloud** ou **Desenvolvimento moderno**, pois são elas que sustentam as entregas contínuas nas grandes empresas.

---

## 🎯 Objetivo

Automatizar o ciclo completo de desenvolvimento, build, deploy e execução de uma aplicação **FastAPI** simples, usando:

- **GitHub Actions** para CI/CD  
- **Docker Hub** como registry  
- **ArgoCD** para entrega contínua em **Kubernetes local com Rancher Desktop**.

---

## 🧩 Pré-requisitos

- Conta no **GitHub** (repositório público)  
- Conta no **Docker Hub** com token de acesso  
- **Rancher Desktop** com Kubernetes habilitado  
- **kubectl** configurado corretamente (`kubectl get nodes`)  
- **ArgoCD** instalado no cluster local  
- **Git** instalado  
- **Python 3** e **Docker** instalados  

---

## ⚙️ Etapas do Projeto

### 🧱 Etapa 1 – Criar a aplicação FastAPI

1. Criar um repositório Git para o projeto (Exemplo: `hello-app`) com o arquivo `main.py`  
2. Criar um `Dockerfile` para executar esse aplicativo  
3. Criar um repositório Git separado para os manifestos do ArgoCD (Exemplo: `hello-manifests`)

**Exemplo de `main.py`:**
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello World"}
```

---

### ⚙️ Etapa 2 – Criar o GitHub Actions (CI/CD)

1. Criar o arquivo de workflow no GitHub Actions para **buildar** e **publicar a imagem** no **Docker Hub**, que será o container registry do projeto.  
2. A pipeline também deve realizar um **Pull Request** no repositório de manifestos, alterando a **tag da imagem**.  
3. Criar os **segredos no GitHub**:  
   - `DOCKER_USERNAME`  
   - `DOCKER_PASSWORD`  
   - `SSH_PRIVATE_KEY`  
4. Garantir acesso de gravação ao repositório de manifests usado pelo ArgoCD.

---

### 📂 Etapa 3 – Repositório Git com os manifests do ArgoCD

1. Criar os manifestos do Kubernetes (`deployment.yaml` e `service.yaml`) para o **Hello App** no repositório de manifestos.  
2. Esse repositório será usado pelo **ArgoCD** para sincronizar o deploy.

---

### 🧭 Etapa 4 – Criar o App no ArgoCD

1. Na interface do ArgoCD, criar o vínculo com o repositório de manifestos.  
2. Criar o **App** no ArgoCD apontando para os manifests do projeto.

---

### 🔍 Etapa 5 – Acessar e testar a aplicação localmente

1. Usar o `port-forward` para expor a porta do serviço:  
   ```bash
   kubectl port-forward service/hello-app 8080:80
   ```
2. Acessar via navegador: [http://localhost:8080/](http://localhost:8080/)  
3. Alterar a mensagem do código Python de `"Hello World"` para qualquer outra mensagem.  
4. Confirmar se, após o processo de **CI/CD**, a imagem foi atualizada automaticamente no ambiente Kubernetes.

---

## ✅ Entregáveis Esperados

- Link do repositório Git com a aplicação **FastAPI + Dockerfile + GitHub Actions**  
- Link do repositório com os **manifests (deployment.yaml, service.yaml)**  
- Evidência de **build e push** da imagem no **Docker Hub**  
- Evidência de **atualização automática** dos manifests com a nova tag da imagem  
- Captura de tela do **ArgoCD** com a aplicação sincronizada  
- Print do `kubectl get pods` com a aplicação rodando  
- Print da resposta da aplicação via **curl ou navegador**  

---

📄 **Arquivo criado por:** Programa de Bolsas - DevSecOps | Time Compass
