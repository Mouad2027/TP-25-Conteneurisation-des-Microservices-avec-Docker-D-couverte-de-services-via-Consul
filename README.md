# 🚀 Architecture Microservices avec Docker et Consul

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Consul](https://img.shields.io/badge/Consul-F24C53?style=for-the-badge&logo=consul&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

## 👨‍💻 Auteur

**Goaichi Mouad**
- 🔗 GitHub: [https://github.com/Mouad2027](https://github.com/Mouad2027)

---

## 📋 Description du Projet

Ce projet démontre une architecture microservices moderne utilisant:
- **Docker** pour la conteneurisation
- **Consul** pour la découverte de services
- **Spring Cloud Gateway** pour le routage API
- **MySQL** comme base de données
- **phpMyAdmin** pour la gestion des bases de données

### 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Consul (Discovery)                       │
│                    http://localhost:8500                     │
└─────────────────────────────────────────────────────────────┘
                              │
                              │
┌─────────────────────────────────────────────────────────────┐
│                  Gateway Service (8888)                      │
│              Point d'entrée de l'architecture                │
└─────────────────────────────────────────────────────────────┘
                   │                    │
                   │                    │
        ┌──────────┴─────────┐  ┌──────┴──────────┐
        │                    │  │                  │
   ┌────▼────┐         ┌─────▼──▼──┐         ┌────▼────┐
   │ Client  │         │   MySQL   │         │ Voiture │
   │ Service │◄────────┤ Database  │────────►│ Service │
   │ (8088)  │         │  (3306)   │         │ (8089)  │
   └─────────┘         └───────────┘         └─────────┘
                             │
                     ┌───────▼────────┐
                     │  phpMyAdmin    │
                     │    (8081)      │
                     └────────────────┘
```

---

## 🎯 Services Disponibles

| Service | Port | Description | URL |
|---------|------|-------------|-----|
| **Consul UI** | 8500 | Interface de découverte de services | http://localhost:8500 |
| **Gateway** | 8888 | API Gateway - Point d'entrée | http://localhost:8888 |
| **Client Service** | 8088 | Microservice de gestion des clients | http://localhost:8088 |
| **Voiture Service** | 8089 | Microservice de gestion des voitures | http://localhost:8089 |
| **MySQL** | 3306 | Base de données MySQL | localhost:3306 |
| **phpMyAdmin** | 8081 | Interface web MySQL | http://localhost:8081 |

---

## 🚀 Démarrage Rapide

### Prérequis

- Docker Desktop installé
- Docker Compose installé
- Au moins 4 GB de RAM disponible

### Installation et Lancement

```bash
# 1. Cloner le projet
git clone https://github.com/Mouad2027/[nom-du-repo]
cd TP-25-Conteneurisation-des-Microservices-avec-Docker-D-couverte-de-services-via-Consul

# 2. Vérifier la structure
# Assurez-vous que les dossiers suivants existent:
# - clientService/
# - voitureService/
# - gatewayService/

# 3. Lancer tous les services
docker compose up -d --build

# 4. Vérifier que tous les conteneurs sont démarrés
docker compose ps

# 5. Voir les logs
docker compose logs -f
```

---

## 📊 Vérification de l'Installation

### 1. Vérifier Consul
- Ouvrir http://localhost:8500
- Vérifier que les 3 services sont enregistrés:
  - `gateway`
  - `service-client`
  - `service-voiture`
- Tous doivent être en état "passing" (vert)

### 2. Vérifier MySQL via phpMyAdmin
- Ouvrir http://localhost:8081
- Se connecter avec:
  - Serveur: `mysql`
  - Utilisateur: `root`
  - Mot de passe: `root`
- Vérifier les bases de données:
  - `Micro_ClientDB`
  - `Micro_VoitureDB`

### 3. Tester les Services
```bash
# Test Gateway
curl http://localhost:8888

# Test Client Service
curl http://localhost:8088

# Test Voiture Service
curl http://localhost:8089
```

---

## 🛠️ Commandes Utiles

### Gestion des Conteneurs

```bash
# Démarrer tous les services
docker compose up -d

# Arrêter tous les services
docker compose stop

# Redémarrer un service spécifique
docker compose restart client-service

# Voir les logs en temps réel
docker compose logs -f

# Voir les logs d'un service spécifique
docker compose logs -f voiture-service

# Supprimer tous les conteneurs
docker compose down

# Supprimer avec les volumes (données MySQL)
docker compose down -v

# Reconstruire un service
docker compose build client-service
docker compose up -d client-service
```

### Debugging

```bash
# Entrer dans un conteneur
docker exec -it client-container sh

# Voir les variables d'environnement
docker exec client-container env

# Tester la connectivité réseau
docker exec client-container ping mysql
docker exec client-container ping consul
```

---

## 📁 Structure du Projet

```
TP-25-Microservices/
├── docker-compose.yml              # Configuration Docker Compose
├── README.md                       # Documentation
├── QUICK-START.md                  # Guide de démarrage rapide
├── .gitignore                      # Fichiers à ignorer par Git
│
├── dockerfiles/                    # Dockerfiles pour chaque service
│   ├── Dockerfile.client           # Build du service Client
│   ├── Dockerfile.voiture          # Build du service Voiture
│   └── Dockerfile.gateway          # Build du Gateway
│
├── clientService/                  # Microservice Client
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
│
├── voitureService/                 # Microservice Voiture
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
│
└── gatewayService/                 # Service Gateway
    ├── src/
    ├── pom.xml
    └── Dockerfile
```

---

## 🔧 Configuration

### Variables d'Environnement

Chaque service est configuré via des variables d'environnement dans le `docker-compose.yml`:

#### Consul Configuration
```yaml
SPRING_CLOUD_CONSUL_HOST: consul
SPRING_CLOUD_CONSUL_PORT: 8500
SPRING_CLOUD_CONSUL_DISCOVERY_ENABLED: 'true'
```

#### Database Configuration
```yaml
SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/[DB_NAME]?createDatabaseIfNotExist=true
SPRING_DATASOURCE_USERNAME: root
SPRING_DATASOURCE_PASSWORD: root
```

---

## 🐛 Résolution des Problèmes

### Port déjà utilisé
```bash
# Windows
netstat -ano | findstr :8500
taskkill /PID <PID> /F

# Linux/Mac
lsof -i :8500
kill -9 <PID>
```

### Service ne démarre pas
```bash
# Voir les logs détaillés
docker compose logs client-service

# Reconstruire le service
docker compose build --no-cache client-service
docker compose up -d client-service
```

### Erreur de connexion MySQL
Vérifier que l'URL utilise `mysql` comme hôte (pas `localhost`):
```properties
# ❌ INCORRECT
spring.datasource.url=jdbc:mysql://localhost:3306/...

# ✅ CORRECT
spring.datasource.url=jdbc:mysql://mysql:3306/...
```

### Service non enregistré dans Consul
Vérifier les variables d'environnement du service:
```bash
docker exec client-container env | grep CONSUL
```

---

## 📝 Technologies Utilisées

- **Java 17** - Langage de programmation
- **Spring Boot** - Framework microservices
- **Spring Cloud Gateway** - API Gateway
- **Spring Cloud Consul** - Service Discovery
- **MySQL 8** - Base de données relationnelle
- **Docker & Docker Compose** - Conteneurisation
- **Consul 1.15.4** - Service Discovery et Configuration
- **Maven 3.8.4** - Gestion de dépendances et build

---

## 🤝 Contribution

Les contributions sont les bienvenues! N'hésitez pas à:
1. Fork le projet
2. Créer une branche (`git checkout -b feature/AmazingFeature`)
3. Commit vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

---

## 📄 Licence

Ce projet est créé à des fins éducatives.

---

## 📞 Contact

**Goaichi Mouad**
- GitHub: [@Mouad2027](https://github.com/Mouad2027)

---

## ⭐ Remerciements

Merci d'avoir consulté ce projet! Si vous l'avez trouvé utile, n'hésitez pas à lui donner une étoile ⭐

---

**Développé avec ❤️ par Goaichi Mouad**
