# ⚖️ LegalDoc AI - Automatisation de Documents Juridiques

## 📋 Description

LegalDoc AI est une application web intelligente qui automatise la création de documents juridiques grâce à l'intelligence artificielle. Elle permet d'importer des contrats et actes juridiques, d'identifier automatiquement les variables, et de générer rapidement de nouveaux documents personnalisés.

## ✨ Fonctionnalités Principales

### 🤖 Analyse IA Intelligente
- **Upload de documents** : Déposez vos fichiers PDF, DOCX ou TXT
- **Analyse automatique** : L'IA Claude identifie toutes les variables du document
- **Nommage intelligent** : Les variables sont nommées de manière descriptive
  - Exemples : `nom_client_1`, `nom_client_2`, `montant_prestation_1`, `date_signature_contrat`
- **Détection contextuelle** : L'IA comprend le contexte de chaque variable

### 📚 Gestion de Templates
- **Bibliothèque illimitée** : Créez et stockez tous vos templates
- **Catégorisation** : Organisez par type (divorce, contrat, bail, cession, etc.)
- **Métadonnées** : Nom, description, date de création
- **Variables structurées** : Chaque variable avec son type, description et exemple

### ✨ Génération de Documents
- **Interface simple** : Sélectionnez un template et remplissez les variables
- **Prévisualisation** : Visualisez le document avant téléchargement
- **Export** : Téléchargez ou copiez le document généré
- **Remplissage intelligent** : Suggestions basées sur les exemples

### 📝 Bibliothèque de Paragraphes
- **Paragraphes réutilisables** : Créez une bibliothèque de clauses et conditions
- **Personnalisation** : Adaptez vos documents selon chaque situation
- **Catégories** : Clauses, conditions, obligations, garanties
- **Insertion facile** : Intégrez rapidement dans vos documents

## 🚀 Démarrage Rapide

### 1. Configuration de l'API

Pour utiliser l'analyse IA, vous avez besoin d'une clé API Anthropic Claude :

1. Obtenez une clé API sur [console.anthropic.com](https://console.anthropic.com/)
2. Ouvrez `template.html`
3. Entrez votre clé API dans le champ de configuration
4. Cliquez sur "Enregistrer"

**Note** : Votre clé API est stockée localement dans votre navigateur et n'est jamais transmise ailleurs que vers l'API Anthropic.

### 2. Créer votre Premier Template

1. **Ouvrez** `template.html` dans votre navigateur
2. **Cliquez** sur l'onglet "📤 Nouveau Template"
3. **Déposez** votre document juridique (PDF, DOCX ou TXT)
4. **Attendez** l'analyse automatique par l'IA
5. **Vérifiez** les variables identifiées
6. **Ajustez** si nécessaire les noms et descriptions
7. **Enregistrez** le template avec un nom et une catégorie

### 3. Générer un Document

1. **Allez** dans l'onglet "✨ Générer Document"
2. **Sélectionnez** un template de votre bibliothèque
3. **Remplissez** les variables demandées
4. **Cliquez** sur "Générer le document"
5. **Téléchargez** ou **copiez** le résultat

## 📖 Cas d'Usage

### Convention de Divorce par Consentement Mutuel

1. Importez votre modèle de convention
2. L'IA identifie automatiquement :
   - `nom_epoux_1`, `nom_epouse_1`
   - `date_mariage`
   - `montant_prestation_compensatoire`
   - `nom_enfant_1`, `nom_enfant_2`
   - `montant_pension_alimentaire`
   - etc.
3. Sauvegardez le template
4. Générez une nouvelle convention en quelques clics pour chaque nouveau client

### Contrat Commercial

1. Uploadez votre modèle de contrat
2. Variables auto-identifiées :
   - `nom_societe_cliente`, `siret_client`
   - `nom_prestataire`, `siret_prestataire`
   - `montant_total_ht`, `montant_tva`, `montant_ttc`
   - `date_debut_contrat`, `duree_contrat`
   - `delai_paiement_jours`
3. Réutilisez pour tous vos clients

### Bail d'Habitation

- Variables de parties (bailleur, locataire)
- Montants (loyer, charges, dépôt de garantie)
- Dates (début, durée)
- Descriptif du bien
- Clauses particulières

## 🛠️ Technologies Utilisées

- **Frontend** : HTML5, CSS3, JavaScript (Vanilla)
- **IA** : Anthropic Claude 3.5 Sonnet (via API)
- **Stockage** : LocalStorage (navigateur)
- **Design** : CSS moderne avec animations et responsive

## 🔒 Sécurité & Confidentialité

- ✅ **Stockage local** : Toutes vos données restent dans votre navigateur
- ✅ **Pas de serveur** : Application 100% client-side
- ✅ **API sécurisée** : Communication chiffrée avec Anthropic
- ✅ **Confidentialité** : Vos documents ne sont jamais stockés en ligne
- ✅ **Contrôle total** : Vous gérez vos propres données

## 📁 Structure du Projet

```
Villasheffer/
├── index.html                  # Page d'accueil
├── template.html               # Application principale
├── raci_html_distribution.html # Matrice RACI (projet séparé)
└── README_LEGALDOC.md          # Cette documentation
```

## 🎨 Interface Utilisateur

### Pages Principales

1. **Page d'accueil** (`index.html`)
   - Présentation du projet
   - Liste des fonctionnalités
   - Guide de démarrage

2. **Application Template** (`template.html`)
   - **Onglet 1** : Nouveau Template (upload + analyse IA)
   - **Onglet 2** : Mes Templates (bibliothèque)
   - **Onglet 3** : Générer Document
   - **Onglet 4** : Bibliothèque Paragraphes

## 🔧 Configuration Avancée

### Personnalisation des Variables

Après l'analyse IA, vous pouvez :
- Modifier les noms de variables
- Ajuster les types (texte, nombre, date, email)
- Enrichir les descriptions
- Définir des exemples par défaut

### Gestion des Paragraphes

Créez des bibliothèques par thème :
- **Clauses de confidentialité**
- **Conditions de paiement**
- **Obligations des parties**
- **Garanties et responsabilités**
- **Résiliation et litiges**

## 📊 Formats Supportés

### Documents d'Entrée
- ✅ **TXT** : Support complet
- ⚠️ **PDF** : Nécessite un backend pour extraction complète
- ⚠️ **DOCX** : Nécessite un backend pour extraction complète

**Note** : Pour une extraction optimale des PDF/DOCX, il est recommandé d'ajouter un backend avec des bibliothèques comme `pdf.js` ou `mammoth.js`.

### Documents de Sortie
- ✅ **TXT** : Téléchargement direct
- ✅ **Copie** : Presse-papier pour utilisation dans Word/LibreOffice

## 🚧 Améliorations Futures

### Version 2.0 (Prévue)
- [ ] Support complet PDF/DOCX avec backend
- [ ] Export Word (.docx) natif
- [ ] Templates de templates (héritage)
- [ ] Synchronisation cloud (optionnelle)
- [ ] Collaboration multi-utilisateurs
- [ ] Signature électronique intégrée
- [ ] Versioning des templates
- [ ] Import/Export de bibliothèques

### Version 3.0 (Vision)
- [ ] OCR pour documents scannés
- [ ] IA conversationnelle pour génération
- [ ] Vérification juridique automatique
- [ ] Base de données de jurisprudence
- [ ] Templates marketplace

## 💡 Exemples de Variables IA

L'IA identifie intelligemment :

### Personnes
- `nom_client_1`, `prenom_client_1`
- `nom_avocat`, `barreau_avocat`
- `nom_temoin_1`, `nom_temoin_2`

### Montants
- `montant_loyer_mensuel`
- `montant_prestation_totale_ht`
- `montant_caution`
- `montant_penalite_retard`

### Dates
- `date_signature_contrat`
- `date_debut_effet`
- `date_fin_periode_essai`

### Identifiants
- `siret_societe`
- `numero_immatriculation`
- `reference_dossier`

### Contacts
- `email_client`
- `telephone_professionnel`
- `adresse_siege_social`

## 📞 Support

Pour toute question ou suggestion :
- 📧 Contactez votre administrateur
- 🐛 Signalez les bugs via GitHub Issues
- 💡 Proposez des améliorations

## 📄 Licence

Tous droits réservés - Usage interne uniquement

## 🙏 Crédits

- **IA** : Powered by Anthropic Claude 3.5 Sonnet
- **Design** : Interface moderne et responsive
- **Développement** : Application web full-stack

---

**Version** : 1.0
**Dernière mise à jour** : Novembre 2025
**Statut** : ✅ Production Ready
