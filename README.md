# TP9 : Intégration et Manipulation de Données avec Kafka

> **Matière :** SoA et Microservices
> **Enseignant :** Dr. Salah Gontara
> **Classe :** 4Info — A.U. 2025/2026

---

## 🎯 Objectif

Acquérir des compétences pratiques dans la gestion des flux de données avec **Apache Kafka 4.2**, comprendre le mode **KRaft** et intégrer Kafka avec des applications **Node.js** pour produire, consommer et exploiter des messages.

---

## 🛠️ Outils utilisés

| Outil | Rôle |
|-------|------|
| `Kafka 4.2` | Plateforme de streaming d'événements |
| `KRaft` | Mode de gestion des métadonnées sans ZooKeeper |
| `Node.js` | Environnement d'exécution JavaScript |
| `KafkaJS` | Client Kafka pour Node.js |
| `Express.js 5` | API REST |
| `PostgreSQL / MongoDB` | Base de données persistante |

---

## 📁 Structure du projet

```
tp9-kafka/
├── producer.js       # Producteur Kafka (envoie des messages)
├── consumer.js       # Consommateur Kafka (reçoit et stocke les messages)
├── api.js            # API REST Express (GET /messages, GET /messages/:id)
├── .env              # Variables d'environnement (KAFKA_BROKER, KAFKA_TOPIC)
└── package.json
```

---

## 🏗️ Architecture

```
  producer.js  ──▶  Kafka (test-topic)  ──▶  consumer.js  ──▶  MongoDB/PostgreSQL
                                                                       │
                                                               API REST (Express)
                                                               GET /messages
                                                               GET /messages/:id
```

---

## 🚀 Installation & Lancement

### 1. Initialiser Kafka en mode KRaft

**Linux :**
```bash
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
bin/kafka-storage.sh format --standalone -t "$KAFKA_CLUSTER_ID" -c config/server.properties
```

**Windows :**
```powershell
$KAFKA_CLUSTER_ID = (.\bin\windows\kafka-storage.bat random-uuid | Select-Object -Last 1)
.\bin\windows\kafka-storage.bat format --standalone -t $KAFKA_CLUSTER_ID -c .\config\server.properties
```

### 2. Démarrer le serveur Kafka

**Linux :**
```bash
bin/kafka-server-start.sh config/server.properties
```

**Windows :**
```powershell
bin\windows\kafka-server-start.bat config\server.properties
```

### 3. Créer le topic

**Linux :**
```bash
bin/kafka-topics.sh --create --partitions 3 --replication-factor 1 --topic test-topic --bootstrap-server localhost:9092
```

**Windows :**
```powershell
bin\windows\kafka-topics.bat --create --partitions 3 --replication-factor 1 --topic test-topic --bootstrap-server localhost:9092
```

### 4. Installer les dépendances Node.js

```bash
npm install kafkajs express pg dotenv
```

### 5. Lancer le producteur et le consommateur

```bash
# Terminal 1
node producer.js

# Terminal 2
node consumer.js

# Terminal 3
node api.js
```

---

## 🔌 Endpoints REST

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | `/messages` | Récupère tous les messages stockés |
| GET | `/messages/:id` | Récupère un message par son ID |

---

## 🧪 Tests avec Postman

### 1. Test de la route principale

<img width="650" height="550" alt="Route principale" src="https://github.com/user-attachments/assets/5c28e1f6-1be5-42c9-bece-75998ff33e3c" />

Cette route vérifie que le serveur Express est bien lancé.

---

### 2. Récupération de tous les messages — `GET /messages`

<img width="650" height="550" alt="GET /messages" src="https://github.com/user-attachments/assets/dd8f63bb-07a2-4b68-bdc2-29391d829c9c" />

Récupère tous les messages consommés depuis Kafka et enregistrés en base de données.

---

### 3. Récupération d'un message par ID — `GET /messages/:id`

<img width="650" height="550" alt="GET /messages/:id" src="https://github.com/user-attachments/assets/a3ff96ae-a738-498a-9eac-a136482ba76d" />

Récupère un seul message à partir de son identifiant.

---

## ✅ Validation du flux complet

Les tests Postman confirment que :

1. L'API Express est bien démarrée.
2. Les messages produits par Kafka sont consommés par le consommateur Node.js.
3. Les messages sont enregistrés en base de données.
4. L'API permet de récupérer tous les messages.
5. L'API permet de récupérer un message spécifique par son identifiant.

---

## 📝 Conclusion

Ce TP a permis de mettre en place un flux complet de traitement de données en temps réel avec **Apache Kafka 4.2** en mode **KRaft**, **Node.js** et **MongoDB/PostgreSQL**.

Nous avons configuré Kafka sans ZooKeeper, créé un topic `test-topic`, développé un producteur envoyant périodiquement des données JSON de capteur, et un consommateur les stockant en base. Une API REST avec Express.js permet ensuite de consulter ces messages via `GET /messages` et `GET /messages/:id`.

Ce TP illustre concrètement le rôle de Kafka dans une **architecture orientée événements** et son intégration avec des technologies modernes comme KafkaJS, Node.js et Express.js.