# 🚀 Guide de configuration - Workflow Dropcontact

## 📋 Vue d'ensemble

**Workflow** : Enrichissement automatique de 50 entreprises/jour avec 3 contacts qualifiés par entreprise

**Flux** :
1. Google Sheets Trigger → Entreprise mise à jour
2. Dropcontact API → Recherche 5 contacts
3. AI Agent (GPT-4) → Score et sélectionne top 3
4. Google Sheets → Enregistrement données enrichies
5. HighLevel → Création 3 contacts (score > 5)

---

## 🔑 Étape 1 : Créer un compte Dropcontact

### **Inscription**
1. Va sur https://www.dropcontact.com/
2. Clique sur "Essayer gratuitement"
3. Crée ton compte (email professionnel recommandé)

### **Choisir le plan**
Pour 50 entreprises/jour × 3 contacts = **150 contacts/jour** = **4500 contacts/mois**

**Plan recommandé** : 
- **Plan Pro** : 299€/mois pour 5000 crédits
- Ou **Plan Custom** si tu veux négocier

### **Récupérer la clé API**
1. Connecte-toi à Dropcontact
2. Va dans **Settings** → **API**
3. Copie ta **API Key** (format : `dc_xxxxxxxxxxxxx`)
4. **GARDE-LA PRÉCIEUSEMENT** ⚠️

---

## ⚙️ Étape 2 : Configurer n8n

### **A. Créer la credential Dropcontact**

1. Dans n8n, va dans **Credentials** → **Add Credential**
2. Cherche **"HTTP Header Auth"**
3. Configure :
   - **Name** : `Dropcontact API`
   - **Header Name** : `X-Access-Token`
   - **Header Value** : `ta_clé_api_dropcontact`
4. **Save**

### **B. Importer le workflow**

1. Dans n8n, clique sur **Import from File**
2. Sélectionne `workflow-dropcontact-enriched.json`
3. Le workflow s'importe avec tous les nodes

### **C. Configurer les credentials dans chaque node**

#### **Node "Dropcontact - Search Contacts"**
- Credential : Sélectionne `Dropcontact API`

#### **Node "Dropcontact - Get Results"**
- Credential : Sélectionne `Dropcontact API`

#### **Node "OpenAI Chat Model"**
- Credential : Sélectionne `OpenAi account` (déjà configuré)

#### **Node "Google Sheets - Write Enriched Data"**
- Credential : Sélectionne `Google Sheets account` (déjà configuré)

#### **Node "HighLevel - Create Contact"**
- Credential : Sélectionne `HighLevel account` (déjà configuré)

---

## 📊 Étape 3 : Préparer Google Sheets

### **Colonnes à ajouter dans "Contacts Enrichis"**

Ouvre ton Google Sheet et ajoute ces colonnes dans l'onglet **"Contacts Enrichis"** :

```
Colonnes existantes (à garder) :
- Nom de l'entreprise
- Adresse
- Téléphone
- Site web
- Activité / Catégorie
- Note ⭐
- Avis

NOUVELLES COLONNES À AJOUTER :

Contact 1 (Prioritaire) :
- Contact 1 - Nom
- Contact 1 - Poste
- Contact 1 - Email
- Contact 1 - Téléphone
- Contact 1 - LinkedIn
- Contact 1 - Score
- Contact 1 - Raison

Contact 2 (Prioritaire) :
- Contact 2 - Nom
- Contact 2 - Poste
- Contact 2 - Email
- Contact 2 - Téléphone
- Contact 2 - LinkedIn
- Contact 2 - Score
- Contact 2 - Raison

Contact 3 (Secondaire) :
- Contact 3 - Nom
- Contact 3 - Poste
- Contact 3 - Email
- Contact 3 - Téléphone
- Contact 3 - LinkedIn
- Contact 3 - Score
- Contact 3 - Raison

Métadonnées :
- Total Contacts Analysés
- Date Enrichissement
- Source
```

**Astuce** : Tu peux copier-coller cette ligne d'en-têtes :
```
Nom de l'entreprise	Adresse	Téléphone	Site web	Activité / Catégorie	Note ⭐	Avis	Contact 1 - Nom	Contact 1 - Poste	Contact 1 - Email	Contact 1 - Téléphone	Contact 1 - LinkedIn	Contact 1 - Score	Contact 1 - Raison	Contact 2 - Nom	Contact 2 - Poste	Contact 2 - Email	Contact 2 - Téléphone	Contact 2 - LinkedIn	Contact 2 - Score	Contact 2 - Raison	Contact 3 - Nom	Contact 3 - Poste	Contact 3 - Email	Contact 3 - Téléphone	Contact 3 - LinkedIn	Contact 3 - Score	Contact 3 - Raison	Total Contacts Analysés	Date Enrichissement	Source
```

---

## 🎯 Étape 4 : Configurer HighLevel

### **Créer les custom fields dans HighLevel**

Pour que les données enrichies soient bien stockées dans HighLevel, crée ces champs personnalisés :

1. Va dans **Settings** → **Custom Fields** → **Contact**
2. Crée ces champs :

| Nom du champ | Type | Clé API |
|--------------|------|---------|
| Poste | Text | `poste` |
| LinkedIn | URL | `linkedin` |
| Score Qualité | Number | `score_qualite` |
| Source Enrichissement | Text | `source_enrichissement` |

3. **Save**

### **Créer les tags**

Dans HighLevel, crée ces tags pour segmenter :
- `dropcontact-enrichi`
- `score-10` (contacts parfaits)
- `score-9`
- `score-8`
- `score-7`
- `score-6`

---

## ⚡ Étape 5 : Tester le workflow

### **Test manuel**

1. Dans n8n, clique sur le node **"Google Sheets Trigger"**
2. Clique sur **"Execute Node"** (test manuel)
3. Vérifie que les données passent bien à travers tous les nodes
4. Regarde les résultats dans :
   - Google Sheets "Contacts Enrichis"
   - HighLevel → Contacts

### **Activer le workflow**

1. Clique sur le bouton **"Active"** en haut à droite
2. Le workflow se déclenche maintenant automatiquement à chaque mise à jour de ligne

---

## 📈 Étape 6 : Optimiser pour 50 contacts/jour

### **Limiter le déclenchement**

Pour éviter de dépasser 50 entreprises/jour, deux options :

**Option A : Traiter par batch manuel**
- Désactive le trigger automatique
- Chaque jour, mets à jour manuellement 50 lignes dans Google Sheets
- Lance le workflow manuellement

**Option B : Ajouter un compteur quotidien**
Je peux ajouter un node qui :
- Compte le nombre d'exécutions du jour
- Stoppe automatiquement après 50
- Redémarre le lendemain

**Quelle option préfères-tu ?**

---

## 💰 Budget prévisionnel

### **Coûts mensuels**

| Service | Usage | Coût mensuel |
|---------|-------|--------------|
| **Dropcontact** | 4500 contacts/mois | 299€ |
| **OpenAI GPT-4** | ~150 requêtes/jour | ~30€ |
| **SerpApi** | Optionnel | 0€ (non utilisé ici) |
| **n8n Cloud** | Si cloud | 20€ |
| **TOTAL** | | **~350€/mois** |

### **Coût par contact**
- **350€ / 4500 contacts = 0,078€ par contact enrichi**
- **Soit ~2,34€ par entreprise (3 contacts)**

---

## 🎯 Système de scoring

### **Comment l'AI Agent score les contacts**

**Score 9-10** : Cibles PARFAITES pour annonceurs
- Directeur Marketing / CMO
- Directeur Communication
- Responsable Achats Médias / Publicité
- CEO/DG (PME uniquement)

**Score 7-8** : Cibles TRÈS BONNES
- Responsable Marketing Digital
- Directeur Commercial
- Responsable Business Development

**Score 5-6** : Cibles BONNES (secondaires)
- Chef de projet Marketing
- Responsable E-commerce
- Growth Manager

**Score 0-4** : ÉVITÉS (non envoyés à HighLevel)
- Postes techniques
- RH / Admin / Compta
- Support / SAV

---

## 🔍 Fonctionnement détaillé du workflow

### **1. Google Sheets Trigger**
- Se déclenche quand tu mets à jour une ligne dans "Entreprises"
- Récupère : Nom, Adresse, Téléphone, Site web, Activité

### **2. Dropcontact - Search Contacts**
- Envoie une requête à Dropcontact avec le nom de l'entreprise et le site web
- Demande jusqu'à 5 contacts
- Reçoit un `request_id`

### **3. Wait (10 secondes)**
- Attend que Dropcontact traite la requête
- Dropcontact enrichit les données en arrière-plan

### **4. Dropcontact - Get Results**
- Récupère les résultats avec le `request_id`
- Obtient jusqu'à 5 contacts avec :
  - Nom, Prénom
  - Poste
  - Email professionnel
  - Téléphone direct
  - LinkedIn

### **5. AI Agent - Score Contacts**
- GPT-4 analyse les 5 contacts
- Score chacun de 0 à 10 selon pertinence pour prospection annonceurs
- Sélectionne les 3 meilleurs
- Explique pourquoi (raison_score)

### **6. Code - Format Enriched Data**
- Formate les données pour Google Sheets
- Structure : 3 contacts + métadonnées

### **7. Google Sheets - Write Enriched Data**
- Écrit une ligne dans "Contacts Enrichis"
- Conserve toutes les données originales + 3 contacts enrichis

### **8. Split Contacts for GHL**
- Sépare les 3 contacts en 3 items distincts
- Prépare pour envoi individuel à HighLevel

### **9. Filter - Quality Contacts Only**
- Ne garde que les contacts avec :
  - Email non vide
  - Score > 5
- Évite d'envoyer des contacts peu pertinents

### **10. HighLevel - Create Contact**
- Crée 1 contact par personne (max 3)
- Ajoute les tags selon le score
- Remplit les custom fields

---

## ✅ Checklist de démarrage

- [ ] Compte Dropcontact créé et plan souscrit
- [ ] Clé API Dropcontact récupérée
- [ ] Credential "Dropcontact API" créée dans n8n
- [ ] Workflow importé dans n8n
- [ ] Toutes les credentials configurées
- [ ] Colonnes ajoutées dans Google Sheets "Contacts Enrichis"
- [ ] Custom fields créés dans HighLevel
- [ ] Tags créés dans HighLevel
- [ ] Test manuel effectué et réussi
- [ ] Workflow activé

---

## 🐛 Troubleshooting

### **Erreur "Invalid API Key"**
- Vérifie que ta clé Dropcontact est correcte
- Format : `X-Access-Token: dc_xxxxx`

### **Dropcontact ne trouve pas de contacts**
- Vérifie que le site web est correct
- Certaines entreprises ont peu de contacts publics
- Dropcontact fonctionne mieux avec les PME/ETI

### **AI Agent ne score pas correctement**
- Vérifie que les données Dropcontact arrivent bien
- Regarde le output du node "Dropcontact - Get Results"

### **Contacts non créés dans HighLevel**
- Vérifie le filtre (score > 5 et email non vide)
- Vérifie les custom fields dans HighLevel

---

## 🚀 Prochaines améliorations possibles

1. **Ajout d'un compteur quotidien** pour limiter automatiquement à 50/jour
2. **Webhook de notification** quand une entreprise est enrichie
3. **Dashboard de suivi** des scores et taux de conversion
4. **Enrichissement progressif** : Si Dropcontact ne trouve pas assez, utiliser Hunter.io en backup

---

**Besoin d'aide ?** Dis-moi où tu bloques ! 🎯
