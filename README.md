<img width="1305" height="821" alt="image" src="https://github.com/user-attachments/assets/c798ed94-18fd-403d-ae6e-3aba981ebff3" />
# 🚀 TP 30 — Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok

## 📖 Description

Ce projet consiste à mettre en place un pipeline CI/CD permettant
d'automatiser la récupération du code source, la compilation, les tests,
la création d'une image Docker et le déploiement d'une application
Spring Boot.

Grâce à l'intégration de GitHub, Jenkins, Docker et ngrok, chaque
modification envoyée sur le dépôt GitHub peut déclencher automatiquement
l'exécution du pipeline.

## 🎯 Objectifs pédagogiques

- Comprendre les principes de l'intégration continue (CI).
- Comprendre les principes du déploiement continu (CD).
- Installer et configurer Jenkins dans un conteneur Docker.
- Configurer Maven et Docker dans Jenkins.
- Automatiser la compilation et les tests d'une application Spring Boot.
- Construire et exécuter une image Docker.
- Exposer Jenkins localement sur Internet avec ngrok.
- Automatiser le déclenchement du pipeline avec un webhook GitHub.

## 🛠️ Technologies utilisées

| Technologie | Rôle |
|-------------|------|
| Java 17 | Version Java ciblée par le projet |
| Spring Boot 3.2.1 | Développement de l'application |
| Maven | Gestion des dépendances, compilation et tests |
| Git | Gestion des versions |
| GitHub | Hébergement du code source |
| Jenkins | Automatisation du pipeline CI/CD |
| Docker | Conteneurisation et déploiement |
| ngrok | Création d'un tunnel sécurisé |
| GitHub Webhook | Déclenchement automatique du pipeline |

## 🏗️ Architecture du projet

```mermaid
flowchart TD
    A[Développeur] -->|Git Push| B[GitHub]
    B -->|Webhook HTTP POST| C[ngrok]
    C -->|Tunnel HTTPS| D[Jenkins]
    D --> E[Git Clone]
    E --> F[Build Maven et tests]
    F --> G[Check Docker]
    G --> H[Création de l'image Docker]
    H --> I[Lancement du conteneur]
    I --> J[Application Spring Boot - Port 8585]
```

## 📂 Structure du projet

```text
first_jenkis/
├── POV-JAVA/
│   ├── src/
│   │   ├── main/
│   │   └── test/
│   ├── Dockerfile
│   ├── pom.xml
│   ├── mvnw
│   └── mvnw.cmd
└── README.md
```

## ⚙️ 1. Installation et configuration de Jenkins

Jenkins a été installé dans un conteneur Docker à partir de l'image
officielle `jenkins/jenkins:lts`.

Un volume Docker a été utilisé pour assurer la persistance des
configurations, des plugins et des jobs Jenkins.

### Commande de lancement

```bash
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 127.0.0.1:9090:8080 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --group-add 0 \
  jenkins/jenkins:lts
```

Jenkins est accessible à l'adresse suivante :

http://localhost:9090

### Configuration des ports

| Service | Port local | Port du conteneur |
|---------|------------|-------------------|
| Jenkins | 9090 | 8080 |
| Application Spring Boot | 8585 | 8282 |

> Le montage du socket Docker donne à Jenkins un accès étendu au
> moteur Docker de la machine hôte. Cette configuration est réservée
> à un environnement de TP avec des dépôts de confiance.

## 🔧 2. Configuration des outils Jenkins

Les outils nécessaires ont été configurés depuis le menu
**Manage Jenkins → Tools**.

### Maven

Maven est utilisé pour :

- Télécharger les dépendances du projet.
- Compiler le code source.
- Exécuter les tests.
- Générer le fichier JAR.
- Installer l'artefact dans le dépôt Maven local.

Nom de l'outil dans Jenkins : `maven`

### Docker

Le client Docker a été configuré dans Jenkins afin de permettre
l'exécution des commandes Docker depuis le pipeline.

| Paramètre | Valeur |
|-----------|--------|
| Nom | docker |
| Version du client | 27.5.1 |
| Docker Home | /var/jenkins_home/tools/tp30-27.5.1 |
| Socket | /var/run/docker.sock |

Le client Docker communique avec le moteur Docker Desktop de la
machine hôte.

## 📥 3. Récupération et compilation du projet

Le projet Spring Boot a été récupéré puis publié dans un dépôt
GitHub personnel.

```bash
git clone https://github.com/yassineab03/first_jenkis.git
cd first_jenkis/POV-JAVA
```

La compilation locale a été réalisée avec la commande :

```bash
mvn clean install
```

Cette commande permet de nettoyer les anciens fichiers générés,
de compiler le projet, d'exécuter les tests et de générer le fichier
JAR dans le dossier `target/`.

## 🐳 4. Conteneurisation de l'application

Un Dockerfile est utilisé pour construire une image Docker contenant
l'application Spring Boot.

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /App

COPY target/*.jar app.jar

EXPOSE 8282

ENTRYPOINT ["java","-jar","app.jar"]
```

### Construction de l'image Docker

```bash
docker build -t lachgar/pos .
```

### Lancement du conteneur

```bash
docker run --name test-pos -d -p 8585:8282 lachgar/pos
```

L'application est destinée à être accessible à l'adresse suivante :

http://localhost:8585

## 🔄 5. Création du pipeline Jenkins

Un job de type **Pipeline** nommé `My Project` a été créé dans Jenkins.

Le pipeline est défini à l'aide d'un script déclaratif Groovy.

### Script du pipeline

```groovy
pipeline {
    agent any

    tools {
        maven 'maven'
        'org.jenkinsci.plugins.docker.commons.tools.DockerTool' 'docker'
    }

    stages {

        stage('Git Clone') {
            steps {
                script {
                    checkout([$class: 'GitSCM',
                        branches: [[name: 'main']],
                        userRemoteConfigs: [[
                            url: 'https://github.com/yassineab03/first_jenkis.git'
                        ]]
                    ])
                }
            }
        }

        stage('Build') {
            steps {
                dir('POV-JAVA') {
                    sh 'mvn clean install'
                }
            }
        }

        stage('Check Docker') {
            steps {
                sh 'docker --version'
                sh 'docker version'
                sh 'docker ps'
            }
        }

        stage('Create Docker Image') {
            steps {
                dir('POV-JAVA') {
                    sh 'docker build -t lachgar/pos .'
                }
            }
        }

        stage('Run') {
            steps {
                sh 'docker rm -f test-pos || true'
                sh 'docker run --name test-pos -d -p 8585:8282 lachgar/pos'
            }
        }
    }
}
```

### Description des stages

| Stage | Description |
|-------|-------------|
| Git Clone | Récupération du code source depuis GitHub |
| Build | Compilation, tests et génération du JAR |
| Check Docker | Vérification du client Docker et de sa connexion au moteur |
| Create Docker Image | Construction de l'image Docker |
| Run | Suppression de l'ancien conteneur et lancement du nouveau |

La fonction `dir('POV-JAVA')` permet d'exécuter les commandes Maven
et Docker dans le répertoire contenant le `pom.xml` et le Dockerfile.

Les commandes `sh` sont utilisées puisque Jenkins fonctionne dans
un environnement Linux conteneurisé.

## 🌐 6. Configuration de ngrok

Jenkins étant installé localement, GitHub ne peut pas accéder
directement à l'adresse `localhost:9090`.

La solution consiste à utiliser ngrok pour créer un tunnel HTTPS
permettant à GitHub de communiquer avec Jenkins.

### Authentification

```bash
ngrok config add-authtoken <NGROK_AUTHTOKEN>
```

### Création du tunnel

```bash
ngrok http 9090
```

Une URL publique HTTPS est générée et redirige les requêtes vers
le serveur Jenkins local.

```text
Internet
   ↓
https://<domaine-ngrok>
   ↓
http://localhost:9090
   ↓
Jenkins
```

L'interface de supervision des requêtes ngrok est accessible sur :

http://127.0.0.1:4040

> L'authtoken ngrok doit rester confidentiel et ne doit jamais être
> publié dans le dépôt GitHub. L'accès public à Jenkins doit également
> être protégé et le tunnel fermé après utilisation.

## 🔗 7. Configuration du Webhook GitHub

Un webhook a été configuré dans le dépôt GitHub depuis :

**Settings → Webhooks → Add webhook**

### Paramètres du webhook

| Paramètre | Valeur |
|-----------|--------|
| Payload URL | https://<domaine-ngrok>/github-webhook/ |
| Content type | application/json |
| SSL verification | Enabled |
| Events | Just the push event |
| Active | Oui |

Dans Jenkins, l'option suivante a été activée :

**GitHub hook trigger for GITScm polling**

Cette configuration permet à GitHub de notifier Jenkins lorsqu'un
nouveau push est effectué sur le dépôt.

Il est recommandé de configurer un secret partagé entre GitHub et
Jenkins pour authentifier les notifications.

## 🧪 8. Test du déclenchement automatique

Afin de tester le fonctionnement du pipeline, une modification a
été effectuée dans le projet puis envoyée vers GitHub.

```bash
echo "Test du pipeline CI/CD" >> test-jenkins.txt

git add test-jenkins.txt

git commit -m "Test du déclenchement automatique Jenkins"

git push origin main
```

Après le push, GitHub a envoyé une notification au webhook.
La requête a été transmise à Jenkins via ngrok, permettant le
déclenchement automatique d'un nouveau build.

### Vérification du déploiement

```bash
docker images
```

```bash
docker ps
```

```bash
docker logs test-pos
```

Ces commandes permettent de vérifier la création de l'image,
l'état du conteneur et les journaux de démarrage de l'application.

## 🛑 9. Difficultés rencontrées et solutions

Plusieurs problèmes techniques ont été rencontrés pendant la
réalisation du TP.

| Problème | Cause | Solution |
|----------|-------|----------|
| `mvn` non reconnu | Maven absent du PATH | Configuration des variables d'environnement |
| `Batch scripts can only be run on Windows nodes` | Jenkins fonctionne sous Linux | Remplacement de `bat` par `sh` |
| `pom.xml` dans un sous-dossier | Structure du dépôt | Utilisation de `dir('POV-JAVA')` |
| `docker: not found` | Client Docker absent | Configuration de Docker dans Jenkins Tools |
| Version Docker incompatible | Ancienne version installée automatiquement | Installation du client Docker 27.5.1 |
| `Cannot connect to the Docker daemon` | Socket Docker absent | Montage du socket Docker dans Jenkins |
| `ERR_NGROK_105` | Authtoken incorrect | Configuration du véritable authtoken |
| Erreur Git 403 | Dépôt distant incorrect | Correction du remote Git |
| Risque de conflit de conteneur | Conteneur existant avec le même nom | Suppression de l'ancien conteneur avant redéploiement |

## 📊 10. Intégration continue et déploiement continu

### CI — Continuous Integration

L'intégration continue permet de vérifier automatiquement les
modifications apportées au code source.

Elle comprend :

- La récupération du code depuis GitHub.
- La résolution des dépendances.
- La compilation du projet.
- L'exécution des tests.
- La génération du fichier JAR.

### CD — Continuous Deployment

Le déploiement continu permet d'automatiser la mise à disposition
d'une nouvelle version de l'application.

Dans ce projet, il comprend :

- La construction de l'image Docker.
- La suppression de l'ancien conteneur.
- Le lancement du nouveau conteneur.
- L'exposition de l'application sur le port 8585.

## 🎯 11. Résultats obtenus

- [x] Installation et configuration de Jenkins.
- [x] Configuration de Maven.
- [x] Connexion au dépôt GitHub personnel.
- [x] Compilation du projet Spring Boot.
- [x] Configuration du client Docker.
- [x] Communication entre Jenkins et Docker Desktop.
- [x] Installation et authentification de ngrok.
- [x] Création du tunnel HTTPS.
- [x] Configuration du webhook GitHub.
- [x] Déclenchement automatique du build après un push.
- [ ] Validation finale de la construction de l'image Docker.
- [ ] Validation du fonctionnement de l'application déployée.

## 📝 Conclusion

Ce TP m'a permis de mettre en pratique les concepts fondamentaux
du DevOps à travers la mise en place d'un pipeline CI/CD.

L'intégration de GitHub, Jenkins, Maven, Docker et ngrok permet
d'automatiser les différentes étapes du cycle de développement
d'une application Spring Boot.

J'ai également appris à gérer les problèmes de communication entre
les conteneurs, à configurer les outils Jenkins et à utiliser les
webhooks pour déclencher automatiquement un pipeline après chaque
modification du code source.

Cette automatisation contribue à réduire les interventions manuelles,
à détecter rapidement les erreurs et à faciliter le déploiement
de nouvelles versions de l'application.

---

## 👨‍💻 Auteur

**Yassine Abderrazik**

- École : EMSI
- Module : Microservices
- TP 30 : Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok
- GitHub : [@yassineab03](https://github.com/yassineab03)
