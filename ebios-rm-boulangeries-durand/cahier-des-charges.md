# Cahier des charges – Analyse de risques cyber des Boulangeries Durand

**Commanditaire** : M. Durand, gérant des Boulangeries Durand · **Réalisation** : [Prénom Nom], analyste GRC
**Version** : 1.0 · **Date** : 11/12/2026
*Cas d'étude fictif réalisé dans un cadre de formation.*

---

## 1. Contexte

Les Boulangeries Durand sont une PME qui exploite **5 boutiques**, un **atelier de production central** et un **site de vente en ligne**.

Leur système d'information (SI) comprend :
- un site e-commerce hébergé chez un prestataire d'hébergement ;
- la suite Microsoft 365 (messagerie, documents) ;
- des caisses dans chaque boutique ;
- un serveur qui stocke les recettes, les commandes et les données de gestion ;
- des postes de travail administratifs.

Le SI est administré **à distance par un prestataire informatique**. La comptabilité est confiée à un cabinet comptable, et le paiement en ligne passe par un prestataire de paiement.

L'entreprise ne s'est jamais posé la question de sa sécurité de façon structurée. Après plusieurs cas de rançongiciels et de fraudes au faux RIB chez des commerçants de la région, le gérant souhaite savoir à quels risques il est exposé et quoi faire en priorité.

## 2. Objectifs

1. **Identifier** les risques cyber qui pourraient arrêter l'activité, causer une perte financière ou exposer les données clients.
2. **Évaluer** ces risques selon leur gravité et leur vraisemblance.
3. **Proposer** un plan d'action priorisé et chiffré, adapté au budget d'une PME.
4. **Permettre au gérant de décider** quels risques traiter et lesquels accepter.

## 3. Périmètre

**Dans le périmètre**
- Vente en ligne (site e-commerce et paiement)
- Production (atelier central)
- Vente en boutique (caisses)
- Paie et ressources humaines
- Relation client (fichier clients, programme de fidélité)
- Les prestataires et partenaires qui ont accès au SI ou aux données

**Hors périmètre**
- Sécurité physique des boutiques (vols, intrusions)
- Risques sanitaires et alimentaires
- Tests techniques d'intrusion
- Mise en œuvre des mesures recommandées (seule la recommandation est demandée)

## 4. Méthode et outils imposés

| Élément | Exigence |
|---|---|
| **Méthode** | EBIOS Risk Manager (ANSSI), les 5 ateliers |
| **Cotation** | Matrice de risques 4x4 EBIOS RM (gravité × vraisemblance) |
| **Socle de sécurité** | Guide d'hygiène informatique de l'ANSSI |
| **Outil** | CISO Assistant (outil GRC open source) |
| **Seuil d'acceptation** | Aucun risque de niveau « Élevé » ne peut être accepté. Les risques « Moyens » peuvent être acceptés s'ils sont justifiés et validés par le gérant. |

## 5. Travaux attendus

| Atelier | Travaux demandés |
|---|---|
| **1. Cadrage et socle de sécurité** | Définir le cadre de l'étude, recenser les valeurs métier et les biens supports, identifier les événements redoutés et leur gravité, évaluer la conformité au Guide d'hygiène ANSSI |
| **2. Sources de risque** | Identifier les attaquants possibles et leurs objectifs, évaluer et retenir les couples les plus pertinents |
| **3. Scénarios stratégiques** | Cartographier l'écosystème (criticité des parties prenantes), décrire les scénarios et chemins d'attaque, proposer des mesures sur l'écosystème |
| **4. Scénarios opérationnels** | Décrire les modes opératoires techniques et évaluer leur vraisemblance |
| **5. Traitement du risque** | Établir le registre des risques, définir la stratégie de traitement, évaluer les risques résiduels et construire le plan d'action |

## 6. Livrables

| Livrable | Description | Format |
|---|---|---|
| L1 – Étude EBIOS RM | Les 5 ateliers complets dans CISO Assistant | Outil + export Excel |
| L2 – Rapport d'analyse | Rapport complet généré par l'outil | PDF |
| L3 – Registre des risques | Risques avec niveaux initiaux et résiduels, matrices avant/après | Inclus dans L1 et L2 |
| L4 – Plan d'action | Mesures avec priorité, effort, échéance, coûts et jours-personne | Inclus dans L1 et L2 |
| L5 – Synthèse pour la direction | 2 pages maximum, compréhensibles par un non-spécialiste | Markdown / PDF |

## 7. Contraintes

- **Budget** : le plan d'action doit rester réaliste pour une PME. Les mesures gratuites ou peu coûteuses sont à privilégier.
- **Compétences internes** : l'entreprise n'a pas d'informaticien. Les mesures doivent pouvoir être mises en place avec le prestataire informatique.
- **Continuité** : l'analyse ne doit pas perturber l'activité des boutiques.
- **Confidentialité** : les résultats de l'analyse sont confidentiels et réservés au gérant.

## 8. Planning

| Étape | Dates |
|---|---|
| Lancement, installation de l'outil, atelier 1 | 14/12/2026 |
| Ateliers 2 et 3 | 15/12/2026 |
| Ateliers 4 et 5 | 16 et 17/12/2026 |
| Remise des livrables | **18/12/2026** |

## 9. Critères de validation

L'étude sera validée si :
- les 5 ateliers sont complets et cohérents entre eux ;
- chaque risque est relié à une source de risque, un scénario et un événement redouté ;
- chaque risque a une décision de traitement justifiée ;
- **aucun risque élevé ne subsiste** après traitement ;
- chaque mesure a une priorité, une échéance et un coût estimé ;
- la synthèse est lisible par le gérant sans connaissance technique.

## 10. Rôles

| Rôle | Personne | Responsabilités |
|---|---|---|
| Commanditaire et décideur | M. Durand, gérant | Fournit les informations, valide les risques résiduels et le plan d'action |
| Analyste GRC | [Prénom Nom] | Conduit l'analyse, rédige les livrables |
| Contributeur | Prestataire informatique | Renseigne sur l'architecture technique et les mesures en place |
