# SOC Honeypot & Threat Intelligence (ELK Stack)

![Statut](https://img.shields.io/badge/Statut-Production-success)
![Type](https://img.shields.io/badge/Projet-SOC%20Lab-blue)
![Normes](https://img.shields.io/badge/Conformité-NIST%20800--53-orange)
![Stack](https://img.shields.io/badge/Stack-ELK-005571?logo=elasticsearch&logoColor=white)
![Infrastructure](https://img.shields.io/badge/Infra-Docker-2496ED?logo=docker&logoColor=white)

## Présentation du Projet

Ce projet est une infrastructure de **Security Operations Center (SOC)** conçue pour capturer, analyser et cartographier en temps réel des cyberattaques (Brute-force SSH) issues d'Internet.

L'architecture s'appuie sur un Honeypot (Leurre) couplé à la puissance de la **Stack ELK (Elasticsearch, Logstash, Kibana)**.

![CaptureDashboard.png](CaptureDashboard.png)

### Objectif de Conformité (Compliance-Driven)
Le dashboard Kibana a été pensé pour répondre aux exigences du framework américain **NIST 800-53** (contrôles `AU-6`, `SI-4`, `AC-2`).

---

## Architecture Technique

```
Internet (attaquants)
        │
        ▼ port 22
┌───────────────┐
│    Cowrie     │  Honeypot SSH — simule un serveur Linux vulnérable
│  (honeypot)   │  Génère des logs JSON par événement (connexion, commande, etc.)
└──────┬────────┘
       │ logs JSON
       ▼
┌───────────────┐
│   Filebeat    │  Lit et transmet les logs en temps réel
│   (shipper)   │
└──────┬────────┘
       │
       ▼
┌───────────────┐
│   Logstash    │  Parse les logs + enrichissement GeoIP (origine des attaquants)
│ (parser/enri.)│
└──────┬────────┘
       │
       ▼
┌───────────────┐
│ Elasticsearch │  Stocke et indexe les événements (sécurisé via X-Pack)
│  (database)   │
└──────┬────────┘
       │
       ▼
┌───────────────┐
│    Kibana     │  Visualisation — dashboard SOC temps réel
│  (dashboard)  │
└───────────────┘
```

1. **Cowrie (honeypot SSH) :** Écoute sur le port 22 public et simule un serveur Linux vulnérable pour piéger les botnets.
2. **Filebeat (shipper) :** Lit les logs JSON générés par Cowrie en temps réel.
3. **Logstash (parser/enricher) :** Reçoit les logs, les parse, et utilise le module `geoip` pour identifier l'origine géographique des attaquants.
4. **Elasticsearch (database) :** Stocke et indexe les événements de sécurité (sécurisé via X-Pack).
5. **Kibana (dashboard) :** Visualise les données.

---

## Guide de Déploiement (Reproduction)

Ce projet est "Docker-Ready". Suivez ces étapes pour déployer votre propre SOC de détection de menaces.

### Prérequis
* Un serveur Linux (VPS) exposé sur Internet.
* `docker` et `docker compose` installés.
* Le port `22` du serveur doit être disponible (Déplacez le vrai service SSH de votre serveur sur un autre port, ex: 52222).

### Étape 1 : Cloner le dépôt et configurer la sécurité
Clonez ce dépôt sur votre serveur :
```bash
git clone https://github.com/VOTRE_PROFIL/SOC-Honeypot.git
cd SOC-Honeypot
```

**Important (Sanitization) :** Les mots de passe et clés de chiffrement ont été obfusqués par sécurité. Vous devez modifier les fichiers suivants avant le lancement :

1. **Dans `kibana/kibana.yml` :**
   Définissez votre propre domaine (`server.publicBaseUrl: "http://VOTRE_IP:5601"`) et remplacez `CHANGEME_KIBANA_SYSTEM_PASSWORD`. Générez trois clés de 32 caractères minimum et remplacez les valeurs `CHANGE_ME_WITH_32_CHARS_MINIMUM_KEY`.

2. **Dans `logstash/pipeline/logstash.conf` :**
   Remplacez `CHANGEME_ELASTIC_SUPERADMIN_PASSWORD` par votre mot de passe administrateur Elasticsearch.

### Étape 2 : Lancement de l'infrastructure
Montez les 5 conteneurs en tâche de fond :
```bash
docker compose up -d
```

### Étape 3 : Initialisation des mots de passe (X-Pack)
Lors du premier lancement, vous devez générer les mots de passe maîtres d'Elasticsearch pour que Kibana et Logstash puissent s'y connecter (remplacez ensuite les variables `CHANGEME` des fichiers de l'Étape 1 par les mots de passe générés) :
```bash
docker exec -it elasticsearch bin/elasticsearch-setup-passwords auto -b
```
*(Redémarrez Logstash et Kibana avec `docker compose restart` après avoir mis à jour leurs mots de passe).*

---

## Visualisation (Kibana)

Une fois l'infrastructure démarrée, accédez à l'interface Kibana (`http://VOTRE_IP:5601`).
Connectez-vous avec l'utilisateur `elastic` et créez une **Data View** ciblant le pattern `honeypot-v2-logs-*`.

Le SOC commencera à capter ses premières attaques automatisées mondiales dans les heures suivant l'exposition du port 22.

---
*Projet réalisé à des fins de recherche en Threat Intelligence et d'ingénierie SIEM.*
