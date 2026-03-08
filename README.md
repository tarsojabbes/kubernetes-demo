# Kubernetes – Introdução à Orquestração de Containers

Projeto desenvolvido para a disciplina Administração de Sistemas (2025.2)

O objetivo deste projeto é demonstrar os conceitos básicos de orquestração de containers utilizando Kubernetes em um ambiente local simples usando K3s.

## Integrantes

* Ívyna Lavínia Rufino de Oliveira
* Lucas de Medeiros Soares
* Paola K. Moura Marques
* Tarso Jabbes Lima de Oliveira

Professor: Giovanni F. Silva

---

# Sobre o Projeto

Este projeto demonstra como o Kubernetes pode ser utilizado para:

* Criar e gerenciar containers
* Escalar aplicações automaticamente
* Expor serviços na rede
* Recuperar aplicações automaticamente em caso de falha

Para facilitar a execução local, utilizamos **K3s**, uma distribuição leve de Kubernetes.

---

# Pré-requisitos

Para executar este projeto você precisa ter instalado:

* Docker
* WSL2 (caso esteja usando Windows)
* Ubuntu ou outra distribuição Linux

Também será necessário instalar o **K3s**.

---

# Instalação do K3s

Execute o comando abaixo no terminal Linux:

```bash
curl -sfL https://get.k3s.io | sh -
```

Este comando irá:

1. baixar o K3s
2. instalar o cluster Kubernetes
3. iniciar automaticamente o servidor

---

# Verificando se o cluster está funcionando

Após a instalação, verifique se o cluster está ativo:

```bash
sudo k3s kubectl get nodes
```

Saída esperada:

```
NAME       STATUS   ROLES                  AGE   VERSION
localhost  Ready    control-plane,master   1m    v1.x.x
```

Isso indica que o cluster Kubernetes está funcionando corretamente.

---

# Estrutura do Projeto

```
demo-kubernetes/
    kubefiles/
        deployment.yaml
        service.yaml
    README.md
```

Arquivos principais:

* **kubefiles/deployment.yaml** → define os containers da aplicação
* **kubefiles/service.yaml** → expõe a aplicação na rede

---

# Executando a aplicação

## 1. Criar o Deployment

O deployment cria e gerencia os pods da aplicação.

Execute:

```bash
sudo k3s kubectl apply -f kubefiles/deployment.yaml
```

Verifique os pods:

```bash
sudo k3s kubectl get pods
```

---

## 2. Escalar a aplicação

Podemos aumentar o número de instâncias da aplicação.

```bash
sudo k3s kubectl scale deployment hello-app --replicas=4
```

Verifique novamente:

```bash
sudo k3s kubectl get pods
```

Agora existirão 4 pods executando a aplicação.

---

## 3. Criar o Service

O service permite acessar a aplicação pela rede.

Execute:

```bash
sudo k3s kubectl apply -f kubefiles/service.yaml
```

Verifique o serviço:

```bash
sudo k3s kubectl get services
```

### Tipos de Service no Kubernetes

No **Kubernetes**, um **Service** é usado para expor aplicações que estão rodando em Pods e fornecer um ponto de acesso estável para elas.

Existem quatro tipos principais de Service:

#### ClusterIP
- Tipo **padrão**.
- Expõe o serviço **apenas dentro do cluster**.
- Usado para comunicação entre aplicações internas.

#### NodePort
- Expõe o serviço em uma **porta do nó do cluster**.
- Permite acesso externo usando: `http://IP_DO_NODE:PORTA`
- Muito usado em **testes e ambientes locais**.

#### LoadBalancer
- Cria um **balanceador de carga externo**.
- Usado principalmente em **provedores de nuvem**.
- Permite acesso público à aplicação.

#### ExternalName
- Aponta para um **serviço externo ao cluster**.
- Funciona como um **alias DNS**.

### Resumo

| Tipo | Acesso |
|-----|------|
| ClusterIP | Apenas dentro do cluster |
| NodePort | Externo via porta do nó |
| LoadBalancer | Externo via IP público |
| ExternalName | Redirecionamento para serviço externo |

---

## 4. Acessar a aplicação

O Kubernetes criará uma porta de acesso para o serviço.

Abra no navegador:

```
http://localhost:30007
```

---

| Caso esteja usando o Windows Subsystem for Linux (WSL), você não conseguirá acessar o serviço NginX que está rodando diretamente via `localhost`. Para isso, execute o seguinte comando:

```
ip a
```

E localize o `eth0`. Esse é o endereço que IP que substitui o localhost para esse caso de uso.

# Testando Auto-Healing

Uma das principais funcionalidades do Kubernetes é a recuperação automática.

Apague um pod manualmente:

```bash
sudo k3s kubectl delete pod <nome-do-pod>
```

Depois execute:

```bash
sudo k3s kubectl get pods
```

Você verá que **o Kubernetes cria automaticamente um novo pod** para substituir o que foi removido.

---

# Comandos úteis

Listar pods:

```bash
kubectl get pods
```

Listar serviços:

```bash
kubectl get services
```

Listar deployments:

```bash
kubectl get deployments
```

Ver detalhes de um pod:

```bash
kubectl describe pod <nome>
```

Iniciar o cluster K3s
```bash
sudo systemctl start k3s
```

Parar o cluster K3s
```bash
sudo systemctl stop k3s
```

---

# Referências

Documentação oficial:

Kubernetes
https://kubernetes.io/docs/

K3s
https://docs.k3s.io
