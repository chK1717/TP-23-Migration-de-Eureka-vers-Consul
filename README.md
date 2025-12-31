# TP-23-Migration-de-Eureka-vers-Consul

Ce projet démontre la migration de Netflix Eureka vers HashiCorp Consul pour la découverte de services dans une architecture microservices.

## Structure du projet

- **car**: Microservice de gestion des voitures
- **client**: Microservice de gestion des clients
- **gateway**: Passerelle API
- **server_eureka**: Serveur Eureka (à migrer vers Consul)

## Démarrage

1. Démarrer Consul
2. Démarrer les microservices
3. Accéder à la passerelle API