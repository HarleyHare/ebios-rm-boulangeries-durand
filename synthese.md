# Synthèse – Analyse de risques cyber des Boulangeries Durand

**Méthode** : EBIOS Risk Manager (ANSSI) · **Outil** : CISO Assistant · **Date** : décembre 2026 · **Version** : 1.0
*Cas d'étude fictif réalisé dans un cadre de formation.*

---

## 1. Contexte et objectif

Les Boulangeries Durand exploitent 5 boutiques, un atelier de production central et un site de vente en ligne. Leur SI repose sur Microsoft 365, des caisses en boutique, un serveur et un site e-commerce chez un hébergeur. Il est administré à distance par un prestataire informatique.

L'objectif de l'étude est d'identifier les risques cyber qui pourraient arrêter l'activité ou causer une perte financière, puis de proposer à la direction un plan d'action priorisé et chiffré.

**Périmètre** : vente en ligne, production, vente en boutique, paie et ressources humaines, données clients.

## 2. Ce qui doit être protégé

**Valeurs métier** : commandes en ligne, production des gâteaux et viennoiseries, vente en boutique, paie et RH, données clients.

**Événements les plus graves** :
- arrêt de la production et des ventes, par exemple après un chiffrement des données (gravité critique) ;
- fraude au virement, une perte financière directe et souvent irrécupérable.

## 3. État des lieux de la sécurité

Un audit fondé sur le Guide d'hygiène informatique de l'ANSSI montre **5 écarts importants** :

| Écart constaté | Conséquence possible |
|---|---|
| Aucune sensibilisation des salariés au phishing | Porte d'entrée principale des rançongiciels et des fraudes |
| Aucune clause de sécurité dans le contrat du prestataire | Aucune garantie sur la sécurité de l'accès qui administre tout le SI |
| Comptes partagés sur les caisses | Impossible de savoir qui a fait quoi |
| Pas de MFA sur Microsoft 365 | Un mot de passe volé suffit pour prendre le contrôle de la messagerie |
| Sauvegardes non testées et non déconnectées | Risque de tout perdre en cas de rançongiciel |

Points positifs : un antivirus est déployé sur tous les postes, et le prestataire gère les mises à jour Windows.

## 4. Les menaces retenues

| Qui ? | Pour obtenir quoi ? | Pertinence |
|---|---|---|
| Cybercriminels | Obtenir une rançon en bloquant l'activité | Retenue |
| Fraudeurs | Détourner de l'argent (faux RIB, faux fournisseur) | Retenue |
| Attaquants opportunistes | Voler et revendre les données clients | Retenue |
| Concurrent | Nuire à l'image de l'entreprise | Non retenue (peu probable) |

**Le maillon le plus exposé de l'écosystème est le prestataire informatique** (criticité 4 sur 4) : il a un accès complet et permanent au SI, et l'entreprise n'a aucun contrôle sur sa sécurité.

## 5. Les risques identifiés

| Risque | Niveau avant | Niveau après |
|---|---|---|
| R.01 – Rançongiciel via le prestataire informatique | Élevé | Moyen |
| R.02 – Rançongiciel par phishing direct | Élevé | Moyen |
| R.03 – Fraude au faux RIB via le cabinet comptable | Moyen | Faible |
| R.04 – Fraude au faux RIB par usurpation d'un fournisseur | Élevé | Faible |
| R.05 – Vol de la base clients via le site e-commerce | Moyen | Moyen (accepté) |
| R.06 – Atteinte aux données de paie | Faible | Faible (accepté) |

## 6. Plan d'action recommandé

| Priorité | Mesure | Échéance | Mise en œuvre | Par an |
|---|---|---|---|---|
| P1 | Double validation des changements de RIB par rappel téléphonique | 15/01/2027 | 0 € | 0 € |
| P1 | MFA sur Microsoft 365 | 31/01/2027 | 0 € | 0 € |
| P1 | Sauvegardes hors ligne et tests de restauration trimestriels | 31/01/2027 | 1 000 € | 500 € |
| P2 | MFA et journalisation sur l'outil d'accès à distance | 31/01/2027 | 300 € | 200 € |
| P2 | Sensibilisation des salariés au phishing | 28/02/2027 | 500 € | 1 500 € |
| P2 | Clause de sécurité et droit d'audit dans le contrat d'infogérance | 31/03/2027 | 0 € | 0 € |
| | **Total** | | **≈ 1 800 €** | **≈ 2 200 €** |

Charge interne estimée : 7,5 jours-personne pour la mise en place, puis 6 jours-personne par an.

**3 mesures sur 6 ne coûtent rien** : ce sont des changements de paramétrage ou de procédure, à faire en premier.

## 7. Risques acceptés

- **R.05 (données clients)** : le site est chez un hébergeur mature en sécurité. Le risque est jugé acceptable et sera revu chaque année.
- **R.06 (paie)** : la paie est externalisée et peu exposée. Le risque est faible et sera revu chaque année.

Ces deux acceptations doivent être validées par le gérant.

## 8. Conclusion

Avec environ **1 800 € d'investissement** et un peu moins de deux semaines de travail réparties sur trois mois, l'entreprise ne garde **plus aucun risque élevé**. Les risques restants sont moyens ou faibles, et ils sont connus, suivis et acceptés.

**Décisions attendues de la direction** :
1. valider le plan d'action et son budget ;
2. valider l'acceptation des risques R.05 et R.06 ;
3. demander au prestataire informatique un avenant de sécurité à son contrat.

**Suivi** : revue du plan d'action chaque trimestre et nouvelle analyse de risques dans un an.
