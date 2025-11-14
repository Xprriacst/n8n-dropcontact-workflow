# 🎯 Stratégie d'enrichissement de contacts B2B pour prospection annonceurs

## 📊 Contexte
**Objectif** : Enrichir automatiquement chaque entreprise avec 3 contacts clés pertinents pour la prospection d'annonceurs (éditeur de presse).

**Cibles prioritaires** : Décideurs marketing, communication, direction générale, responsables achats publicitaires.

---

## 🔍 Solutions API pour le marché français

### **Option 1 : Dropcontact** ⭐ **RECOMMANDÉ pour la France**
- **Spécialité** : Enrichissement B2B français
- **Points forts** :
  - Base de données française très complète
  - Enrichissement email + téléphone + LinkedIn
  - Vérification en temps réel (pas de données obsolètes)
  - RGPD compliant
  - API simple à intégrer avec n8n
- **Prix** : ~0,10€ par contact enrichi
- **Intégration n8n** : HTTP Request node
- **API** : https://www.dropcontact.com/api

**Données retournées** :
```json
{
  "email": "prenom.nom@entreprise.fr",
  "phone": "+33 6 12 34 56 78",
  "first_name": "Prénom",
  "last_name": "Nom",
  "job_title": "Directeur Marketing",
  "linkedin": "linkedin.com/in/...",
  "company": "Entreprise SAS"
}
```

---

### **Option 2 : Kaspr**
- **Spécialité** : Extraction contacts LinkedIn + enrichissement
- **Points forts** :
  - Excellente couverture LinkedIn
  - Emails directs + téléphones mobiles
  - Bonne base française
  - Chrome extension + API
- **Prix** : ~0,15€ par contact
- **Intégration n8n** : HTTP Request ou webhook
- **Limite** : Nécessite souvent un passage par LinkedIn

---

### **Option 3 : Apollo.io**
- **Spécialité** : Base B2B mondiale avec filtre France
- **Points forts** :
  - 250M+ contacts dont ~5M en France
  - Filtres avancés (poste, secteur, taille entreprise)
  - API puissante
  - Plan gratuit : 50 crédits/mois
- **Prix** : Plan Basic 49$/mois (1200 crédits)
- **Intégration n8n** : Node Apollo.io disponible
- **Limite** : Base moins complète sur la France que Dropcontact

---

### **Option 4 : Hunter.io**
- **Spécialité** : Recherche d'emails par domaine
- **Points forts** :
  - Très bon pour trouver les patterns d'emails
  - Vérification d'emails en temps réel
  - API simple
  - Plan gratuit : 25 recherches/mois
- **Prix** : 49$/mois (500 recherches)
- **Intégration n8n** : HTTP Request node
- **Limite** : Pas de téléphones, focus email uniquement

---

### **Option 5 : Societe.com API + LinkedIn Sales Navigator**
- **Spécialité** : Données officielles françaises
- **Points forts** :
  - Données INPI officielles
  - Dirigeants légaux
  - 100% français
- **Prix** : Variable selon volume
- **Limite** : Pas d'emails directs, nécessite enrichissement complémentaire

---

## 👥 Typologie des contacts pertinents

### **🎯 Contacts PRIORITAIRES (Score 10/10)**
Pour un éditeur de presse cherchant des annonceurs :

1. **Direction Marketing & Communication**
   - Directeur Marketing / CMO
   - Directeur Communication
   - Responsable Marketing Digital
   - Chef de projet Marketing
   
2. **Direction Générale** (pour PME/ETI)
   - CEO / Directeur Général
   - Directeur Développement Commercial
   - Directeur de la Stratégie

3. **Achats Publicitaires & Médias**
   - Responsable Achats Médias
   - Media Planner
   - Responsable Publicité
   - Traffic Manager

### **✅ Contacts SECONDAIRES (Score 7/10)**
4. **Commercial & Business Development**
   - Directeur Commercial
   - Responsable Business Development
   - Key Account Manager

5. **Digital & E-commerce**
   - Directeur Digital
   - Responsable E-commerce
   - Growth Manager

### **⚠️ Contacts À ÉVITER (Score 2/10)**
- Responsables techniques (CTO, DSI)
- Comptabilité / Finance (sauf CFO pour grandes entreprises)
- RH / Administration
- Support / SAV
- Juridique

---

## 🚀 Stratégies d'enrichissement proposées

### **Stratégie A : "Qualité maximale" (Recommandée Phase 1)**

**Approche** : Dropcontact + AI Agent pour scoring

**Workflow** :
1. Google Sheets Trigger → Entreprise
2. AI Agent visite le site (comme actuellement)
3. **Dropcontact API** : Recherche contacts par entreprise + filtres poste
4. **AI Agent Scoring** : Analyse et score les contacts trouvés (0-10)
5. **Top 3 contacts** : Garde les 3 meilleurs scores
6. Écriture Google Sheets + HighLevel

**Avantages** :
- Contacts vérifiés et à jour
- Emails + téléphones directs
- Scoring intelligent par IA
- RGPD compliant

**Coût estimé** : ~0,30€ par entreprise (3 contacts)

---

### **Stratégie B : "Volume + Filtrage progressif"**

**Approche** : Hunter.io + Apollo.io + Filtrage manuel

**Workflow** :
1. Google Sheets Trigger → Entreprise
2. **Hunter.io** : Trouve pattern emails + emails génériques
3. **Apollo.io** : Recherche tous contacts de l'entreprise
4. **AI Agent** : Filtre et catégorise (Prioritaire/Secondaire/Éviter)
5. Écriture dans 2 onglets : "Contacts Prioritaires" + "Contacts Secondaires"
6. Validation manuelle avant envoi HighLevel

**Avantages** :
- Plus de contacts trouvés
- Flexibilité dans le filtrage
- Possibilité d'ajuster les critères

**Coût estimé** : ~0,20€ par entreprise + temps de validation

---

### **Stratégie C : "Hybride intelligent" ⭐ RECOMMANDÉ**

**Approche** : Site web (gratuit) → Dropcontact (payant si besoin) → AI Scoring

**Workflow** :
1. Google Sheets Trigger → Entreprise
2. **AI Agent + SerpApi** : 
   - Visite site web
   - Recherche Google : "contact marketing [entreprise]"
   - Recherche LinkedIn : "[poste] [entreprise]"
3. **Si contacts trouvés** : Validation et scoring par AI
4. **Si insuffisant** : Appel Dropcontact API
5. **AI Agent final** : Score et sélectionne top 3
6. Écriture Google Sheets avec colonnes :
   - Contact 1 (Prioritaire) : Nom, Poste, Email, Tel, Score, Source
   - Contact 2 (Prioritaire) : Nom, Poste, Email, Tel, Score, Source
   - Contact 3 (Secondaire) : Nom, Poste, Email, Tel, Score, Source

**Avantages** :
- Optimise les coûts (gratuit d'abord, payant si nécessaire)
- Meilleure qualité grâce au scoring IA
- Traçabilité des sources
- Flexible et évolutif

**Coût estimé** : ~0,15€ par entreprise en moyenne

---

## 📋 Structure de données enrichie proposée

### **Nouvelles colonnes Google Sheets "Contacts Enrichis"**

```
Colonnes existantes :
- Nom de l'entreprise
- Adresse
- Téléphone
- Site web
- Activité / Catégorie
- Note ⭐
- Avis
- Email Principal (générique)
- Téléphone Commercial
- Tous les Emails
- Contacts Détaillés

NOUVELLES COLONNES :

Contact Prioritaire 1 :
- Contact 1 - Nom
- Contact 1 - Poste
- Contact 1 - Email
- Contact 1 - Téléphone
- Contact 1 - LinkedIn
- Contact 1 - Score (0-10)
- Contact 1 - Source (Site/Dropcontact/LinkedIn/Google)

Contact Prioritaire 2 :
- Contact 2 - Nom
- Contact 2 - Poste
- Contact 2 - Email
- Contact 2 - Téléphone
- Contact 2 - LinkedIn
- Contact 2 - Score (0-10)
- Contact 2 - Source

Contact Secondaire 3 :
- Contact 3 - Nom
- Contact 3 - Poste
- Contact 3 - Email
- Contact 3 - Téléphone
- Contact 3 - LinkedIn
- Contact 3 - Score (0-10)
- Contact 3 - Source

Métadonnées :
- Nombre total contacts trouvés
- Date enrichissement
- Statut enrichissement (Complet/Partiel/Échec)
```

---

## 🎯 Système de scoring IA

### **Critères de scoring (0-10)**

```javascript
Score = (Pertinence Poste × 0.5) + (Niveau Hiérarchique × 0.3) + (Qualité Contact × 0.2)

Pertinence Poste :
- Marketing/Communication/Pub : 10 points
- Direction Générale (PME) : 9 points
- Commercial/Business Dev : 7 points
- Digital/E-commerce : 6 points
- Autres : 2 points

Niveau Hiérarchique :
- Directeur/C-Level : 10 points
- Manager/Responsable : 7 points
- Chef de projet : 5 points
- Autres : 3 points

Qualité Contact :
- Email direct + Tel + LinkedIn : 10 points
- Email direct + Tel : 8 points
- Email direct : 6 points
- Email générique : 3 points
```

---

## 💡 Recommandation finale

### **Phase 1 (Immédiat) : Stratégie C "Hybride intelligent"**

**Pourquoi** :
- Optimise les coûts (gratuit d'abord)
- Qualité maximale grâce au scoring IA
- Évolutif selon tes besoins
- Traçabilité complète

**Outils nécessaires** :
1. ✅ SerpApi (déjà configuré)
2. ✅ OpenAI GPT-4 (déjà configuré)
3. 🆕 Dropcontact API (à configurer)
4. 🆕 Hunter.io API (optionnel, plan gratuit suffit au début)

**Budget estimé** :
- SerpApi : ~10$/mois (100 recherches)
- OpenAI : ~20$/mois
- Dropcontact : ~30€/mois (300 contacts)
- **Total : ~60€/mois pour 300 entreprises enrichies**

### **Phase 2 (Après validation) : Scale up**

Une fois la stratégie validée :
- Ajouter Apollo.io pour volume
- Automatiser le filtrage
- Intégration directe HighLevel avec segmentation par score

---

## ❓ Questions pour affiner la stratégie

1. **Budget mensuel** : Quel budget peux-tu allouer à l'enrichissement ?
2. **Volume** : Combien d'entreprises par mois veux-tu enrichir ?
3. **Priorité** : Préfères-tu qualité (moins de contacts, très qualifiés) ou quantité (plus de contacts, à filtrer) ?
4. **Validation** : Veux-tu valider manuellement les contacts avant envoi HighLevel ?
5. **Taille entreprises** : Tu cibles plutôt PME, ETI ou grands comptes ?

---

**Prêt à implémenter la Stratégie C ?** 🚀
