# Le coût de l'informatique des communes : mutualiser ou non ?

Étude de cas réalisée pendant mon stage Data Analyst & IA (été 2026) chez un opérateur public de services numériques. Les collectivités sont anonymisées et les chiffres sont arrondis.

## 🎯 La question
Une commune dépense-t-elle moins pour son informatique quand elle la partage avec d'autres, plutôt qu'en achetant seule ?

## 🗂️ Les données
- Comptes administratifs, budgets et marchés publics de collectivités (données publiques)
- Offres de 6 éditeurs de logiciels
- Vérification des sources par recoupement (OSINT)

## 🔧 Ce que j'ai fait
1. **Contrôle qualité** : correction des erreurs de classement, détection des doublons et des valeurs aberrantes
2. **Structuration** : une base de référence des coûts en 8 familles (licences, infrastructures, support, masse salariale…)
3. **Comparaison** : coûts ramenés au nombre d'habitants (€/habitant) pour comparer des communes de tailles différentes
4. **Restitution** : un tableau de bord de 12 visualisations

## 📊 Résultats
- Le modèle mutualisé revient **environ 35 % moins cher** qu'un achat isolé (en €/habitant)
- **3 familles de coûts sur 8** ne sont couvertes par aucune offre d'éditeur : des angles morts à anticiper dans un budget
- L'analyse a servi de base à un outil d'IA d'analyse des coûts destiné aux collectivités

![Comparaison des coûts par habitant](capture-1.png)
![Les 8 familles de coûts](capture-2.png)

## 🛠️ Outils
Excel (nettoyage, tableaux croisés) · Power BI (Power Query, DAX)

## ⚠️ Limites
- Petit échantillon de collectivités : les résultats montrent une tendance, pas une règle générale
- Les données publiques ne détaillent pas toujours les dépenses informatiques, d'où des arbitrages de classement

## 📄 Pour aller plus loin
[Voir l'étude de cas complète (PDF)](Etude-de-cas.pdf)
