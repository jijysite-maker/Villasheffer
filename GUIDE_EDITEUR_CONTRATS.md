# 📝 Guide d'Utilisation - Éditeur Automatique de Contrats Juridiques avec IA

## Vue d'ensemble

**ContractAI Pro v3.0** - L'**Éditeur Automatique de Contrats avec IA** est un outil web moderne et professionnel qui permet de :
- 🎨 **Interface moderne et intuitive** : Design professionnel inspiré des meilleurs outils SaaS
- 🌓 **Mode sombre/clair** : Travaillez confortablement à toute heure
- 🤖 **Extraire automatiquement des variables depuis vos documents** (PDF, DOCX, TXT, images)
- 🧠 **Analyser intelligemment le contenu** pour identifier noms, dates, montants, adresses, etc.
- 📝 Créer et gérer des templates de contrats juridiques
- ✨ Transformer des templates en actes juridiques personnalisés
- 🔄 Remplir automatiquement des variables pour générer des documents
- 💾 **Sauvegarde automatique** : Vos modifications sont sauvegardées toutes les 30 secondes
- 📥 Exporter les contrats en PDF professionnel

## 🆕 Nouveauté : Extraction IA de Variables

La fonctionnalité la plus puissante de l'éditeur ! Uploadez n'importe quel document et l'IA extraira automatiquement :

- 👤 **Noms de personnes** : Mr Dupont, Mme Martin, société XYZ...
- 💰 **Montants** : 15 000€, 250 000 euros, prix TTC...
- 📅 **Dates** : 15/03/2024, 2024-03-15...
- 📍 **Adresses** : 123 rue de la Paix, 75001 Paris...
- 🏢 **Numéros SIRET** : 123 456 789 00012
- 📧 **Emails** : contact@example.com
- 📝 **Descriptions** : objets de contrats, services, etc.

### Comment ça marche ?

1. **Upload** : Glissez-déposez votre document (PDF, DOCX, TXT, image)
2. **Analyse** : L'IA scanne le document et identifie automatiquement les variables
3. **Validation** : Vous pouvez vérifier et corriger les valeurs extraites
4. **Application** : Un clic suffit pour remplir automatiquement votre contrat

### Types de fichiers supportés

| Format | Extension | Support |
|--------|-----------|---------|
| PDF | .pdf | ✅ Excellent (extraction de texte native) |
| Texte | .txt | ✅ Excellent |
| Word | .docx | ⚠️ Partiel (convertir en PDF recommandé) |
| Image | .jpg, .png | ℹ️ Limité (OCR externe recommandé) |

### Niveaux de confiance

L'IA assigne un niveau de confiance à chaque variable extraite :

- ✅ **Haute** : Information claire et non ambiguë (ex: SIRET, email)
- ~ **Moyenne** : Information probable mais à vérifier (ex: adresses, noms)
- ? **Faible** : Information incertaine, vérification requise

## 🚀 Démarrage rapide

### Méthode 1 : Avec extraction IA (recommandé)

```bash
# Ouvrir l'éditeur dans votre navigateur
open contract_editor.html
```

**Étapes :**
1. **Charger un template** : Choisissez "Contrat de Prestation de Services"
2. **Upload votre document** : Glissez un contrat existant, une facture, ou tout document contenant des informations
3. **Vérifier les extractions** : L'IA affiche les variables trouvées avec leur niveau de confiance
4. **Corriger si nécessaire** : Modifiez les valeurs directement dans l'interface
5. **Appliquer** : Cliquez sur "✅ Appliquer au contrat"
6. **Exporter** : Générez votre PDF final

### Méthode 2 : Sans extraction (classique)

### Ouvrir l'éditeur
Ouvrez le fichier `contract_editor.html` dans votre navigateur web.

### Premiers pas
1. **Choisir un template** : Cliquez sur un template dans la barre latérale gauche
2. **Remplir les variables** : Complétez les champs dans le panneau jaune "Variables du contrat"
3. **Appliquer** : Cliquez sur "✅ Appliquer les variables"
4. **Exporter** : Cliquez sur "📥 Exporter PDF" pour générer le document final

## 📚 Fonctionnalités principales

### 1. Interface moderne v3.0

**🎨 Design professionnel :**
- **Sidebar collapsible** : Navigation claire avec les templates et sections
- **Panel IA dédié** : Zone spécifique pour l'extraction de variables
- **Topbar moderne** : Actions rapides (export PDF, mode sombre, aide)
- **Éditeur WYSIWYG** : Zone d'édition confortable avec toolbar
- **Toast notifications** : Notifications élégantes non intrusives
- **Autosave** : Indicateur en temps réel de la sauvegarde automatique

**🌓 Mode sombre/clair :**
- Cliquez sur le toggle dans le topbar pour changer de thème
- Votre préférence est sauvegardée automatiquement
- Optimisé pour un travail prolongé sans fatigue visuelle

### 2. Templates pré-configurés

L'éditeur inclut **3 templates professionnels** :

#### **📄 Contrat de Prestation de Services**
- Pour tous types de prestations
- Articles complets (parties, objet, durée, prix, obligations, etc.)
- Variables clés : prestataire, client, objet, montant, date

#### **🔒 NDA Confidentialité**
- Accord de confidentialité bilatéral
- Protection des informations échangées
- Variables clés : partie1, partie2, projet

#### **💼 Contrat de Travail**
- CDI/CDD standard
- Engagement, poste, rémunération
- Variables clés : entreprise, employé, poste

### 3. Système de variables

Les variables permettent de personnaliser automatiquement vos contrats.

**Types de variables disponibles :**
- 📝 **Texte** : Noms, adresses courtes, références
- 📅 **Date** : Dates de signature, début, fin de contrat
- 🔢 **Nombre** : Montants, pourcentages, SIRET
- 📧 **Email** : Adresses email
- 📄 **Texte long** : Descriptions, adresses complètes, clauses

**Comment utiliser les variables :**
1. Chargez un template
2. Le panneau jaune "Variables du contrat" apparaît
3. Remplissez tous les champs nécessaires
4. Cliquez sur "✅ Appliquer les variables"
5. Les variables `{{nom_variable}}` sont automatiquement remplacées

### 3. Remplissage automatique avec données d'exemple

Pour tester rapidement un template :
1. Chargez un template
2. Cliquez sur "✨ Remplir automatiquement" dans la barre d'outils
3. Les variables sont pré-remplies avec des données d'exemple
4. Modifiez selon vos besoins
5. Appliquez les variables

### 4. Barre d'outils d'édition

**Formatage de texte :**
- **B** : Gras
- **I** : Italique
- **U** : Souligné

**Insertion d'éléments :**
- 🏷️ **Insérer variable** : Ajoute une nouvelle variable personnalisée dans le texte
- 📋 **Insérer clause** : Insère un bloc de clause formaté

**Actions :**
- ✨ **Remplir automatiquement** : Remplit les variables avec des données test
- 🗑️ **Effacer** : Vide l'éditeur

### 5. Créer un nouveau template

**Méthode 1 : À partir de zéro**
1. Cliquez sur "➕ Nouveau Template" (header ou sidebar)
2. Remplissez :
   - Nom du template
   - Description
   - Catégorie
3. Cliquez sur "✅ Créer le template"
4. Rédigez votre contrat dans l'éditeur

**Méthode 2 : Modifier un template existant**
1. Chargez un template existant
2. Modifiez le contenu selon vos besoins
3. Cliquez sur "💾 Sauvegarder"

### 6. Ajouter des variables personnalisées

**Dans un nouveau template :**
1. Positionnez le curseur où vous voulez la variable
2. Cliquez sur "🏷️ Insérer variable"
3. Remplissez :
   - **Nom de la variable** : identifiant unique (ex: `nom_client`)
   - **Label** : texte affiché dans le formulaire (ex: "Nom du client")
   - **Type** : texte, date, nombre, email ou texte long
4. Cliquez sur "✅ Insérer"
5. La variable apparaît au format `{{nom_variable}}`

### 7. Structure d'un contrat type

Les templates incluent généralement :

```
TITRE DU CONTRAT
│
├── Article 1 - Les Parties
│   ├── Identification partie 1
│   └── Identification partie 2
│
├── Article 2 - Objet du contrat
│
├── Article 3 - Durée
│
├── Article 4 - Prix et modalités de paiement
│
├── Article 5 - Obligations de la partie 1
│
├── Article 6 - Obligations de la partie 2
│
├── Article 7 - Responsabilité
│
├── Article 8 - Résiliation
│
├── Article 9 - Confidentialité
│
├── Article 10 - Règlement des litiges
│
└── Signatures
```

### 8. Exporter en PDF

**Méthode recommandée :**
1. Complétez et appliquez toutes les variables
2. Cliquez sur "📥 Exporter PDF"
3. Dans la boîte de dialogue d'impression :
   - Choisissez "Enregistrer au format PDF"
   - Réglez les marges (recommandé : normales)
   - Désactivez "En-têtes et pieds de page"
4. Enregistrez le fichier

**Astuces d'impression :**
- Les couleurs de fond des variables disparaissent à l'impression
- La mise en page est optimisée pour A4
- Les en-têtes, barres d'outils et panneaux sont masqués automatiquement

### 9. Sauvegarder votre travail

**Sauvegarde automatique :**
Les templates personnalisés sont sauvegardés automatiquement dans le navigateur (LocalStorage).

**Sauvegarde manuelle :**
Cliquez sur "💾 Sauvegarder" pour enregistrer les modifications d'un template.

**⚠️ Important :**
Les données sont stockées localement dans votre navigateur. Pour conserver vos templates :
- Ne videz pas le cache du navigateur
- Exportez régulièrement vos contrats en PDF
- Pour transférer vers un autre ordinateur : copiez le fichier HTML avec vos modifications

### 10. Compteur de mots

En haut à droite de l'éditeur, un compteur affiche le nombre de mots du document en temps réel.

## 🎯 Cas d'usage pratiques

### 🆕 Scénario 0 : Extraction depuis un document existant (NOUVEAU !)

**Situation** : Vous avez un ancien contrat, une facture, ou un document avec des informations clients et vous voulez créer un nouveau contrat rapidement.

```
1. Ouvrir l'éditeur
2. Charger le template "Contrat de Prestation de Services"
3. Dans la zone "🤖 Extraction Intelligente", glisser-déposer votre document PDF
4. Attendre 2-3 secondes pendant l'analyse IA
5. Vérifier les variables extraites :
   - ✅ Nom client : "PANCHA" (Confiance: Haute)
   - ✅ Adresse : "18 Villa Scheffer, 75016 Paris" (Confiance: Moyenne)
   - ✅ Montant : "150000" (Confiance: Haute)
   - ✅ Date : "2024-11-08" (Confiance: Haute)
   - etc.
6. Modifier si nécessaire (ex: corriger une adresse mal détectée)
7. Cliquer sur "✅ Appliquer au contrat"
8. Compléter les champs restants manuellement si besoin
9. Exporter en PDF
```

**Temps gagné** : ⏱️ 15-20 minutes → 2-3 minutes !

**Documents sources recommandés** :
- Contrats précédents
- Factures clients
- Devis acceptés
- Fiches clients (PDF)
- Emails de confirmation
- Documents administratifs

### Scénario 1 : Contrat de prestation simple

```
1. Charger "Contrat de Prestation de Services"
2. Cliquer sur "✨ Remplir automatiquement" pour voir un exemple
3. Modifier les données exemple :
   - Nom du prestataire
   - Nom du client
   - Description des services
   - Montants et dates
4. Cliquer sur "✅ Appliquer les variables"
5. Relire et ajuster le texte si nécessaire
6. Exporter en PDF
```

### Scénario 2 : Contrat de maîtrise d'œuvre

```
1. Charger "Contrat de Maîtrise d'Œuvre"
2. Remplir manuellement :
   - Informations Maître d'Ouvrage (client)
   - Informations Maître d'Œuvre (vous)
   - Description du projet
   - Adresse des travaux
   - Honoraires total
   - Répartition % par phase (déjà pré-remplie)
   - Dates
3. Appliquer les variables
4. Vérifier les phases de mission (ESQ, APS, APD, etc.)
5. Exporter en PDF
```

### Scénario 3 : Créer un template personnalisé

```
1. Cliquer sur "➕ Nouveau Template"
2. Remplir :
   - Nom : "Contrat de Sous-Traitance"
   - Description : "Pour les sous-traitants du projet"
   - Catégorie : Construction
3. Créer le template
4. Rédiger le contenu en s'inspirant des templates existants
5. Insérer des variables :
   - Position curseur → "🏷️ Insérer variable"
   - Ex: nom_entreprise, siret_entreprise, etc.
6. Sauvegarder
```

## 🔧 Personnalisation avancée

### Modifier les clauses types

Les contrats incluent des clauses standards que vous pouvez modifier directement dans l'éditeur :
- Sélectionnez le texte à modifier
- Tapez votre nouvelle version
- Les modifications sont appliquées en temps réel

### Ajouter des articles

Pour ajouter un nouvel article :
```html
<h2>Article X - Titre de l'article</h2>
<p>Contenu de l'article...</p>
```

### Ajouter des listes à puces

Pour une clause avec points :
```html
<div class="clause">
    <p>Le contractant s'engage à :</p>
    <p>- Premier point</p>
    <p>- Deuxième point</p>
    <p>- Troisième point</p>
</div>
```

## 📋 Variables disponibles par template

### Contrat de Prestation de Services

| Variable | Description | Type |
|----------|-------------|------|
| `prestataire_nom` | Nom du prestataire | Texte |
| `prestataire_statut` | Statut juridique (SARL, SAS, etc.) | Texte |
| `prestataire_ville` | Ville du RCS | Texte |
| `prestataire_siret` | Numéro SIRET | Texte |
| `prestataire_adresse` | Adresse complète | Texte long |
| `client_nom` | Nom du client | Texte |
| `client_adresse` | Adresse client | Texte long |
| `services_description` | Description des services | Texte long |
| `duree_contrat` | Durée (ex: 12 mois) | Texte |
| `date_debut` | Date de début | Date |
| `date_fin` | Date de fin | Date |
| `montant_total` | Montant en euros | Nombre |
| `modalites_paiement` | Modalités de paiement | Texte long |
| `preavis_resiliation` | Préavis (ex: 30 jours) | Texte |
| `tribunal_competent` | Tribunal compétent | Texte |
| `lieu_signature` | Lieu de signature | Texte |
| `date_signature` | Date de signature | Date |

### Contrat de Maîtrise d'Œuvre

| Variable | Description | Type |
|----------|-------------|------|
| `mo_nom` | Nom Maître d'Ouvrage | Texte |
| `mo_adresse` | Adresse MO | Texte long |
| `moe_nom` | Nom Maître d'Œuvre | Texte |
| `moe_statut` | Statut juridique MOE | Texte |
| `moe_siret` | SIRET MOE | Texte |
| `moe_adresse` | Adresse MOE | Texte long |
| `projet_description` | Description du projet | Texte long |
| `adresse_travaux` | Adresse des travaux | Texte long |
| `honoraires_total` | Honoraires total en € | Nombre |
| `honoraires_esq` | % phase ESQ | Nombre |
| `honoraires_aps` | % phase APS | Nombre |
| `honoraires_apd` | % phase APD | Nombre |
| `honoraires_dce` | % phase DCE | Nombre |
| `honoraires_det` | % phase DET | Nombre |
| `honoraires_aor` | % phase AOR | Nombre |
| `duree_mission` | Durée de la mission | Texte |
| `date_debut_travaux` | Date début travaux | Date |
| `tribunal_competent` | Tribunal compétent | Texte |
| `lieu_signature` | Lieu de signature | Texte |
| `date_signature` | Date de signature | Date |

## 🤖 Recommandations pour l'extraction IA

### Pour de meilleurs résultats

1. **Qualité du document source**
   - ✅ Préférez les PDF avec texte extractible
   - ✅ Documents bien formatés et structurés
   - ⚠️ Évitez les scans de mauvaise qualité
   - ⚠️ Les documents manuscrits nécessitent un OCR externe

2. **Types de documents optimaux**
   - 📄 Contrats existants
   - 🧾 Factures et devis
   - 📋 Fiches clients en PDF
   - 💼 Documents administratifs officiels

3. **Toujours vérifier**
   - ⚡ L'IA fait des suggestions, pas des certitudes
   - ✏️ Vérifiez TOUTES les valeurs extraites
   - 🔍 Attention aux homonymes (ex: plusieurs "M. Martin")
   - 📅 Vérifiez les formats de dates
   - 💰 Confirmez les montants (peut confondre TTC/HT)

### Limitations connues

| Limitation | Impact | Solution |
|------------|--------|----------|
| Images scannées | Pas d'extraction | Utiliser un OCR externe ou ressaisir |
| DOCX | Support partiel | Convertir en PDF avant upload |
| Documents manuscrits | Non supporté | Ressaisir ou utiliser OCR spécialisé |
| Tableaux complexes | Extraction limitée | Vérifier manuellement |
| Plusieurs dates/montants | Peut confondre | Sélectionner manuellement |

### Sécurité et confidentialité

🔒 **Important** :
- Tous les traitements sont effectués **localement dans votre navigateur**
- Aucune donnée n'est envoyée vers un serveur externe
- Vos documents restent privés et confidentiels
- L'IA fonctionne avec des patterns regex, pas de cloud

## ⚠️ Bonnes pratiques juridiques

1. **Vérification légale** : Ces templates sont fournis à titre d'exemple. Consultez un avocat pour valider tout contrat avant signature.

2. **Personnalisation** : Adaptez toujours les clauses à votre situation spécifique.

3. **Conformité** : Vérifiez que les clauses respectent la législation en vigueur.

4. **Double exemplaire** : Imprimez/exportez toujours deux exemplaires du contrat.

5. **Signatures** : Assurez-vous que toutes les parties signent et paraphent chaque page.

6. **Conservation** : Conservez une copie numérique et papier de tous les contrats signés.

## 🆘 Dépannage

### Les variables ne s'appliquent pas
- Vérifiez que vous avez cliqué sur "✅ Appliquer les variables"
- Assurez-vous d'avoir chargé un template
- Vérifiez que tous les champs sont bien remplis

### Le template ne se sauvegarde pas
- Les templates sont sauvegardés dans le navigateur (LocalStorage)
- Vérifiez que vous n'êtes pas en navigation privée
- Essayez un autre navigateur si le problème persiste

### L'export PDF ne fonctionne pas
- Utilisez la fonction d'impression du navigateur
- Choisissez "Enregistrer au format PDF" comme imprimante
- Vérifiez que le popup d'impression n'est pas bloqué

### Le formatage est perdu à l'export
- Le formatage de base (gras, italique, titres) est préservé
- Les couleurs de fond des variables sont masquées (normal)
- Utilisez "Aperçu avant impression" pour vérifier

## 🔄 Mises à jour futures possibles

Fonctionnalités envisageables :
- Import/export de templates en JSON
- Bibliothèque de clauses juridiques
- Signature électronique intégrée
- Historique des versions
- Collaboration multi-utilisateurs
- Templates pour d'autres types de contrats

## 📞 Support

Pour toute question ou suggestion d'amélioration :
- Consultez ce guide en priorité
- Testez avec les données d'exemple
- Vérifiez les notifications en haut à droite

## 📄 Licence

Cet outil est fourni tel quel pour faciliter la rédaction de contrats. Les templates sont des exemples génériques et doivent être adaptés à chaque situation spécifique par un professionnel du droit.

---

**Version** : 1.0
**Date** : Novembre 2025
**Auteur** : Villasheffer Project

Bon usage de l'éditeur ! 📝✨
