# TP 19 : Orchestration de microservices avec Spring Cloud

## Architecture

Ce projet implémente une architecture microservices avec Spring Cloud utilisant :
- **Eureka Server** : Registre de découverte de services (port 8761)
- **SERVICE-CLIENT** : Microservice de gestion des clients (port 8088)
- **SERVICE-VOITURE** : Microservice de gestion des voitures (port 8089)
- **Gateway** : API Gateway pour le routage (port 8888)

![Architecture des microservices](images/cap1.png)

## Structure du projet

```
TP19-Orchestration-microservices-Spring-Cloud-Eureka-GatewayOpenFeign/
├── eureka-server/          # Serveur Eureka
├── service-client/          # Microservice Client
├── service-voiture/         # Microservice Voiture
└── gateway/                 # API Gateway
```

## Prérequis

- JDK 17 ou supérieur
- Maven 3.6+
- IDE (IntelliJ IDEA, Eclipse, ou VS Code)

## Démarrage des services

**Important** : Démarrer les services dans l'ordre suivant :

### 1. Démarrer Eureka Server
```bash
cd eureka-server
mvn spring-boot:run
```
Vérifier : http://localhost:8761/

### 2. Démarrer SERVICE-CLIENT
```bash
cd service-client
mvn spring-boot:run
```
Vérifier : 
- http://localhost:8088/clients
- http://localhost:8088/clients/1
- Vérifier dans Eureka que SERVICE-CLIENT est enregistré

![SERVICE-CLIENT - Liste des clients](images/cap2.png)

### 3. Démarrer Gateway
```bash
cd gateway
mvn spring-boot:run
```
Vérifier :
- http://localhost:8888/clients (route vers SERVICE-CLIENT)
- http://localhost:8888/voitures (route vers SERVICE-VOITURE)

### 4. Démarrer SERVICE-VOITURE
```bash
cd service-voiture
mvn spring-boot:run
```
**Note** : SERVICE-VOITURE doit démarrer après SERVICE-CLIENT car il initialise des données en appelant SERVICE-CLIENT via OpenFeign.

Vérifier :
- http://localhost:8089/voitures
- http://localhost:8089/voitures/1
- http://localhost:8089/voitures/client/1
- Vérifier dans Eureka que SERVICE-VOITURE est enregistré

## Endpoints disponibles

### Via Gateway (http://localhost:8888)

- `GET /clients` - Liste tous les clients
- `GET /clients/{id}` - Récupère un client par ID
- `GET /voitures` - Liste toutes les voitures
- `GET /voitures/{id}` - Récupère une voiture par ID
- `GET /voitures/client/{id}` - Récupère les voitures d'un client
- `POST /voitures/{clientId}` - Crée une voiture pour un client
- `PUT /voitures/{id}` - Met à jour une voiture

### Directement sur les microservices

**SERVICE-CLIENT** (http://localhost:8088)
- `GET /clients`
- `GET /clients/{id}`

**SERVICE-VOITURE** (http://localhost:8089)
- `GET /voitures`
- `GET /voitures/{id}`
- `GET /voitures/client/{id}`
- `POST /voitures/{clientId}`
- `PUT /voitures/{id}`

## Technologies utilisées

- **Spring Boot 3.2.0**
- **Spring Cloud 2023.0.0**
- **Eureka Server/Client** : Découverte de services
- **Spring Cloud Gateway** : Routage et API Gateway
- **OpenFeign** : Client HTTP déclaratif pour la communication entre services
- **Spring Data JPA** : Accès aux données
- **H2 Database** : Base de données en mémoire
- **Lombok** : Réduction du code boilerplate

## Configuration

### Eureka Server
- Port : 8761
- Ne s'enregistre pas lui-même (`register-with-eureka=false`)

### SERVICE-CLIENT
- Port : 8088
- Nom d'application : `SERVICE-CLIENT`
- Base de données H2 : `jdbc:h2:mem:clientdb`
- Console H2 : http://localhost:8088/h2-console

### SERVICE-VOITURE
- Port : 8089
- Nom d'application : `SERVICE-VOITURE`
- Base de données H2 : `jdbc:h2:mem:voituredb`
- Console H2 : http://localhost:8089/h2-console
- Utilise OpenFeign pour appeler SERVICE-CLIENT

### Gateway
- Port : 8888
- Routes configurées :
  - `/clients/**` → `lb://SERVICE-CLIENT`
  - `/voitures/**` → `lb://SERVICE-VOITURE`
- Le préfixe `lb://` indique un load balancing via Eureka

## Données de test

### SERVICE-CLIENT
Les clients suivants sont initialisés automatiquement :
- Rabab SELIMANI (23 ans)
- Amal RAMI (22 ans)
- Samir SAFI (22 ans)

### SERVICE-VOITURE
Les voitures suivantes sont initialisées automatiquement (après le démarrage de SERVICE-CLIENT) :
- Toyota Corolla (A 25 333) - Client ID 1
- Renault Megane (B 6 3456) - Client ID 1
- Peugeot 301 (A 55 4444) - Client ID 2

## Vérifications finales

1. **Eureka Dashboard** : http://localhost:8761/
   - Vérifier que SERVICE-CLIENT et SERVICE-VOITURE sont enregistrés

2. **Via Gateway** :
   - http://localhost:8888/clients
   - http://localhost:8888/clients/1
   - http://localhost:8888/voitures
   - http://localhost:8888/voitures/1
   - http://localhost:8888/voitures/client/1

3. **Microservices directs** :
   - http://localhost:8088/clients
   - http://localhost:8089/voitures

![Test des endpoints via Gateway](images/cap3.png)

## Notes importantes

- SERVICE-VOITURE doit démarrer **après** SERVICE-CLIENT car il initialise des données en appelant SERVICE-CLIENT
- Tous les services doivent avoir Eureka démarré pour s'enregistrer correctement
- La Gateway doit être démarrée après les microservices qu'elle route (ou configurée pour attendre leur disponibilité)
- Les bases de données H2 sont en mémoire : les données sont perdues à chaque redémarrage

## Troubleshooting

- Si un service ne s'enregistre pas dans Eureka, vérifier que :
  - Eureka est démarré
  - L'URL Eureka dans `application.properties` est correcte
  - Le port n'est pas déjà utilisé

- Si les routes Gateway ne fonctionnent pas :
  - Vérifier que les microservices sont enregistrés dans Eureka
  - Vérifier les logs de la Gateway pour les erreurs de routage

- Si SERVICE-VOITURE échoue au démarrage :
  - Vérifier que SERVICE-CLIENT est démarré et accessible
  - Vérifier les logs pour les erreurs Feign

