# Workflow n8n : Google Sheets vers Go High Level avec Agent IA

Ce workflow enrichit automatiquement les données d'entreprises depuis Google Sheets en utilisant GPT-4 pour extraire les contacts commerciaux, puis synchronise vers Go High Level.

## 📋 Description

Le workflow se déclenche automatiquement quand une ligne est **mise à jour** dans votre Google Sheet. Il :
1. Récupère les informations de l'entreprise
2. Visite le site web de l'entreprise
3. Utilise GPT-4 pour extraire les emails et contacts commerciaux
4. Enregistre les données enrichies dans un nouvel onglet Google Sheets
5. Crée ou met à jour le contact dans Go High Level

## 🔧 Configuration requise

### 1. Credentials nécessaires

Vous devez configurer trois connexions dans n8n :

#### **Google Sheets OAuth2**
- Allez dans **Credentials** > **Add Credential** > **Google Sheets OAuth2 API**
- Suivez les instructions pour autoriser l'accès à votre compte Google
- Donnez un nom à votre credential (ex: "Google Sheets account")

#### **OpenAI API**
- Allez dans **Credentials** > **Add Credential** > **OpenAI API**
- Entrez votre clé API OpenAI (disponible sur https://platform.openai.com/api-keys)
- Donnez un nom à votre credential (ex: "OpenAI account")
- **Important :** Assurez-vous d'avoir accès au modèle GPT-4 (gpt-4o)

#### **HighLevel API**
- Allez dans **Credentials** > **Add Credential** > **HighLevel API**
- Entrez votre API Key Go High Level (disponible dans les paramètres de votre compte GHL)
- Donnez un nom à votre credential (ex: "HighLevel account")

### 2. Configuration du Google Sheets Trigger

Dans le node **Google Sheets Trigger** :
1. Sélectionnez votre credential Google Sheets
2. Choisissez le **Document** (votre Google Sheet)
3. Sélectionnez la **Sheet** (feuille) à surveiller
4. Le trigger est configuré sur **"Row Updated"** pour détecter les modifications

### 3. Structure du Google Sheet

#### **Onglet source "Contacts" (ou autre nom)**

Votre Google Sheet doit contenir les colonnes suivantes pour les entreprises :

| Colonne | Description | Obligatoire |
|---------|-------------|-------------|
| `Nom de l'entreprise` | Nom de l'entreprise | ✅ Oui |
| `Adresse` | Adresse complète | Recommandé |
| `Téléphone` | Numéro de téléphone | Recommandé |
| `Site web` | URL du site web | ✅ Oui |
| `Activité / Catégorie` | Type d'activité | Recommandé |
| `Note ⭐` | Note Google (optionnel) | Non |
| `Avis` | Nombre d'avis (optionnel) | Non |

**Note importante :** Le champ `Site web` est obligatoire car l'agent IA visite le site pour extraire les contacts.

#### **Onglet destination "Contacts Enrichis"**

Créez un nouvel onglet nommé **"Contacts Enrichis"** dans le même Google Sheet. Le workflow y écrira automatiquement les colonnes suivantes :

| Colonne | Description |
|---------|-------------|
| `Nom de l'entreprise` | Copié depuis l'onglet source |
| `Adresse` | Copié depuis l'onglet source |
| `Téléphone` | Copié depuis l'onglet source |
| `Site web` | Copié depuis l'onglet source |
| `Activité / Catégorie` | Copié depuis l'onglet source |
| `Note ⭐` | Copié depuis l'onglet source |
| `Avis` | Copié depuis l'onglet source |
| `Email Principal` | Email principal extrait par l'IA |
| `Téléphone Commercial` | Téléphone commercial extrait par l'IA |
| `Tous les Emails` | Liste de tous les emails trouvés |
| `Contacts Détaillés` | JSON avec tous les contacts (nom, poste, email, téléphone) |

## 🚀 Installation

1. **Importer le workflow dans n8n :**
   - Ouvrez n8n
   - Cliquez sur **Import from File**
   - Sélectionnez le fichier `google-sheets-to-gohighlevel-workflow.json`

2. **Créer l'onglet "Contacts Enrichis" :**
   - Ouvrez votre Google Sheet
   - Créez un nouvel onglet nommé **"Contacts Enrichis"**
   - Ajoutez les en-têtes de colonnes (voir structure ci-dessus)

3. **Configurer les credentials :**
   - Cliquez sur le node **Google Sheets Trigger**
   - Sélectionnez ou créez votre credential Google Sheets
   - Cliquez sur le node **OpenAI - Extract Contacts**
   - Sélectionnez ou créez votre credential OpenAI API
   - Cliquez sur le node **Google Sheets - Write Enriched Data**
   - Sélectionnez votre credential Google Sheets
   - Cliquez sur le node **HighLevel - Create/Update Contact**
   - Sélectionnez ou créez votre credential HighLevel API

4. **Configurer les Google Sheets nodes :**
   - Dans le node **Google Sheets Trigger**, sélectionnez votre document et l'onglet source (ex: "Contacts")
   - Dans le node **Google Sheets - Write Enriched Data**, sélectionnez le même document et l'onglet "Contacts Enrichis"

5. **Activer le workflow :**
   - Cliquez sur le bouton **Active** en haut à droite

## 📊 Fonctionnement détaillé

### Flux du workflow

1. **Déclenchement (Google Sheets Trigger)**
   - Se déclenche quand une ligne est modifiée dans l'onglet source
   - Récupère toutes les données de la ligne (entreprise)

2. **Récupération du site web (HTTP Request)**
   - Visite le site web de l'entreprise
   - Télécharge le contenu HTML de la page

3. **Extraction des contacts (OpenAI - GPT-4)**
   - Analyse le contenu du site web
   - Recherche tous les emails et contacts commerciaux
   - Extrait les informations structurées :
     - Emails de contact (info@, contact@, commercial@, etc.)
     - Noms et postes des dirigeants
     - Contacts du service commercial
     - Numéros de téléphone supplémentaires

4. **Formatage des données (Code Node)**
   - Parse la réponse JSON de GPT-4
   - Combine les données originales avec les données enrichies
   - Prépare le format pour Google Sheets

5. **Enregistrement (Google Sheets - Write)**
   - Écrit les données enrichies dans l'onglet "Contacts Enrichis"
   - Conserve toutes les informations originales + les nouveaux contacts

6. **Synchronisation HighLevel (HighLevel Node)**
   - Crée ou met à jour le contact dans Go High Level
   - Utilise l'email principal extrait par l'IA
   - Ajoute le tag "entreprise-enrichie"

## 🔄 Opération "Upsert"

Le node HighLevel utilise l'opération **"Create or Update"** (upsert) :
- Si un contact avec cet email existe déjà → il est **mis à jour**
- Si aucun contact n'existe avec cet email → il est **créé**

## 🎯 Personnalisation

### Modifier le prompt GPT-4

Dans le node **OpenAI - Extract Contacts**, vous pouvez personnaliser le prompt pour :
- Rechercher des informations spécifiques
- Changer le format de sortie
- Ajouter des instructions supplémentaires

Exemple de modification :
```
Tu es un expert en recherche de contacts commerciaux. 
Voici les informations d'une entreprise...

Ta mission: Trouve et extrais TOUS les emails et contacts commerciaux...
PLUS : Identifie le responsable commercial principal et son email direct.
```

### Modifier le modèle GPT

Dans le node **OpenAI - Extract Contacts**, vous pouvez changer le modèle :
- `gpt-4o` (actuel) : Meilleur rapport qualité/prix
- `gpt-4-turbo` : Plus rapide
- `gpt-4` : Plus précis mais plus lent

### Changer le type de déclenchement

Dans le node **Google Sheets Trigger**, vous pouvez modifier le paramètre **Trigger On** :
- **Row Updated** (actuel) : Se déclenche uniquement sur les modifications
- **Row Added** : Se déclenche uniquement sur les nouvelles lignes
- **Row Added or Updated** : Se déclenche dans les deux cas

### Ajouter une gestion d'erreurs

Vous pouvez ajouter un node **Error Trigger** pour gérer les erreurs :
- Sites web inaccessibles
- Erreurs OpenAI (limite de tokens, API down)
- Erreurs Google Sheets

## 🐛 Dépannage

### Le workflow ne se déclenche pas
- Vérifiez que le workflow est **activé** (bouton Active en haut)
- Vérifiez que les credentials sont valides
- Testez manuellement avec le bouton **Execute Workflow**

### Erreur "Email required"
- Assurez-vous que votre Google Sheet contient une colonne `email`
- Vérifiez que la ligne modifiée contient bien une adresse email valide

### Erreur d'authentification HighLevel
- Vérifiez votre API Key dans les credentials
- Assurez-vous que votre compte HighLevel a les permissions nécessaires

## 📝 Notes importantes

- Le workflow utilise l'email comme identifiant unique
- Les champs vides dans Google Sheets ne supprimeront pas les données existantes dans Go High Level
- Le champ `source` est automatiquement défini sur "Google Sheets" si non spécifié
- Les tags doivent être séparés par des virgules dans Google Sheets

## 🔗 Ressources

- [Documentation n8n Google Sheets Trigger](https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.googlesheetstrigger/)
- [Documentation n8n HighLevel](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.highlevel/)
- [API Go High Level](https://help.gohighlevel.com/support/solutions/articles/48001060529-highlevel-api)
