# Analyse de risques EBIOS RM – Boulangeries Durand (cas fictif)

Analyse de risques cyber complète, menée selon la méthode **EBIOS Risk Manager** de l'ANSSI, sur une PME fictive de 5 boutiques. L'étude a été réalisée de bout en bout dans l'outil GRC open source **CISO Assistant** (intuitem), auto-hébergé avec Docker.

> ⚠️ « Boulangeries Durand » est une entreprise **fictive**, créée pour cet exercice. Toutes les données sont inventées.

![Vue d'ensemble de l'étude](captures/01-vue-ensemble-etude.png)

---

## 🎯 Objectif

Montrer, sur un cas réaliste de PME, la démarche complète d'une analyse de risques :
cadrage, identification des menaces, scénarios d'attaque, évaluation des risques, puis plan de traitement chiffré.

## 🏢 Le contexte

| | |
|---|---|
| **Entreprise** | Boulangeries Durand : 5 boutiques, un atelier de production central, vente en ligne |
| **SI** | Site e-commerce chez un hébergeur, Microsoft 365, caisses en boutique, serveur, SI administré à distance par un prestataire informatique |
| **Périmètre** | Vente en ligne, production, caisses des boutiques, paie, relation client |
| **Méthode** | EBIOS RM (ANSSI), méthode de cotation « Expresse » |
| **Outil** | CISO Assistant Community Edition (Docker, Windows) |
| **Référentiel** | Matrice de risques 4x4 EBIOS RM et Guide d'hygiène informatique de l'ANSSI |

## 🧭 Démarche : les 5 ateliers

| Atelier | Ce que j'ai fait | Résultat |
|---|---|---|
| **1. Cadrage et socle** | Valeurs métier, biens supports, événements redoutés et leur gravité, audit du socle de sécurité (Guide d'hygiène ANSSI) | 12 actifs, 6 événements redoutés, 5 écarts de conformité |
| **2. Sources de risque** | Identification et évaluation des couples source de risque / objectif visé | 4 couples évalués, 3 retenus |
| **3. Scénarios stratégiques** | Cartographie de l'écosystème (criticité des parties prenantes), scénarios et chemins d'attaque | 5 parties prenantes, 3 scénarios stratégiques, 5 chemins d'attaque |
| **4. Scénarios opérationnels** | Actions élémentaires (12), modes opératoires, cotation de la vraisemblance | 5 scénarios opérationnels |
| **5. Traitement du risque** | Registre des risques, stratégie de traitement, mesures, risques résiduels, plan d'action chiffré | 6 risques traités, 6 mesures |

## 🔍 Principaux constats

**Écarts du socle de sécurité (Guide d'hygiène ANSSI)**
- Aucune sensibilisation des salariés au phishing
- Pas de clause de sécurité dans le contrat du prestataire informatique
- Comptes partagés sur les caisses des boutiques
- Pas d'authentification multifacteur (MFA) sur Microsoft 365
- Sauvegardes du serveur non testées et non déconnectées

**Partie prenante la plus critique** : le prestataire informatique (criticité 4), qui administre tout le SI à distance.

## ⚠️ Registre des risques

| Risque | Scénario | Niveau initial | Traitement | Mesures | Niveau résiduel |
|---|---|---|---|---|---|
| R.01 | Rançongiciel via le prestataire informatique | 🔴 Élevé | Réduire | M1, M2 | 🟠 Moyen |
| R.02 | Rançongiciel par phishing direct | 🔴 Élevé | Réduire | M4, M5, M6 | 🟠 Moyen |
| R.03 | Fraude au faux RIB via le cabinet comptable | 🟠 Moyen | Réduire | M3 | 🟢 Faible |
| R.04 | Fraude au faux RIB par usurpation d'un fournisseur | 🔴 Élevé | Réduire | M3, M5 | 🟢 Faible |
| R.05 | Vol de la base clients via le site e-commerce | 🟠 Moyen | Accepter | – | 🟠 Moyen |
| R.06 | Atteinte aux données de paie | 🟢 Faible | Accepter | – | 🟢 Faible |

**Résultat : plus aucun risque élevé après traitement.**

![Matrice des risques avant / après traitement](captures/02-registre-risques-avant-apres.png)

## 🛠️ Plan d'action

| Mesure | Priorité | Effort | Échéance | Coût de mise en œuvre | Coût annuel |
|---|---|---|---|---|---|
| M3 – Double validation des changements de RIB par rappel téléphonique | P1 | Très petit | 15/01/2027 | 0 € | 0 € |
| M4 – MFA sur Microsoft 365 | P1 | Petit | 31/01/2027 | 0 € | 0 € |
| M6 – Sauvegardes hors ligne et tests de restauration | P1 | Moyen | 31/01/2027 | 1 000 € | 500 € |
| M2 – MFA et journalisation sur l'outil d'accès à distance | P2 | Petit | 31/01/2027 | 300 € | 200 € |
| M5 – Sensibilisation des salariés au phishing | P2 | Moyen | 28/02/2027 | 500 € | 1 500 € |
| M1 – Clause de sécurité et droit d'audit dans le contrat d'infogérance | P2 | Petit | 31/03/2027 | 0 € | 0 € |

**Budget** : environ **1 800 €** de mise en œuvre et **2 200 € par an**, plus **7,5 jours-personne** de mise en place et **6 jours-personne par an**.

![Plan d'action](captures/03-plan-action.png)

## 🗺️ Exemple de chemin d'attaque

Scénario S1 : un cybercriminel passe par le prestataire informatique pour déployer un rançongiciel et bloquer la production et les ventes.

![Chemin d'attaque du scénario S1](captures/04-chemin-attaque-S1.png)

## 📁 Contenu du dépôt

```
├── README.md
├── synthese.md                 Synthèse de 2 pages destinée à la direction
├── exports/
│   ├── rapport-ebios-rm.pdf    Rapport généré par CISO Assistant
│   └── export-ebios-rm.xlsx    Export Excel de l'étude
└── captures/                   Captures d'écran de l'outil
```

## 💡 Ce que j'ai appris

- Dérouler les 5 ateliers d'EBIOS RM, du cadrage jusqu'au plan d'action
- Relier chaque risque à une source, un chemin d'attaque et un événement redouté (traçabilité)
- Évaluer la menace venant de l'écosystème (prestataires, fournisseurs)
- Choisir une stratégie de traitement (réduire ou accepter) et la justifier
- Chiffrer un plan d'action (coûts, jours-personne, priorités) pour aider la direction à décider
- Installer et utiliser un outil GRC open source (CISO Assistant, Docker)

## 📚 Références

- [ANSSI – La méthode EBIOS Risk Manager](https://cyber.gouv.fr/la-methode-ebios-risk-manager)
- [ANSSI – Guide d'hygiène informatique](https://cyber.gouv.fr/publications/guide-dhygiene-informatique)
- [CISO Assistant (intuitem)](https://github.com/intuitem/ciso-assistant-community)
