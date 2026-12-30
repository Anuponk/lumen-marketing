# Sources et vérifications — 30 décembre 2026

Ces observations sont datées du 30/12/2026, fuseau Europe/Paris. Les textes sont proposés pour APRÈS la mise en ligne des langues, attendue le 31/12/2026 à 05:05 Europe/Paris (04:05 UTC). Ce créneau concerne le jeu Web/TWA. Il ne garantit pas la validation ni l'affichage des fiches par Google Play.

| Point | Constat et portée de la preuve |
|---|---|
| Livraison des langues | [Ticket #1571](https://github.com/Anuponk/project-menlu/issues/1571), [commentaire de livraison](https://github.com/Anuponk/project-menlu/issues/1571#issuecomment-8219873623), [PR #1572](https://github.com/Anuponk/project-menlu/pull/1572) fusionnée le 30/12 à 12:47:36 Paris, SHA b1d63043ba3cab4749b166f7677310718e2e0f73. Fusion constatée ; déploiement futur non certifié. |
| Jeu actuellement servi | [build-info.json](https://lumen.nopuna.fr/build-info.json) lu dans le navigateur : 1.11.1+1107, SHA affdbe57cc2fce9f233e3abd1d64fe72ff9f375a. La comparaison GitHub confirme que b1d63043 vient 2 commits après cette version. |
| Périmètre linguistique | [LANGUAGES_1530.md](https://github.com/Anuponk/project-menlu/blob/main/docs/LANGUAGES_1530.md), blob 81cd0699e8f02ff0c90efeb57e890de1272a2007 : interface DE/IT/PT-BR ; récits et noms de constellations anglais, certains chapitres anglais, courriels/push/Stripe/pages légales anglais ; pages publiques partiellement françaises. Premier usage d'une nouvelle langue hors ligne : repli anglais. Aucune relecture native attestée. |
| Pays de production | Lecture directe de Play Console → Production → Pays/Régions : Allemagne, Italie et Brésil « Ciblé » ; 178 pays/régions au total. Les fiches publiques chargent aussi sous gl=DE/IT/BR. Cela prouve le ciblage pays, pas l'éligibilité de chaque appareil, compte ou profil enfant. Aucun pays supplémentaire n'a été activé. |
| Langues de fiche | Lecture directe de Play Console → fiche par défaut → sélecteur de langue : fr-FR, en-US, es-ES uniquement. DE/IT/PT-BR sont donc à ajouter. Les traductions publiques observées ne prouvent pas l'existence de fiches éditoriales dédiées. |
| Fiche actuelle | Titre « LUMEN – Puzzle de logique » inchangé dans les 3 pays ; courte description auto-traduite terminée par « Kopieren » / « Copia » / « Copiar ». Ancienne promesse « première aventure et ses 100 quêtes ». Trois captures françaises 1080×1920 importées le 20/12 : Place les gardiens, Révèle les constellations, Un défi chaque jour. |
| Règles et fonctions | Fiche publique, [page découverte servie](https://lumen.nopuna.fr/decouvrir.html), documentation du produit : un Gardien par ligne, colonne et territoire, aucun contact même diagonal ; indices, badges, progression, défi quotidien, classements, duels. Les nouvelles langues demandent encore une recette du client livré. |
| Offre active | Lecture SQL en transaction READ ONLY, bornée aux réglages commerciaux Lumen : premium_enabled, shop_premium, premium_stats, premium_archives, premium_circles et quotas_enabled = true. Produit actif unique observé : lumen-premium, prix catalogue de base 499 centimes EUR. Aucun achat ni changement de réglage. |
| Limites réelles | Lecture READ ONLY : quota_new_daily=15, quota_replay_daily=5, quota_threshold_constellation=4. Ces valeurs sont actives. Les textes de préparation ne doivent pas reprendre l'ancien état « tout désactivé » de [PREMIUM_1030.md](https://github.com/Anuponk/project-menlu/blob/main/docs/PREMIUM_1030.md). Les [commentaires #1030](https://github.com/Anuponk/project-menlu/issues/1030) décrivent l'activation du 27/11. |
| Conditions | [Conditions de vente](https://github.com/Anuponk/project-menlu/blob/main/terms-of-sale.html), [socle commercial](https://github.com/Anuponk/project-menlu/blob/main/docs/PREMIUM_1030.md) et réglages actuels rapprochés : sans publicité, achat unique facultatif, sans abonnement ; maîtrise gratuite, compte pour achat, restauration avec compte d'origine. Cooldown commun de 15 minutes conservé. Pas de conseil juridique ni de nouvelle traduction des CGV. |
| Prix locaux | Fiches publiques : fourchette historique de tous achats 1,19–5,99 € en DE/IT, R$ 6,49–31,99 au Brésil. Ces fourchettes ne permettent PAS d'identifier le prix du seul Premium actif. 4,99 € est le prix catalogue de base Lumen, pas un tarif Google Play local certifié. Aucun prix numérique ajouté aux fiches ; prix final à lire dans Play avant confirmation. |

## Sources ASO officielles

- [Champs Play : 30 / 80 / 4 000 caractères](https://support.google.com/googleplay/android-developer/answer/9859152).
- [Consignes visuels et descriptions](https://support.google.com/googleplay/android-developer/answer/9866151) : accroches pertinentes, interfaces réelles, pas de prix ni de classement promotionnel, descriptions alternatives courtes.
- [Règlement métadonnées](https://support.google.com/googleplay/android-developer/answer/9898842) : promesses fidèles, pas d'accumulation de mots-clés ou de faux témoignages.

## Repérage lexical local

Sources primaires de fiches du même genre, consultées le 30/12/2026 (l'index peut être ancien). Elles servent à confirmer les mots employés, pas à affirmer des volumes de recherche, tendances en hausse ou positions ASO.

| Marché | Source | Observation utilisée |
|---|---|---|
| DE | [Star Battle, Eldstorm](https://play.google.com/store/apps/details?hl=de&id=com.eldstorm.starbattle) | Usage naturel de Logikrätsel, Gitter, logique et règles ; Lumen se distingue par le ciel et les constellations. |
| IT | [Battaglia Stellare, brennerd](https://play.google.com/store/apps/details?hl=it&id=com.brennerd.grid_puzzle.star_battle) | Puzzle di logica, rompicapo, griglia, enigmi. |
| BR | [Hoshi](https://play.google.com/store/apps/details?hl=pt_BR&id=com.iwp.hoshi), [Star Battle, brennerd](https://play.google.com/store/apps/details?hl=pt&id=com.brennerd.grid_puzzle.star_battle) | Jogo de lógica, quebra-cabeça, desafios diários. Employer você, tela et ranking ; conserver tabuleiro et emblema du glossaire Lumen. |

La sélection des mots et l'effet attendu sur la conversion sont des hypothèses éditoriales. Aucun volume de recherche ni gain de classement n'est inventé. Aucune marque concurrente n'est insérée dans les textes proposés.
