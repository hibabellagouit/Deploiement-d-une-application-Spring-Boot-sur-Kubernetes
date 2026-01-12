# Déploiement d'une application Spring Boot sur Kubernetes

Ce projet démontre comment conteneuriser une application Spring Boot simple et la déployer sur un cluster Kubernetes local (Minikube).

## Prérequis

- Java 17 ou 21
- Maven
- Docker
- Minikube (ou un autre cluster Kubernetes local)
- kubectl

## Structure du projet

```
demo-k8s/
├── src/
│   └── main/
│       ├── java/com/example/demok8s/
│       │   ├── DemoK8sApplication.java
│       │   └── api/
│       │       └── HelloController.java
│       └── resources/
│           └── application.properties
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── configmap.yaml
└── pom.xml
```

## Configuration de l'environnement

1. Démarrer Minikube :
   ```bash
   minikube start
   ```

2. Configurer Docker pour utiliser le démon Docker de Minikube :
   ```bash
   eval $(minikube docker-env)
   ```

## Construction de l'application

1. Compiler le projet :
   ```bash
   mvn clean package
   ```

2. Construire l'image Docker :
   ```bash
   docker build -t demo-k8s:1.0.0 .
   ```

## Déploiement sur Kubernetes

1. Créer le namespace :
   ```bash
   kubectl create namespace lab-k8s
   ```

2. Déployer les ressources Kubernetes :
   ```bash
   kubectl apply -f k8s/
   ```

3. Vérifier les ressources :
   ```bash
   kubectl get all -n lab-k8s
   ```

## Accès à l'application

1. Obtenir l'URL du service :
   ```bash
   minikube service demo-k8s-service -n lab-k8s --url
   ```

2. Tester l'API :
   ```bash
   curl http://<NODE_IP>:30080/api/hello
   ```

## Commandes utiles

- Voir les logs d'un pod :
  ```bash
  kubectl logs -f <POD_NAME> -n lab-k8s
  ```

- Se connecter à un pod :
  ```bash
  kubectl exec -it <POD_NAME> -n lab-k8s -- /bin/sh
  ```

- Supprimer les ressources :
  ```bash
  kubectl delete -f k8s/
  kubectl delete namespace lab-k8s
  ```

- Arrêter Minikube :
  ```bash
  minikube stop
  ```

## Configuration

- Le fichier `k8s/configmap.yaml` contient les configurations de l'application
- Le port du service est configuré dans `k8s/service.yaml`
- Les paramètres de déploiement sont dans `k8s/deployment.yaml`

## Dépannage

- Si les pods ne démarrent pas, vérifiez les logs :
  ```bash
  kubectl describe pod <POD_NAME> -n lab-k8s
  ```

- Pour accéder à l'application en local :
  ```bash
  kubectl port-forward svc/demo-k8s-service 8080:8080 -n lab-k8s
  ```
  Puis accédez à : http://localhost:8080/api/hello
