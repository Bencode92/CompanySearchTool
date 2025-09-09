# CompanySearchTool - Extraction SIREN entreprises intérim Paris & Hauts-de-Seine

## 📋 Description

Outil automatisé pour récupérer la liste des numéros SIREN de **TOUTES les entreprises d'intérim** (NAF 78.20Z) des départements :
- **75** : Paris
- **92** : Hauts-de-Seine

✅ **100% GRATUIT** - Utilise uniquement l'API gouvernementale gratuite  
⚡ **Automatique** - GitHub Actions tous les vendredis  
📊 **Simple** - Export CSV directement utilisable

## 🚀 Installation

```bash
git clone https://github.com/Bencode92/CompanySearchTool.git
cd CompanySearchTool
npm install
```

## 💻 Utilisation

### Récupérer la liste des SIREN

```bash
# Lance l'extraction complète
npm run fetch

# Ou avec l'alias
npm run build

# Résultat : input/sirens.csv
```

### Estimer le volume avant extraction

```bash
# Affiche le nombre d'entreprises qui seront récupérées
npm run estimate
```

## 🤖 Automatisation GitHub Actions

### Workflow : **Extract SIREN Paris-92**

#### Déclenchement
- **Automatique** : tous les vendredis à 5h00 UTC
- **Manuel** : Actions → "Extract SIREN Paris-92" → Run workflow

#### Fichiers générés
- `input/sirens.csv` : Liste brute des SIREN
- `output/sirens_interim_75_92.csv` : Export formaté

## 📁 Structure du projet

```
CompanySearchTool/
├── scripts/
│   ├── fetch_idf_interim.js    # Script principal d'extraction
│   ├── estimate_idf.js         # Estimation du volume
│   └── fetch_sirens_gouv.js    # Script générique
├── input/
│   └── sirens.csv              # Liste des SIREN extraits
├── output/
│   └── sirens_interim_75_92.csv # Export formaté
├── .github/workflows/
│   └── extract-siren.yml       # Workflow GitHub Actions
├── package.json                # Configuration npm
├── .gitignore                  # Fichiers ignorés
└── README.md                   # Documentation
```

## ⚙️ Configuration technique

### API utilisée
- **Endpoint** : https://recherche-entreprises.api.gouv.fr
- **Documentation** : [API Recherche d'entreprises](https://api.gouv.fr/les-api/api-recherche-entreprises)
- **Limite** : 7 requêtes/seconde
- **Pagination** : 25 résultats par page

### Filtres appliqués
- **Code NAF** : 78.20Z (Activités des agences de travail temporaire)
- **Départements** : 75 (Paris) et 92 (Hauts-de-Seine)
- **Statut** : Entreprises actives uniquement

## 🔧 Personnalisation

### Changer les départements

Dans `scripts/fetch_idf_interim.js`, modifiez :
```javascript
const DEPARTMENTS = ['75', '92'];  // Ajoutez vos départements
```

### Changer le secteur d'activité

Dans `scripts/fetch_idf_interim.js`, modifiez :
```javascript
const NAF_CODE = '78.20Z';  // Remplacez par le code NAF souhaité
```

## 📝 Licence

MIT - Utilisation libre