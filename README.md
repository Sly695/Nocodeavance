# Nocodeavance

## Installation

### Prérequis : Docker

L'application n8n fournie par ce projet s'exécute avec Docker. Installez et démarrez [Docker Desktop](https://www.docker.com/products/docker-desktop/) avant de poursuivre.

### Démarrage avec Docker

````bash
docker compose up -d
````

Puis ouvrez l'application dans le navigateur :

- App : http://localhost:5678

### Utiliser une instance n8n existante

Si vous ne souhaitez pas installer Docker, vous pouvez utiliser votre propre instance n8n. Dans n8n, créez un workflow puis choisissez **Import from File** et sélectionnez [n8n-files/prospectionCFA.json](n8n-files/prospectionCFA.json). Configurez ensuite les credentials et adaptez, si nécessaire, le chemin du fichier CSV à votre environnement.

### Configuration des API dans n8n

Avant de lancer le workflow, configurez les credentials suivantes dans n8n depuis le menu `Credentials` (http://localhost:5678/projects/Zc8zKoZDTwYUMIt1/credentials) :

- `INSEE Auth` (Bearer Token) : https://portail-api.insee.fr
- `Brave Auth` : https://api-dashboard.search.brave.com/app/dashboard
- `Gemini Api account` : https://aistudio.google.com
- `Airtable Access Token` : https://airtable.com
- `Mailjet Email account` : https://app.mailjet.com/dashboard
- `La Bonne Alternance Auth` : https://api.apprentissage.beta.gouv.fr/fr/documentation-technique

## Configuration de l'envoie de l'email d'interet des CFA

Pour recevoir un email récapitulatif des CFA jugés intéressants, il faut définir deux variables dans le nœud `Envoie de l'email` (nœud de type Mailjet) :

- `fromEmail` : l'adresse email d'envoi (doit correspondre à une adresse validée dans votre compte Mailjet).
- `toEmail` : l'adresse email de réception (l'adresse à laquelle vous souhaitez recevoir le résumé des CFA).

Vous pouvez modifier ces valeurs de deux façons :

1. **Depuis l'interface n8n** : ouvrez le workflow, cliquez sur le nœud `Envoie de l'email`, puis modifiez les champs `From Email` et `To Email` directement dans le panneau de paramètres.
2. **Directement dans le fichier JSON** : dans [n8n-files/prospectionCFA.json](n8n-files/prospectionCFA.json), repérez le nœud `"name": "Envoie de l'email"` et modifiez les valeurs `fromEmail` et `toEmail` dans ses `parameters` :

```json
"parameters": {
  "fromEmail": "votre-adresse-envoi@exemple.fr",
  "toEmail": "votre-adresse-reception@exemple.fr",
  ...
}
```

Pensez à réimporter le fichier si vous modifiez le JSON après avoir déjà importé le workflow dans n8n.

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

Quand le score est supérieur au seuil défini, le workflow crée ou met à jour le prospect dans Airtable :

- `Ajout Airtable` : création du dossier et déduplication par SIRET,
- `Maj les mentions` : enregistrement de NetYParéo, EDSQUARE et MyApiSchool,
- `Update le score` : stockage du score final, de la synthèse et du détail du raisonnement IA,
- `Recherche les contacts` : recherche des coordonnées publiques sur le site officiel,
- `Format le contact` : normalisation de l'email et du téléphone,
- `Maj les contacts` : mise à jour des champs `Email` et `Téléphone`.

Les CFA non retenus ne suivent pas ce parcours. La boucle attend les mises à jour avant de poursuivre avec le CFA suivant.

### 7. Génération du mail de prospection

Après la mise à jour du contact, le workflow prépare un email commercial personnalisé :

- `Prépare le mail` via Gemini génère un court paragraphe adapté au CFA à partir de l'analyse IA,
- `Création mail de prospection` assemble ce paragraphe avec le modèle HTML Pilotforma et la signature,
- `Update le mail` enregistre le contenu final dans le champ `Mail prospection` d'Airtable.

Le workflow demande à Gemini de rester factuel : il ne doit pas mentionner le score IA, inventer d'information ou présenter une hypothèse comme une certitude.

Le nœud `Envoie de l'email` reste utilisé pour envoyer le récapitulatif des CFA retenus via Mailjet. Les mails de prospection individuels sont, eux, générés et stockés dans Airtable pour validation ou envoi ultérieur.

### 8. Génération du dashboard

En parallèle de la boucle de qualification, le workflow récupère toute la base Airtable afin de produire une vue consolidée :

- `Récupère la base de donnée` lit les prospects présents dans Airtable,
- `Création dashboard` construit le dashboard HTML avec les informations, scores, synthèses IA et mails de prospection,
- `Sauvegarde du dashboard` écrit le fichier `/home/node/.n8n-files/pilotforma-dashboard.html`.

Grâce au volume monté dans Docker, le fichier généré est également disponible localement dans [n8n-files/pilotforma-dashboard.html](n8n-files/pilotforma-dashboard.html). Il est régénéré lorsque le workflow est exécuté.

### 9. Sources et intégrations externes

Le workflow dépend de plusieurs services :

- INSEE pour les données SIRENE,
- Brave Search pour la recherche web,
- Gemini pour l'analyse de contenu et la notation IA,
- Airtable pour la base de prospection,
- Mailjet pour l'envoi des emails,
- La Bonne Alternance pour enrichir les données de départ.

### 10. Configuration nécessaire

Avant le premier lancement, il faut vérifier que les credentials n8n suivantes sont correctement configurées :

- `INSEE Auth` (Bearer Token)
- `Brave Auth`
- `Gemini Api account`
- `Airtable Access Token`
- `Mailjet Email account`
- `La Bonne Alternance Auth`

Il faut aussi confirmer que le chemin du fichier CSV est bien celui attendu dans le conteneur : `/home/node/.n8n-files/cfa_a_qualifier.csv`.

### 11. Résultat attendu

Le workflow permet d'automatiser une chaîne complète de qualification :

- lecture des CFA à prospecter,
- enrichissement des données via API et recherche web,
- détection des outils pédagogiques,
- scoring IA automatisé,
- mise à jour de la base Airtable,
- collecte des contacts publics,
- génération de mails de prospection personnalisés,
- génération d'un dashboard HTML local,
- envoi du récapitulatif par email.

L'objectif est de prioriser les CFA les plus pertinents avant toute action commerciale, en réduisant le temps de qualification manuelle.