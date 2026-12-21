# TP6 : Configuration dynamique, gRPC unaire et streaming serveur

## Présentation du TP

Ce TP enrichit l'architecture microservices **Spring Cloud** avec **gRPC** pour la communication entre `historique-service` et `calcul-service`. L'API REST, la passerelle et Swagger UI restent inchangés : seul le trajet interne entre les deux services utilise désormais gRPC.

- **Configuration dynamique** : la valeur de `calcul.max-operande` est modifiée dans le dépôt Git, puis prise en compte via `POST /actuator/refresh`, sans redémarrer le service. Elle est remise à `2000` en fin de TP.
- **Comparaison des approches** :
  - configuration : `@Value` + `@RefreshScope` face à `Environment.getProperty()`
  - communication : REST direct / OpenFeign face à gRPC
- **gRPC** : mise en place d'un appel unaire `Calculer`, puis d'un **streaming serveur** (`rpc Table`) qui envoie la table de multiplication à raison d'une ligne toutes les `500 ms`, jusqu'à l'appel de `onCompleted()`.

**Ports** : chaque instance de `calcul-service` expose un port REST et un port gRPC (`8081` / `9091` et `8083` / `9093`).

## Captures d'écran

### 1. Enregistrement des services sur Eureka
![Instances enregistrées sur Eureka](screenshots/Eureka.png)

### 2. Validation de la limite à `500`
![Rejet hors limite avec max 500](screenshots/E2_test1.png)

### 3. Test hors limite (`a = 5000`, max `2500`)
![Rejet hors limite avec opérande 5000](screenshots/test6.png)

### 4. Appel gRPC unaire valide avec la limite à `2000` (`a = 600`, `b = 1`)
![Appel gRPC Calculer valide sur le port 8083](screenshots/sommevalide_finalmtest.png)

La limite étant revenue à `2000`, la valeur `a = 600` est acceptée et le calcul s'effectue correctement.

### 5. Streaming serveur gRPC (`Table`)
![Streaming serveur gRPC Table dans Postman](screenshots/7operations_done.png)

