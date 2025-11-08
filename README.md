# 🏗️ Projet Villasheffer - Outils de Gestion Juridique et de Projet

## 📋 Vue d'ensemble

Ce repository contient un ensemble d'outils professionnels pour la gestion de projets de construction/rénovation et la rédaction juridique :

### 🛠️ Outils disponibles

1. **📝 Éditeur Automatique de Contrats avec IA** (`contract_editor.html`)
   - 🎨 **Interface moderne et professionnelle** (Design inspiré de PandaDoc, Notion, Linear)
   - 🌓 **Mode sombre/clair** avec transition fluide
   - 🤖 **Extraction automatique de variables depuis vos documents** (PDF, DOCX, TXT, images)
   - 🧠 Analyse intelligente : noms, dates, montants, adresses, SIRET, emails...
   - 📊 Système de confiance (haute/moyenne/faible) pour chaque extraction
   - ✅ Interface de validation et correction des variables extraites
   - 📝 Création et gestion de templates de contrats juridiques
   - ✨ Transformation de templates en actes juridiques personnalisés
   - 🔄 Remplissage automatique des variables
   - 💾 **Sauvegarde automatique** (toutes les 30 secondes)
   - 📥 Export PDF professionnel
   - 🎯 **3 templates pré-configurés** (Prestation de Services, NDA Confidentialité, Contrat de Travail)
   - 🔔 Notifications toast modernes
   - 🔒 Traitement 100% local (aucune donnée envoyée vers un serveur)

2. **📊 Matrice RACI Interactive** (`raci_html_distribution.html`)
   - Visualisation interactive des responsabilités projet
   - Filtrage par phase et recherche
   - Export PDF
   - 12 phases de projet détaillées

## 🚀 Démarrage rapide

### Éditeur de Contrats avec IA

```bash
# Ouvrir directement dans le navigateur
open contract_editor.html
# ou
firefox contract_editor.html
```

**🆕 Utilisation avec extraction IA (recommandé) :**
1. Sélectionnez un template dans la barre latérale
2. **Uploadez votre document** (contrat existant, facture, fiche client...)
3. L'IA extrait automatiquement les variables (noms, dates, montants...)
4. Vérifiez et corrigez les valeurs extraites
5. Cliquez sur "✅ Appliquer au contrat"
6. Exportez en PDF

**Utilisation classique :**
1. Sélectionnez un template dans la barre latérale
2. Remplissez les variables du contrat manuellement
3. Cliquez sur "Appliquer les variables"
4. Exportez en PDF

**⏱️ Temps gagné : 15-20 minutes → 2-3 minutes !**

📖 **Guide complet** : Consultez `GUIDE_EDITEUR_CONTRATS.md`

### Matrice RACI

```bash
# Ouvrir dans le navigateur
open raci_html_distribution.html
```

**Fonctionnalités :**
- Filtrage par phase de projet
- Recherche de tâches
- Statistiques en temps réel
- Export PDF

## 📁 Structure du projet

```
Villasheffer/
├── contract_editor.html           # Éditeur automatique de contrats
├── raci_html_distribution.html    # Matrice RACI interactive
├── GUIDE_EDITEUR_CONTRATS.md      # Guide d'utilisation détaillé
└── README.md                       # Ce fichier
```

## 🎯 Cas d'usage

### Pour les professionnels du bâtiment
- Générer rapidement des contrats de maîtrise d'œuvre
- Suivre les responsabilités avec la matrice RACI
- Adapter les templates à chaque projet

### Pour les prestataires de services
- Créer des contrats de prestation personnalisés
- Gérer les variables clients facilement
- Exporter des PDF professionnels

### Pour les juristes
- Base de templates juridiques
- Personnalisation rapide
- Cohérence documentaire

## 📝 Templates de contrats disponibles

| Template | Description | Variables clés |
|----------|-------------|----------------|
| **Prestation de Services** | Contrat standard pour prestations | Nom, adresse, objet, montant, date |
| **NDA Confidentialité** | Accord de confidentialité bilatéral | Parties, projet confidentiel |
| **Contrat de Travail** | CDI/CDD standard | Entreprise, employé, poste |

## 🔧 Fonctionnalités techniques

### Éditeur de Contrats avec IA

**🎨 Interface moderne (v3.0) :**
- ✅ Design professionnel inspiré des meilleurs outils SaaS
- ✅ Sidebar collapsible avec navigation intuitive
- ✅ Panel IA dédié pour l'extraction de variables
- ✅ Topbar avec actions rapides
- ✅ Thème sombre/clair (toggle instantané)
- ✅ Animations et transitions fluides
- ✅ Toast notifications au lieu d'alertes
- ✅ Responsive design (mobile, tablette, desktop)
- ✅ Icônes Font Awesome 6.4.0
- ✅ Variables CSS pour personnalisation facile

**🤖 Extraction IA de variables :**
- ✅ Upload multi-formats (PDF, TXT, DOCX, images)
- ✅ Extraction intelligente via patterns regex avancés
- ✅ Détection automatique de :
  - 👤 Noms et dénominations sociales
  - 💰 Montants et prix (€, euros, TTC/HT)
  - 📅 Dates (multiples formats)
  - 📍 Adresses complètes
  - 🏢 Numéros SIRET
  - 📧 Emails
- ✅ Système de confiance (haute/moyenne/faible)
- ✅ Interface de validation et correction inline
- ✅ Mapping automatique vers variables du template
- 🔒 **Traitement 100% local** (PDF.js pour l'extraction)

**✍️ Éditeur WYSIWYG :**
- ✅ Éditeur riche avec toolbar moderne
- ✅ Système de variables dynamiques
- ✅ Formatage de texte (gras, italique, souligné, alignement)
- ✅ Insertion de clauses juridiques
- ✅ Sauvegarde automatique (toutes les 30 secondes)
- ✅ Indicateur de statut en temps réel
- ✅ Export PDF via impression
- ✅ Templates personnalisables

### Matrice RACI
- ✅ 12 phases de projet
- ✅ 8 intervenants
- ✅ Filtrage et recherche
- ✅ Responsive design
- ✅ Export PDF

## 📚 Documentation

- **Guide de l'éditeur** : `GUIDE_EDITEUR_CONTRATS.md` - Guide complet avec exemples
- **Matrice RACI** : Voir annexe ci-dessous pour la documentation complète

## 🔐 Conformité juridique

⚠️ **Important** : Les templates fournis sont des exemples génériques.

**Recommandations :**
- Consultez un avocat pour valider vos contrats
- Adaptez les clauses à votre situation spécifique
- Vérifiez la conformité avec la législation en vigueur
- Conservez toujours des copies signées

## 💾 Sauvegarde et partage

Les templates personnalisés sont sauvegardés localement dans le navigateur. Pour les partager :
1. Exportez vos contrats en PDF
2. Copiez le fichier HTML modifié
3. Ou utilisez la fonction "Sauvegarder"

## 🆘 Support

**Documentation :**
- Guide d'utilisation : `GUIDE_EDITEUR_CONTRATS.md`
- Matrice RACI : Section ci-dessous

**Dépannage courant :**
- Les variables ne s'appliquent pas → Vérifiez d'avoir cliqué sur "Appliquer"
- Export PDF → Utilisez Ctrl+P et "Enregistrer en PDF"
- Templates non sauvegardés → Vérifiez que vous n'êtes pas en navigation privée

## 🔄 Versions

**Version actuelle** : 3.0

**Changelog :**
- v3.0 (Nov 2025) : **Interface Moderne & UX Premium** 🎨
  - Design professionnel inspiré de PandaDoc, Notion, Linear
  - Mode sombre/clair avec toggle instantané
  - Sidebar collapsible avec navigation améliorée
  - Panel IA dédié pour l'extraction de variables
  - Toast notifications modernes
  - Sauvegarde automatique (toutes les 30 secondes)
  - 3 templates (ajout NDA et Contrat de Travail)
  - Animations et transitions fluides
  - Icônes Font Awesome 6.4.0
  - Responsive design optimisé
  - Variables CSS pour thèmes personnalisables

- v2.0 (Nov 2025) : **Extraction IA de Variables** 🤖
  - Upload de documents (PDF, DOCX, TXT, images)
  - Extraction automatique intelligente des variables
  - Détection de noms, dates, montants, adresses, SIRET, emails
  - Système de confiance pour chaque extraction
  - Interface de validation et correction
  - Intégration PDF.js pour extraction native de PDF
  - Traitement 100% local (confidentialité totale)
  - Guide mis à jour avec cas d'usage IA

- v1.0 (Nov 2025) : Lancement initial
  - Éditeur de contrats avec 2 templates
  - Matrice RACI interactive
  - Guide d'utilisation complet

## 📄 Licence

Outils fournis tels quels pour faciliter la gestion de projet et la rédaction juridique.

---

# ANNEXE I - MATRICE RACI DU PROJET (VERSION DÉTAILLÉE ET CLARIFIÉE)
Principe et légende
La matrice RACI est un outil de gouvernance qui clarifie les rôles et responsabilités de chaque intervenant sur chaque tâche ou décision du projet. Elle évite les confusions, les doublons et les oublis.
Définitions des rôles :
R (Responsible - Réalisateur)
Personne qui exécute concrètement la tâche ou l'action
Fait le travail opérationnel
Peut être plusieurs personnes pour une même tâche
Exemple : L'électricien qui pose les prises
A (Accountable - Approbateur/Responsable final)
Personne qui valide et décide en dernier ressort
Porte la responsabilité finale du résultat
UNE SEULE personne par tâche (principe de responsabilité unique)
Rend des comptes en cas de problème
Exemple : Le Maître d'Œuvre qui valide la conformité de l'installation électrique
C (Consulted - Consulté)
Personne dont l'avis doit être recueilli AVANT la décision ou l'exécution
Communication bidirectionnelle (demande d'avis → retour d'avis)
Expertise technique ou validation partielle requise
Exemple : L'architecte-déco consultée sur le positionnement des prises dans le salon
I (Informed - Informé)
Personne qui doit être tenue au courant du résultat APRÈS l'action
Communication unidirectionnelle (information descendante uniquement)
Pas de validation requise, simple information
Exemple : Le Client informé que les prises du salon ont été posées
Règles d'utilisation :
Chaque tâche doit avoir UN ET UN SEUL "A" - sinon, risque de confusion sur qui décide vraiment
Chaque tâche doit avoir AU MOINS UN "R" - sinon, personne ne fait le travail
Limiter les "C" - trop de personnes consultées ralentit les décisions
Les "I" reçoivent l'information mais ne peuvent pas bloquer - communication informative uniquement
En cas de doute sur une responsabilité - se référer à cette matrice ou demander au Chef de Projet TDK

MATRICE RACI COMPLÈTE DU PROJET
Légende des intervenants :
Abréviation
Intervenant
Rôle principal
MO
Maître d'Ouvrage (Mr et Mme PANCHA)
Client, propriétaire, payeur
DMO
Déléguée MO (Amanda)
Représentante du client sur le terrain
MOE
Maître d'Œuvre (AS CONCEPT)
Réalisateur principal, coordinateur
TDK
Chef de Projet (TDK SARL)
Direction opérationnelle du chantier
CVL
Clémentine Vidal Laury
Architecte-Décoratrice
JP
Julia Pal
Architecte-Décoratrice
ARCHI
Architecte concepteur bâtiment
Conception architecturale (si applicable)
ORK
ORKIDAY
Fournisseur de matériaux
ST
Sous-traitants
Entreprises spécialisées par corps d'état


1. MATRICE RACI - PHASE PRÉPARATOIRE ET DÉMARRAGE
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
Signature du contrat
A
I
R
I
R
R
I
-
Versement acompte démarrage
R
A
I
I
-
-
I
-
Fourniture diagnostics (amiante, plomb, etc.)
R
A
I
I
-
-
-
-
Remise des clés et accès au site
R
A
I
C
-
-
-
-
Mise à disposition eau et électricité chantier
R
A
C
I
-
-
-
-
Installation de chantier (palissades, protection)
I
C
A
R
-
-
-
C
Réunion de lancement du projet
C
A
R
R
R
R
C
-
Présentation de l'équipe et du planning
I
C
R
A
C
C
I
I
Établissement du planning détaillé
C
A
R
R
C
C
I
I
Mise en place des outils de suivi (Plan Radar, RACI)
I
A
R
R
C
C
I
-
Création des comptes utilisateurs Plan Radar
I
C
R
A
C
C
C
C
Formation à l'utilisation de Plan Radar
I
C
R
A
R
R
I
I
Déclaration d'ouverture de chantier
I
C
A
R
-
-
-
-
Établissement du PPSPS (sécurité)
I
C
A
R
-
-
-
C


2. MATRICE RACI - PHASES DE CONCEPTION ARCHITECTURALE ET DÉCORATIVE
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ARCHI
ORK
PHASE ESQUISSE (ESQ)
















Élaboration des esquisses fonctionnelles
I
C
I
I
R
R
C
-
Création des mood boards généraux
I
C
I
I
R
R
-
-
Plans d'implantation mobilier (1ère version)
I
C
I
I
R
R
-
-
Présentation de la phase ESQ au client
C
A
I
C
R
R
-
-
Validation formelle de la phase ESQ
A
A
I
I
C
C
-
-
Paiement honoraires phase ESQ
R
A
I
I
I
I
-
-
PHASE APS (Avant-Projet Sommaire)
















Plans d'avant-projet sommaire
I
C
I
I
R
R
C
-
Mood boards généraux et spécifiques
I
C
I
I
R
R
-
C
Perspectives couleur des espaces
I
C
I
I
R
R
-
-
Présentation échantillons matériaux
I
C
I
I
R
R
-
C
Présentation de la phase APS au client
C
A
I
C
R
R
-
-
Validation formelle de la phase APS
A
A
I
I
C
C
-
-
Paiement honoraires phase APS
R
A
I
I
I
I
-
-
PHASE APD (Avant-Projet Définitif)
















Plans de repérage sols, plinthes, parois
I
C
C
I
R
R
C
-
Plans des plafonds et éclairages
I
C
C
I
R
R
C
C
Élévations cuisines et salles de bains
I
C
C
I
R
R
-
C
Détermination surfaces définitives
I
C
C
I
R
R
C
-
Arrêt définitif du programme
A
A
C
I
C
C
-
-
Choix définitifs des équipements majeurs
A
A
C
I
C
C
-
C
Présentation de la phase APD au client
C
A
I
C
R
R
-
-
Validation formelle de la phase APD
A
A
I
I
C
C
-
-
Paiement honoraires phase APD
R
A
I
I
I
I
-
-
PHASE DCE (Dossier Consultation Entreprises)
















Plans de mobilier / implantation
I
C
C
C
R
R
-
-
Plans de maçonnerie / plâtrerie
I
C
R
C
C
C
C
-
Plans des plafonds + listing matériaux
I
C
C
C
R
R
-
C
Plans d'électricité et réseaux
I
C
R
C
C
C
C
-
Plans revêtements muraux + listing
I
C
C
C
R
R
-
C
Plans revêtements sols + listing
I
C
C
C
R
R
-
C
Liste portes + finitions + quincailleries
I
C
C
C
R
R
-
C
Dossier détail agencements sur mesure
I
C
C
C
R
R
-
C
Dossier détail cuisine + électroménager
I
C
C
C
R
R
-
C
Dossier détail salles de bains + équipements
I
C
C
C
R
R
-
C
Compilation du dossier DCE complet
I
C
A
R
C
C
-
-
Présentation de la phase DCE au client
C
A
C
C
R
R
-
-
Validation formelle de la phase DCE
A
A
C
C
C
C
-
-
Paiement honoraires phase DCE
R
A
I
I
I
I
-
-
PHASE CAHIER DE DÉCORATION (FF&E)
















Prescription mobilier, luminaires, accessoires
I
C
I
I
R
R
-
C
Sourcing fournisseurs mobilier et décoration
I
C
I
I
R
R
-
C
Établissement du cahier de décoration complet
I
C
I
I
R
R
-
C
Présentation du cahier de décoration
C
A
I
I
R
R
-
-
Validation du cahier de décoration
A
A
I
I
C
C
-
-
Paiement honoraires cahier décoration
R
A
I
I
I
I
-
-

Notes importantes :
Toute validation de phase nécessite signature électronique via DocuSign
L'absence de validation dans les 10 jours suivant la présentation bloque le passage à la phase suivante
Toute modification majeure après validation d'une phase peut donner lieu à honoraires complémentaires

3. MATRICE RACI - APPROVISIONNEMENTS ET FOURNITURES
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
ÉCHANTILLONS ET VALIDATION MATÉRIAUX
















Sourcing et proposition échantillons matériaux
I
C
C
I
R
R
R
-
Présentation physique échantillons sur site
I
C
C
C
R
R
R
-
Upload photos HD échantillons dans Plan Radar
I
C
C
R
R
R
R
-
Examen technique et esthétique échantillons
I
C
C
I
R
R
-
-
Validation formelle échantillons (DocuSign)
A
A
I
I
R
R
-
-
Traçabilité validation dans Plan Radar
I
C
C
R
C
C
R
-
COMMANDES MATÉRIAUX ET ÉQUIPEMENTS
















Établissement devis fournitures détaillé
I
C
C
I
C
C
R
-
Validation devis fournitures
A
A
C
C
C
C
I
-
Passation commandes matériaux validés
I
C
C
I
C
C
R
-
Versement acompte 50% commandes (ORKIDAY)
R
A
I
I
-
-
I
-
Suivi des délais de fabrication
I
C
C
C
C
C
R
-
Gestion des retards fournisseurs
I
C
A
R
I
I
R
-
LIVRAISONS SUR CHANTIER
















Coordination planning livraisons / travaux
I
C
C
R
I
I
R
C
Réception matériaux sur site
I
C
C
R
-
-
R
-
Contrôle qualité à réception
I
C
A
R
C
C
R
-
Constat de non-conformité éventuelle
I
C
R
R
C
C
R
-
Gestion des retours ou échanges
I
C
C
R
C
C
R
-
Photos et documentation dans Plan Radar
I
C
C
R
C
C
R
-
Stockage temporaire matériaux sur chantier
I
C
A
R
-
-
C
C
Paiement solde fournitures à livraison
R
A
I
I
-
-
I
-
ÉQUIVALENCES ET SUBSTITUTIONS
















Identification produit non disponible
I
C
C
R
C
C
R
-
Recherche équivalent gamme/qualité/prix
I
C
C
I
R
R
R
-
Proposition équivalent avec justificatif
I
C
C
C
R
R
R
-
Validation équivalent (DocuSign multi-parties)
A
A
I
I
R
R
C
-
Commande équivalent après validation
I
C
C
I
-
-
R
-

Règle critique : Aucune commande ne peut être passée sans validation formelle préalable dans Plan Radar + signature DocuSign conjointe (DMO + CVL + JP).

4. MATRICE RACI - EXÉCUTION DES TRAVAUX PAR LOT
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
DÉMOLITIONS
















Préparation du chantier (protection existant)
I
C
A
R
-
-
-
R
Exécution démolitions selon plans
I
C
A
R
C
C
-
R
Évacuation gravats et déchets
I
C
A
R
-
-
-
R
Contrôle conformité démolitions / plans
I
C
R
R
C
C
-
-
Photos avant/après dans Plan Radar
I
C
C
R
-
-
-
C
GROS ŒUVRE (maçonnerie, structure)
















Exécution travaux de gros œuvre
I
C
A
R
C
C
-
R
Contrôle conformité structure et DTU
I
C
R
R
-
-
-
-
Reprise éventuelle de malfaçons
I
C
A
R
C
C
-
R
Essais et contrôles techniques
I
C
R
R
-
-
-
C
Demande de réception provisoire RP1
I
C
R
R
C
C
-
-
CLOS-COUVERT (menuiseries ext., toiture)
















Pose menuiseries extérieures
I
C
A
R
C
C
-
R
Étanchéité et isolation
I
C
A
R
-
-
-
R
Contrôle conformité et performance
I
C
R
R
-
-
-
-
Demande de réception provisoire RP2
I
C
R
R
C
C
-
-
ÉLECTRICITÉ
















Passage des gaines et câblages
I
C
A
R
C
C
-
R
Implantation des boîtiers selon plans validés
I
C
A
R
C
C
-
R
Pose appareillage (après validation échantillons)
I
C
A
R
C
C
-
R
Raccordement tableau électrique
I
C
A
R
-
-
-
R
Tests et essais de fonctionnement
I
C
R
R
-
-
-
R
Attestation de conformité Consuel
I
C
R
R
-
-
-
R
PLOMBERIE / CHAUFFAGE / VENTILATION
















Passage réseaux eau et évacuation
I
C
A
R
C
C
-
R
Installation chauffage / climatisation
I
C
A
R
-
-
-
R
Installation VMC / ventilation
I
C
A
R
-
-
-
R
Tests étanchéité et pression
I
C
R
R
-
-
-
R
Mise en service et réglages
I
C
R
R
-
-
-
R
CLOISONS ET DOUBLAGES
















Montage cloisons selon plans
I
C
A
R
C
C
-
R
Doublages et isolation
I
C
A
R
-
-
-
R
Contrôle aplomb et équerrage
I
C
R
R
C
C
-
-
Demande de réception provisoire RP3
I
C
R
R
C
C
-
-
PLAFONDS
















Pose plafonds selon plans
I
C
A
R
C
C
-
R
Intégration éclairages encastrés
I
C
A
R
C
C
-
R
Contrôle finitions et planéité
I
C
R
R
C
C
-
-
REVÊTEMENTS DE SOLS
















Préparation supports (ragréage si nécessaire)
I
C
A
R
C
C
-
R
Pose parquets selon échantillon validé
I
C
A
R
C
C
C
R
Pose carrelages / marbres selon échantillon
I
C
A
R
C
C
C
R
Ponçage et finition parquets
I
C
A
R
C
C
-
R
Contrôle conformité échantillon et planéité
I
C
R
R
R
R
-
-
Demande validation dans Plan Radar
I
C
C
R
R
R
-
-
Validation sols
-
A
I
I
R
R
-
-
REVÊTEMENTS MURAUX (peintures, faïences, papiers peints)
















Préparation supports (enduits, ponçage)
I
C
A
R
C
C
-
R
Application peintures selon échantillons
I
C
A
R
C
C
-
R
Pose faïences salles de bains selon plans
I
C
A
R
C
C
C
R
Pose papiers peints selon échantillons
I
C
A
R
C
C
-
R
Contrôle conformité couleurs et finitions
I
C
R
R
R
R
-
-
Validation revêtements muraux
-
A
I
I
R
R
-
-
Demande de réception provisoire RP4
I
C
R
R
C
C
-
-
MENUISERIES INTÉRIEURES
















Pose portes intérieures selon listing
I
C
A
R
C
C
-
R
Pose placards et agencements sur mesure
I
C
A
R
C
C
-
R
Pose quincaillerie selon spécifications
I
C
A
R
C
C
-
R
Contrôle fonctionnement et finitions
I
C
R
R
R
R
-
-
Validation menuiseries
-
A
I
I
R
R
-
-
CUISINES
















Pose meubles de cuisine selon plans validés
I
C
A
R
C
C
-
R
Installation plan de travail
I
C
A
R
C
C
C
R
Pose électroménager
I
C
A
R
C
C
-
R
Raccordements eau / électricité
I
C
A
R
-
-
-
R
Tests fonctionnement tous équipements
I
C
R
R
C
C
-
R
Validation cuisine
-
A
I
I
R
R
-
-
SALLES DE BAINS / SANITAIRES
















Pose meubles vasque selon plans
I
C
A
R
C
C
C
R
Installation baignoires / douches
I
C
A
R
C
C
C
R
Installation WC, robinetterie
I
C
A
R
C
C
C
R
Raccordements et tests étanchéité
I
C
R
R
-
-
-
R
Pose accessoires (porte-serviettes, miroirs)
I
C
A
R
C
C
-
R
Validation salles de bains
-
A
I
I
R
R
-
-
Demande de réception provisoire RP5
I
C
R
R
C
C
-
-
LUMINAIRES ET APPAREILLAGE FINAL
















Pose luminaires selon plans et échantillons
I
C
A
R
C
C
C
R
Pose interrupteurs / prises finaux
I
C
A
R
C
C
-
R
Raccordements et tests d'éclairage
I
C
R
R
C
C
-
R
Réglages intensité / couleur si applicable
I
C
C
R
R
R
-
R
Validation éclairages
-
A
I
I
R
R
-
-
FINITIONS ET PARACHÈVEMENTS
















Pose plinthes
I
C
A
R
C
C
-
R
Retouches peintures
I
C
A
R
C
C
-
R
Joints silicone finaux
I
C
A
R
-
-
-
R
Nettoyage approfondi du chantier
I
C
A
R
-
-
-
R
Enlèvement protections et déchets
I
C
A
R
-
-
-
R
Demande de réception provisoire RP6
I
C
R
R
C
C
-
-

Note : Pour chaque lot, le MOE (A) est responsable final de la conformité, TDK (R) coordonne l'exécution, CVL et JP (C) sont consultées pour validation esthétique et conformité au projet décoratif.

5. MATRICE RACI - SUIVI QUALITATIF ET CONTRÔLES
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
VISITES DE CHANTIER
















Visite hebdomadaire du Chef de Projet
I
C
C
A/R
I
I
-
I
Visite hebdomadaire Architectes-Déco
I
C
C
C
A/R
A/R
-
I
Visite du Maître d'Ouvrage / Déléguée
A/R
A/R
C
C
C
C
-
-
Compte rendu de visite dans Plan Radar
I
C
C
R
C
C
-
-
CONTRÔLE QUALITÉ CONTINU
















Autocontrôle quotidien MOE
I
C
A/R
R
-
-
-
-
Contrôle qualité Architectes-Déco (aspects déco)
I
C
C
C
A/R
A/R
-
-
Identification non-conformités
I
C
R
R
R
R
-
C
Création fiche réserve dans Plan Radar
I
C
R
R
C
C
-
-
Photographie des non-conformités
I
C
C
R
C
C
-
C
VISA DES PLANS D'EXÉCUTION
















Fourniture plans d'atelier par entreprises
I
C
C
R
-
-
-
R
Examen conformité plans / projet
I
C
R
R
R
R
-
-
Visa technique plans d'exécution
I
C
A
R
-
-
-
-
Visa esthétique et décoratif
I
C
C
C
A
A
-
-
Retour annotations et corrections
I
C
R
R
C
C
-
C
VALIDATION AVANT MISE EN ŒUVRE
















Demande validation avant pose (ouvrage sensible)
I
C
C
R
C
C
-
R
Visite validation préalable sur site
-
A
C
C
R
R
-
-
Photos et annotations Plan Radar
I
C
C
R
R
R
-
-
Autorisation de poursuivre
I
A
C
C
C
C
-
I


6. MATRICE RACI - RÉCEPTIONS ET LEVÉES DE RÉSERVES
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
RÉCEPTIONS PROVISOIRES (RP1 à RP6)
















Demande de réception provisoire
I
C
R
R
I
I
-
C
Convocation réunion de réception (8j avant)
I
A
R
R
C
C
-
C
Préparation check-list réception Plan Radar
I
C
R
R
C
C
-
-
Visite contradictoire de réception
A
A
R
R
R
R
-
C
Examen conformité selon DTU et plans
C
A
R
R
R
R
-
-
Qualification réserves (mineures/majeures)
C
A
C
C
R
R
-
-
Rédaction PV de réception provisoire
I
C
R
R
C
C
-
-
Signature PV réception (DocuSign)
I
A
R
R
R
R
-
-
Saisie réserves dans Plan Radar
I
C
C
R
C
C
-
-
Définition délais de levée des réserves
C
A
R
R
C
C
-
C
LEVÉE DES RÉSERVES
















Planification travaux de levée
I
C
A
R
-
-
-
R
Exécution corrections et reprises
I
C
A
R
C
C
-
R
Notification fin de levée dans Plan Radar
I
C
R
R
-
-
-
C
Contre-visite validation levée (sous 5j)
-
A
C
C
R
R
-
-
Photos avant/après corrections
I
C
C
R
C
C
-
C
Validation levée réserve
-
A
I
I
R
R
-
-
Mise à jour statut "Réserve levée" Plan Radar
I
C
C
R
C
C
-
-
RÉCEPTION DÉFINITIVE
















Vérification levée de toutes réserves RP
I
C
R
R
R
R
-
-
Demande de réception définitive
I
C
R
R
I
I
-
-
Convocation réunion réception définitive (15j avant)
I
A
R
R
C
C
-
C
Visite complète finale contradictoire
A
A
R
R
R
R
-
C
Contrôle conformité globale de l'Ouvrage
C
A
R
R
R
R
-
-
Essais finaux de tous équipements
I
C
R
R
-
-
-
R
Rédaction PV réception définitive
I
C
R
R
C
C
-
-
Décision : Réception sans/avec réserves/refus
A
A
C
C
C
C
-
-
Signature PV réception définitive (DocuSign)
A
A
R
R
R
R
-
-
Levée réserves éventuelles réception définitive
I
C
A
R
C
C
-
R

Principe clé : La Déléguée (DMO) a pouvoir de valider les réceptions au nom du MO. Les Architectes-Déco ont un rôle déterminant (R) dans la qualification des réserves sur les aspects esthétiques et décoratifs.

7. MATRICE RACI - GESTION DE PROJET ET COORDINATION
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
PLANNING
















Établissement planning

















Réessayer
J
Continuer
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
PLANNING
















Établissement planning initial détaillé
C
A
R
R
C
C
C
C
Mise à jour hebdomadaire du planning
I
C
R
R
C
C
I
I
Identification des retards
I
C
R
R
I
I
I
C
Analyse causes de retards
I
C
R
R
C
C
C
C
Proposition mesures de rattrapage
C
A
R
R
C
C
C
C
Décision report date de livraison
A
A
C
C
C
C
I
I
Communication nouveau planning
I
A
R
R
I
I
I
I
Gestion des interdépendances entre lots
I
C
A
R
C
C
C
C
Coordination arrivée matériaux / avancement
I
C
R
R
I
I
R
C
RÉUNIONS DE CHANTIER
















Convocation réunions hebdomadaires
I
C
R
R
C
C
I
C
Animation des réunions
I
C
R
R
C
C
C
C
Participation aux réunions
C
A
R
R
R
R
C
C
Rédaction compte rendu (sous 48h)
I
C
R
R
C
C
-
-
Diffusion CR à tous participants
I
C
R
R
I
I
I
I
Validation compte rendu (DocuSign)
I
A
R
R
R
R
-
-
Suivi actions du CR précédent
I
C
R
R
C
C
C
C
GESTION BUDGÉTAIRE
















Suivi budget global du projet
A
A
R
R
I
I
C
-
Établissement situations mensuelles
I
C
R
R
-
-
-
-
Vérification conformité situations
C
A
C
C
-
-
-
-
Validation situations pour paiement
A
A
C
C
-
-
-
-
Paiement situations validées (30j)
R
A
I
I
-
-
-
-
Identification travaux supplémentaires
I
C
R
R
C
C
C
C
Chiffrage travaux supplémentaires
I
C
R
R
C
C
C
C
Émission Ordre de Service travaux suppl.
A
A
C
C
C
C
I
I
Signature avenant si >5% budget initial
A
A
C
C
C
C
-
-
OUTILS NUMÉRIQUES (Plan Radar, RACI)
















Mise à jour quotidienne Plan Radar
I
C
R
R
C
C
C
C
Création observations et demandes validation
I
C
R
R
R
R
C
C
Traitement et réponse aux observations
I
C
R
R
C
C
C
C
Validations formelles dans Plan Radar
-
A
I
I
R
R
-
-
Upload photos avancement
I
C
R
R
C
C
C
C
Mise à jour % avancement par lot
I
C
R
R
C
C
-
-
Export reportings pour réunions
I
C
R
R
I
I
-
-
Mise à jour RACI en cas d'évolution
C
A
R
R
C
C
C
-
COMMUNICATION
















Communication régulière avec le client
I
A
R
R
C
C
-
-
Réponse aux questions du client (48h max)
I
A
R
R
C
C
C
-
Information des retards ou difficultés
I
A
R
R
C
C
C
-
Information changements d'équipe
I
A
R
R
I
I
I
I
Gestion communication voisinage
I
C
A
R
-
-
-
-
COORDINATION INTER-ENTREPRISES
















Planification interventions simultanées
I
C
A
R
C
C
C
R
Gestion des conflits entre corps d'état
I
C
A
R
C
C
C
C
Organisation réunions de coordination
I
C
R
R
C
C
C
C
Arbitrage en cas de litige technique
C
A
R
R
C
C
C
C
SÉCURITÉ ET ENVIRONNEMENT
















Respect règles sécurité chantier
I
C
A
R
-
-
-
R
Tenue et mise à jour PPSPS
I
C
A
R
-
-
-
C
Contrôle port EPI par tous intervenants
I
C
A
R
-
-
-
C
Signalement incidents sécurité
I
C
R
R
I
I
I
R
Mise en place mesures correctives sécurité
I
C
A
R
-
-
-
C
Gestion et tri des déchets
I
C
A
R
-
-
-
R
Évacuation régulière gravats
I
C
A
R
-
-
-
R
Tenue bordereaux suivi déchets (BSD)
I
C
R
R
-
-
-
C
Maintien propreté quotidienne chantier
I
C
A
R
-
-
-
R
GESTION DES IMPRÉVUS ET ALÉAS
















Identification aléa technique imprévu
I
C
R
R
C
C
C
C
Évaluation impact planning et budget
I
C
R
R
C
C
C
C
Proposition solutions alternatives
C
A
R
R
C
C
C
C
Décision sur solution à mettre en œuvre
A
A
C
C
C
C
C
-
Formalisation par Ordre de Service
A
A
C
C
-
-
-
-
Demande suspension délai contractuel
C
A
R
R
C
C
C
-
Validation suspension et report délais
A
A
C
C
-
-
-
-


8. MATRICE RACI - SITUATIONS DE PAIEMENT
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
SITUATIONS MENSUELLES TRAVAUX (MOE)
















Constat avancement physique sur site
I
C
R
R
C
C
-
C
Établissement situation mensuelle détaillée
I
C
R
R
I
I
-
-
Calcul % avancement par lot
I
C
R
R
C
C
-
-
Déduction retenue de garantie 5%
I
C
R
R
-
-
-
-
Intégration travaux supplémentaires validés
I
C
R
R
-
-
-
-
Transmission situation au client (LRAR/email AR)
I
A
R
R
-
-
-
-
Réception et examen situation (5j)
R
A
I
I
-
-
-
-
Demande justificatifs complémentaires
R
A
I
I
-
-
-
-
Visite contradictoire si contestation
A
A
R
R
C
C
-
-
Contestation motivée (si désaccord)
R
A
I
I
-
-
-
-
Validation situation (tacite après 5j ou expresse)
A
A
I
I
-
-
-
-
Paiement partie non contestée (30j)
R
A
I
I
-
-
-
-
Désignation expert si désaccord persistant
A
A
C
C
-
-
-
-
Paiement selon rapport expert
R
A
I
I
-
-
-
-
SITUATIONS FOURNITURES (ORKIDAY)
















Établissement factures fournitures
I
C
I
I
-
-
R
-
Transmission factures au client
I
A
I
I
-
-
R
-
Vérification conformité livraisons
C
A
C
C
C
C
R
-
Validation factures fournitures
A
A
I
I
-
-
I
-
Paiement fournitures selon échéancier
R
A
I
I
-
-
I
-
HONORAIRES ARCHITECTES-DÉCORATRICES
















Établissement factures par phase
I
C
I
I
R
R
-
-
Transmission factures AS CONCEPT
I
C
C
C
R
R
-
-
Vérification conformité phase achevée
C
A
R
R
-
-
-
-
Validation factures honoraires
A
A
C
C
-
-
-
-
Paiement honoraires (30j)
R
A
I
I
I
I
-
-
RETENUE DE GARANTIE
















Prélèvement 5% sur chaque situation
I
C
R
R
-
-
-
-
Conservation retenue jusqu'à réception définitive
I
C
R
R
-
-
-
-
Restitution 1ère moitié (30j après RD)
R
A
I
I
-
-
-
-
Restitution 2ème moitié (12 mois après RD)
R
A
I
I
-
-
-
-
Substitution par caution bancaire (option)
C
A
R
R
-
-
-
-
Conservation si réserves non levées
A
A
C
C
-
-
-
-


9. MATRICE RACI - DOCUMENTATION ET DOSSIERS
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
PLANS ET DOCUMENTS TECHNIQUES
















Plans d'exécution tous corps d'état
I
C
R
R
C
C
-
R
Plans de synthèse (réseaux, structure)
I
C
R
R
C
C
-
C
Plans de récolement (as-built)
I
C
R
R
C
C
-
C
Nomenclatures et quantitatifs
I
C
R
R
C
C
-
C
Schémas électriques et fluides
I
C
R
R
-
-
-
R
DOSSIER DES OUVRAGES EXÉCUTÉS (DOE)
















Constitution progressive du DOE
I
C
R
R
C
C
-
C
Collecte notices techniques équipements
I
C
R
R
-
-
C
R
Collecte certificats de garantie
I
C
R
R
-
-
C
R
Collecte fiches techniques matériaux
I
C
R
R
C
C
R
R
Collecte attestations conformité
I
C
R
R
-
-
-
R
Collecte PV réceptions et levées réserves
I
C
R
R
C
C
-
-
Organisation et indexation du DOE
I
C
R
R
C
C
-
-
Remise DOE complet (3 mois après RD)
I
A
R
R
C
C
-
-
Validation DOE reçu
A
A
C
C
-
-
-
-
DIUO (Dossier Intervention Ultérieure sur Ouvrage)
















Élaboration DIUO si applicable
I
C
R
R
-
-
-
C
Mise à jour DIUO en fin de chantier
I
C
R
R
-
-
-
C
Remise DIUO au client
I
A
R
R
-
-
-
-
ATTESTATIONS ET CONFORMITÉS
















Attestation conformité électrique (Consuel)
I
C
R
R
-
-
-
R
Attestation conformité gaz si applicable
I
C
R
R
-
-
-
R
Attestation conformité assainissement
I
C
R
R
-
-
-
R
Déclaration d'achèvement travaux (DAT)
I
C
R
R
-
-
-
-
Remise attestations au client (15j après RD)
I
A
R
R
-
-
-
-
GARANTIES ET ASSURANCES
















Attestation assurance décennale MOE
I
A
R
R
-
-
-
-
Attestations assurance sous-traitants
I
C
R
R
-
-
-
R
Certificats garantie matériaux et équipements
I
C
R
R
-
-
R
R
Conditions d'entretien et maintenance
I
C
R
R
C
C
R
R


10. MATRICE RACI - GESTION DES LITIGES ET RÉSILIATION
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
GESTION DES DÉSACCORDS
















Identification et notification désaccord
R
R
R
R
R
R
R
R
Organisation réunion de conciliation (15j)
C
A
R
R
C
C
C
C
Participation réunion amiable
A
A
R
R
R
R
C
C
Rédaction PV accord ou désaccord
I
C
R
R
C
C
-
-
EXPERTISE AMIABLE
















Proposition recours expert amiable
R
R
R
R
R
R
R
-
Accord commun désignation expert
A
A
C
C
C
C
C
-
Désignation expert (liste officielle)
A
A
R
R
-
-
-
-
Coopération avec mission expert
R
R
R
R
R
R
R
R
Réception et examen rapport expert
R
R
R
R
R
R
R
-
Décision suite rapport expert
A
A
C
C
C
C
C
-
Paiement honoraires expert (50/50 ou 100%)
R
R
I
I
-
-
-
-
MÉDIATION
















Proposition recours médiation
R
R
R
R
R
R
-
-
Accord commun médiation
A
A
C
C
C
C
-
-
Désignation médiateur professionnel
A
A
C
C
C
C
-
-
Participation séances médiation
A
A
R
R
R
R
-
-
Signature protocole d'accord si succès
A
A
C
C
C
C
-
-
RÉSILIATION AMIABLE
















Proposition résiliation amiable
R
R
R
R
R
R
-
-
Réunion négociation conditions (15j)
A
A
R
R
R
R
C
-
Rédaction protocole résiliation
I
C
R
R
C
C
-
-
Signature protocole (toutes parties)
A
A
R
R
R
R
-
-
Constat contradictoire avancement
A
A
R
R
R
R
-
C
Établissement décompte définitif
C
A
R
R
C
C
C
-
Remise documents et plans en l'état
I
A
R
R
R
R
-
-
Restitution sommes non engagées (30j)
I
A
R
R
-
-
-
-
RÉSILIATION POUR FAUTE
















Constat manquement grave contractuel
R
R
R
R
R
R
R
-
Envoi mise en demeure LRAR (15j minimum)
R
R
R
R
R
R
R
-
Réception et analyse mise en demeure
R
R
R
R
R
R
R
-
Tentative régularisation dans délai imparti
-
-
R
R
-
-
R
R
Organisation réunion pour solution amiable
C
A
R
R
C
C
C
-
Notification résiliation si non-régularisation
A
A
R
R
-
-
-
-
Cessation immédiate travaux
I
C
R
R
-
-
-
R
Libération chantier (8j)
I
C
R
R
-
-
-
R
Établissement décompte contradictoire (15j)
A
A
R
R
C
C
C
-
Désignation expert judiciaire si désaccord
A
A
C
C
-
-
-
-
Restitution sommes ou indemnisation
R
R
I
I
-
-
-
-
CONTENTIEUX JUDICIAIRE
















Saisine Tribunal de Commerce de Paris
A
A
C
C
C
C
-
-
Saisine juge des référés (urgence)
A
A
C
C
C
C
-
-
Constitution et mandatement avocat
A
A
I
I
I
I
-
-
Fourniture pièces et justificatifs
R
R
R
R
R
R
R
-
Poursuite travaux pendant procédure (si possible)
C
A
R
R
C
C
-
R
Exécution décision de justice
R
R
R
R
R
R
R
-


11. MATRICE RACI - DÉCORATION ET MOBILIER (Phase FF&E)
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
PRESCRIPTION ET SOURCING
















Élaboration cahier de décoration
I
C
I
I
R
R
-
-
Sourcing mobilier, luminaires, accessoires
I
C
I
I
R
R
C
-
Recherche fournisseurs art et objets déco
I
C
I
I
R
R
C
-
Présentation sélection au client
C
A
I
I
R
R
-
-
Validation sélection mobilier/décoration
A
A
I
I
C
C
-
-
COMMANDES ET GESTION FOURNISSEURS
















Gestion commandes mobilier/décoration
I
C
I
I
R
R
C
-
Suivi administratif (devis, factures)
I
C
I
I
R
R
C
-
Planification livraisons
I
C
C
R
R
R
C
-
Coordination timing avec fin travaux
I
C
C
R
R
R
-
-
Contrôle qualité à réception
I
C
I
I
R
R
C
-
INSTALLATION ET MISE EN PLACE
















Planification installation avec MOE
I
C
C
R
R
R
-
-
Stockage temporaire si nécessaire
I
C
C
C
R
R
-
-
Déballage et gestion déchets emballage
I
C
I
I
R
R
-
C
Installation et pose mobilier
I
C
C
C
R
R
-
C
Mise en place accessoires et art
I
C
I
I
R
R
-
-
Stylisme final et ajustements
I
C
I
I
R
R
-
-
Passage de relais (notices, entretien)
I
A
I
I
R
R
-
-
Validation installation finale
A
A
I
I
C
C
-
-
SERVICE APRÈS-VENTE
















Gestion SAV mobilier et équipements
I
C
I
I
R
R
C
-
Interface avec fournisseurs pour SAV
I
C
I
I
R
R
C
-
Suivi réparations ou échanges
I
C
I
I
R
R
C
-


12. MATRICE RACI - CLÔTURE DU PROJET
Tâche / Décision
MO
DMO
MOE
TDK
CVL
JP
ORK
ST
RÉCEPTION DÉFINITIVE ET LIVRAISON
















Vérification levée toutes réserves
I
C
R
R
R
R
-
-
Organisation réception définitive
I
C
R
R
C
C
-
-
Visite finale complète contradictoire
A
A
R
R
R
R
-
C
Signature PV réception définitive
A
A
R
R
R
R
-
-
Remise clés définitives au client
I
A
R
R
-
-
-
-
REMISE DOCUMENTATION
















Remise DOE complet (papier + numérique)
I
A
R
R
C
C
-
-
Remise plans récolement
I
A
R
R
C
C
-
-
Remise notices et garanties
I
A
R
R
C
C
C
-
Remise DIUO si applicable
I
A
R
R
-
-
-
-
DÉCOMPTE FINAL
















Établissement décompte général final
I
C
R
R
-
-
-
-
Vérification conformité décompte
C
A
C
C
-
-
-
-
Validation décompte final
A
A
C
C
-
-
-
-
Paiement solde (hors retenue garantie)
R
A
I
I
-
-
-
-
RETENUE DE GARANTIE
















Restitution 1ère moitié (RD + 30j)
R
A
I
I
-
-
-
-
Période garantie parfait achèvement (12 mois)
I
C
R
R
C
C
-
-
Restitution 2ème moitié (RD + 12 mois + 30j)
R
A
I
I
-
-
-
-
ARCHIVAGE ET CAPITALISATION
















Constitution dossier complet projet
I
C
R
R
C
C
-
-
Archivage numérique tous documents
I
C
R
R
C
C
-
-
Débriefing interne équipe projet
I
C
R
R
R
R
-
-
Capitalisation retours d'expérience
I
C
R
R
C
C
-
-
COMMUNICATION ET RÉFÉRENCES
















Demande autorisation photos pour portfolio
C
A
C
C
R
R
-
-
Organisation shooting photo si accord
C
A
I
I
R
R
-
-
Publication sur supports communication
C
A
-
-
R
R
-
-
Demande témoignage client
C
A
C
C
R
R
-
-


NOTES D'UTILISATION DE LA MATRICE RACI
1. Consultation de la matrice
Cette matrice est un document de référence contractuel.
Elle doit être consultée en cas de doute sur "qui fait quoi" sur une tâche donnée
Elle est accessible à tous les intervenants via l'espace documentaire partagé du projet
Version numérique interactive disponible sur [plateforme collaborative - à définir]
Version PDF téléchargeable pour consultation hors ligne
2. Mise à jour de la matrice
La matrice peut évoluer au cours du projet.
Toute modification doit être validée en réunion de chantier
Les modifications sont tracées avec date, version, et motif
Diffusion de la version mise à jour à tous les intervenants sous 48h
Responsable de la mise à jour : Chef de Projet TDK
Archivage de toutes les versions successives
3. Résolution des ambiguïtés
En cas d'ambiguïté ou de conflit de responsabilités :
Se référer d'abord à la matrice RACI
Si la matrice ne couvre pas le cas précis, se référer au contrat principal
Si le contrat n'est pas explicite, interroger le Chef de Projet TDK
En dernier ressort, arbitrage par la Déléguée du Maître d'Ouvrage (Amanda)
4. Principes de gouvernance
Règles d'or pour l'utilisation de la matrice :
Le "A" décide : La personne "Accountable" a le pouvoir de décision final et en assume la responsabilité
Le "R" exécute : Les personnes "Responsible" font le travail mais ne décident pas seules
Le "C" est consulté AVANT : Son avis doit être demandé avant la décision ou l'exécution
Le "I" est informé APRÈS : Il reçoit l'information une fois la tâche accomplie, sans pouvoir de blocage
Un seul "A" par tâche : Évite les confusions et garantit la responsabilité unique
Respecter les "C" : Ne pas exécuter une tâche marquée "C" pour quelqu'un sans avoir recueilli son avis
5. Cas particuliers
Statut spécial des Architectes-Décoratrices (CVL et JP) :
Elles ont un pouvoir de validation (R→A) sur tous les aspects esthétiques, décoratifs et de cohérence d'ensemble
Leur avis doit être systématiquement recueilli (C) avant toute exécution touchant à la décoration
En cas de désaccord technique entre MOE et Architectes-Déco, la Déléguée (DMO) arbitre
Pouvoir de la Déléguée du Maître d'Ouvrage (Amanda) :
Elle peut exercer tous les pouvoirs du Maître d'Ouvrage (MO) mentionnés dans la matrice
Ses décisions engagent pleinement le Maître d'Ouvrage
Elle est l'interlocuteur privilégié quotidien du projet
6. Sanctions en cas de non-respect
Le non-respect de la matrice RACI peut entraîner :
Retards dans l'exécution par confusion des responsabilités
Malfaçons par défaut de consultation des personnes compétentes
Contentieux en cas de litige sur "qui devait faire quoi"
Application des clauses de responsabilité contractuelle
Dans les cas graves : motif de résiliation pour manquement aux obligations
7. Formation et appropriation
Au démarrage du projet :
Session de formation de 1h30 à la matrice RACI pour tous les intervenants
Explication des rôles R-A-C-I avec exemples concrets du projet
Distribution d'une version imprimée à chaque participant
Questions/réponses et clarification des zones d'ambiguïté
8. Support et assistance
Pour toute question sur l'utilisation de la matrice RACI :
Référent RACI du projet :
Albert Avy Ohnona - Chef de Projet TDK
Email : [à compléter]
Téléphone : [à compléter]
Disponibilité : Lundi-Vendredi 8h-19h
En cas d'urgence ou de conflit :
Déléguée du Maître d'Ouvrage - Amanda [Nom]
Email : [à compléter]
Téléphone : [à compléter]

VERSION ET HISTORIQUE
Version actuelle : 1.0
Date d'établissement : [Date signature contrat]
Date de dernière mise à jour : [Date]

Version
Date
Auteur
Nature modification
Validée par
1.0
[Date]
TDK
Version initiale
MO, DMO, MOE, CVL, JP
-
-
-
-
-

Historique des modifications :
FIN DE L'ANNEXE I - MATRICE RACI DÉTAILLÉE

Cette matrice RACI complète et détaillée clarifie précisément les responsabilités de chaque intervenant sur l'ensemble des phases et tâches du projet de rénovation du 18 Villa Scheffer. Elle constitue un outil de gouvernance essentiel pour éviter les confusions, les oublis et les conflits de responsabilités tout au long du projet.

