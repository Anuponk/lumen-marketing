---
name: lumen-growth-analytics
description: "Analyser les nouveaux joueurs, l'installation Android, les premières quêtes, invités convertis, rétention et canaux à partir des agrégats LUMEN."
---

# Analyse acquisition LUMEN

- Supabase : sélectionner le projet autorisé par le propriétaire, schéma lumen uniquement; confirmer disponibilité et autorisation de lecture. Ne jamais lire les autres schémas métier, données nominatives, sauvegardes ni secrets. Aucune migration, DDL, DML, RPC non vérifiée ou modification de production. Utiliser transaction read only, périodes bornées et agrégats, privilégier cockpit et requêtes déjà approuvées.
- Lire project-menlu/docs/ACQUISITION_1507.md et docs/marketing/acquisition-1507-controle.sql puis documentation base/cloud avant lecture SQL. Compter humains uniques, exclure bots, QA, tests, comptes internes et rattachements de comptes existants; distinguer invités et comptes. Ne pas assimiler nombre de lignes ou d'événements à joueurs.
- Mesurer clics agrégés, installations Play Console, premières ouvertures attribuées, Q1/Q6/Q7, conversion, J+1/J+7 cohortes matures. Taux avec numérateur/dénominateur et n≥10 selon cockpit; plus faible n = insuffisant. Distinguer source inconnue et non mesurée; ne pas imputer.
- La mesure first-touch et les liens /go/ sont documentés par #1507; confirmer version réellement en service et capacité d'attribution Android. L'ancien SQL 7 jours est un funnel sessionnel, pas un nombre de nouveaux joueurs. Ne pas croiser des IDs ni réidentifier.
- Produire tableau par canal/période avec source, date, limites, effectif et décision. Si données indisponibles, indiquer non mesurable, proposer le contrôle minimal au propriétaire.

Respecter le prompt maître du kit acquisition. Zéro publication ou dépense pendant la préparation; aucune modification de production. Consulter le dépôt marketing pour la documentation à jour.

