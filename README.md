# Nocodeavance

## Installation

### Démarrage du conteneur

````bash
docker compose up -d
````

Puis ouvrez l'application dans le navigateur :

- App : http://localhost:5678

### Configuration des API dans n8n

Avant de lancer le workflow, configurez les credentials suivantes dans n8n depuis le menu `Credentials` (http://localhost:5678/projects/Zc8zKoZDTwYUMIt1/credentials) :

- `INSEE Auth` (Bearer Token) : https://portail-api.insee.fr
- `Brave Auth` : https://api-dashboard.search.brave.com/app/dashboard
- `Gemini Api account` : https://aistudio.google.com
- `Airtable Access Token` : https://airtable.com
- `Mailjet Email account` : https://app.mailjet.com/dashboard
- `La Bonne Alternance Auth` : https://api.apprentissage.beta.gouv.fr/fr/documentation-technique

## Workflow n8n : prospection des CFA

Le projet utilise un workflow n8n importé depuis le fichier [n8n-files/prospectionCFA.json](n8n-files/prospectionCFA.json). Il automatise la prospection des centres de formation d'apprentis (CFA), enrichit leurs données depuis plusieurs sources et qualifie les prospects les plus pertinents avant un envoi email ou un contact commercial.

### 1. Déclenchement et charge des données

- Le workflow démarre par un `Schedule Trigger` configuré pour tourner, par exemple, chaque lundi à 9h.
- Il lit le fichier CSV source : `cfa_a_qualifier.csv`.
- Le CSV est d'abord stocké sur le disque puis transformé en données exploitable par n8n via `Read/Write File` et `Extract from File`.
- En parallèle, une recherche complémentaire sur "La Bonne Alternance" est effectuée pour enrichir la base de départ avant traitement.
- Les résultats sont fusionnés via `Merge les données d'entrée` afin de créer un dataset homogène pour chaque CFA.

### 2. Boucle de traitement par CFA

Le workflow exploite une boucle `Split In Batches` pour parcourir les CFA un par un.

À chaque itération :

- le CFA est vérifié dans le flux `Si le CFA existe`,
- un traitement est lancé uniquement si le prospect est valide,
- une étape `Wait` permet de gérer les limites de débit ou le rythme des appels API,
- la boucle continue tant qu'il reste des éléments à traiter.

Cette structure permet de traiter un grand nombre de structures sans saturer les services externes.

### 3. Enrichissement des données métier

Pour chaque CFA, l'automatisation récupère des informations complémentaires depuis plusieurs sources :

- `API Sirene (INSEE)` : SIRET, statut, code NAF, effectif, adresse, commune, etc.
- `Recherche le CFA` via Brave : recherche du site officiel du CFA.
- `Trouver le site web` avec Gemini : extraction de l'URL la plus fiable.
- `Requête le site` : récupération du contenu HTML du site.

Le but est d'obtenir un profil complet du CFA avant d'évaluer sa pertinence commerciale.

### 4. Détection des outils pédagogiques

Le workflow analyse ensuite le contenu du site pour détecter si le CFA utilise une plateforme pédagogique connue :

- NetYParéo
- EDSQUARE
- MyApiSchool

Cette logique est répartie entre :

- `Cherche les mentions` : analyse du HTML pour repérer les mots-clés,
- `Recherche NetYParéo`, `Recherche EDSQUARE`, `Recherche MyApiSchool` : validation dans les résultats de recherche,
- `Format la recherche d'outils` : construction d'un objet `outils_detectes`,
- `Fusionne les mentions` : combinaison des signaux détectés.

La variable `utilise_un_outil_ecole` permet de savoir si le CFA utilise au moins une de ces solutions.

### 5. Calcul du score de pertinence

Le workflow passe ensuite à une étape d'évaluation IA :

- `Calculer le score du CFA` via Gemini,
- `Format le score` pour normaliser le retour JSON,
- `Test du Score` pour vérifier si le CFA dépasse le seuil de qualification.

Le score prend en compte plusieurs facteurs :

- effectif de l'établissement,
- secteur d'activité (code NAF),
- présence d'outils pédagogiques,
- qualité et pertinence des informations trouvées,
- cohérence globale du profil CFA.

Le résultat est ensuite enregistré dans Airtable avec le détail explicatif de la logique IA.

### 6. Mise à jour de la base Airtable

Quand le score est suffisant, le workflow enregistre ou met à jour le prospect dans Airtable :

- `Ajout Airtable` : création ou mise à jour du dossier,
- `Maj les mentions` : enregistrement des outils détectés,
- `Update le score` : stockage du score final et de l'explication IA,
- `Maj les contacts` : complétion de l'email et du téléphone.

Le workflow utilise un mécanisme de déduplication par SIRET pour éviter les doublons dans la base.

### 7. Envoi d'email et contact

Une fois la qualification validée :

- `Création de l'email` construit un message HTML personnalisé,
- `Envoie de l'email` envoie le mail via Mailjet,
- `Recherche les contacts` via Gemini récupère un email et un téléphone potentiels,
- `Format le contact` nettoie les résultats pour les enregistrer proprement.

Cette étape complète le processus de prospection en combinant qualification, automatisation et relance commerciale.

### 8. Sources et intégrations externes

Le workflow dépend de plusieurs services :

- INSEE pour les données SIRENE,
- Brave Search pour la recherche web,
- Gemini pour l'analyse de contenu et la notation IA,
- Airtable pour la base de prospection,
- Mailjet pour l'envoi des emails,
- La Bonne Alternance pour enrichir les données de départ.

### 9. Configuration nécessaire

Avant le premier lancement, il faut vérifier que les credentials n8n suivantes sont correctement configurées :

- `INSEE Auth` (Bearer Token)
- `Brave Auth`
- `Gemini Api account`
- `Airtable Access Token`
- `Mailjet Email account`
- `La Bonne Alternance Auth`

Il faut aussi confirmer que le chemin du fichier CSV est bien celui attendu dans le conteneur : `/home/node/.n8n-files/cfa_a_qualifier.csv`.

### 10. Résultat attendu

Le workflow permet d'automatiser une chaîne complète de qualification :

- lecture des CFA à prospecter,
- enrichissement des données via API et recherche web,
- détection des outils pédagogiques,
- scoring IA automatisé,
- mise à jour de la base Airtable,
- envoi d'emails et collecte de contacts.

L'objectif est de prioriser les CFA les plus pertinents avant toute action commerciale, en réduisant le temps de qualification manuelle.