# Transmission à l'agent — textes validés, publication interdite

Validation explicite de Cédric reçue le 30 décembre 2026 : « Oui, je valide les textes. Transmets le kit à mon agent via une branche dédiée de lumen-marketing, sans publier. Prépare les captures après la livraison pour que je les valide. »

Cette consigne est l'état courant du kit. Les fichiers du dossier et l'archive conservent leur état historique de préparation du 30/12 : les mentions « brouillon », « à approuver » et « non envoyé » y décrivent l'étape précédente, désormais remplacée par cette validation et ce dépôt dans la branche dédiée. Les textes approuvés ne sont pas modifiés.

## Pour l'agent d'acquisition

Les textes DE/IT/PT-BR et les accroches sont validés. Tu peux les lire et préparer les visuels ; aucune soumission Google Play, publication, programmation sociale, annonce, email ou dépense n'est autorisée par cette transmission. Ne pas fusionner la branche ni modifier main, le produit ou le plan de Claude. La mise à disposition dans cette branche constitue le canal de transmission demandé ; aucun message direct séparé n'est envoyé.

Package : com.nopuna.lumen. Locales Play : de-DE, it-IT, pt-BR ; le catalogue interne pt est le portugais du Brésil, jamais pt-PT.

## Contenu immédiatement utilisable

- [listings.json](listings.json) : trois titres et descriptions ; les indicateurs internes draft/publication_authorized reflètent la préparation initiale. La présente validation autorise les textes, pas leur publication.
- [Champs allemands](de-DE), [italiens](it-IT) et [brésiliens](pt-BR) : UTF-8 à copier sans ajouter de retour à la ligne.
- [Accroches et textes alternatifs](accroches-captures.csv) : cinq sujets par langue ; trois sujets correspondent aux captures actuelles, deux sont des ajouts proposés.
- [Dossier préparé et approuvé](APPROBATION-FICHES.md), [sources](SOURCES-ET-CONTROLES.md), [brief initial](TRANSMISSION-AGENT-A-APPROUVER.md).
- L'archive ZIP est une copie exacte du kit initial validé. Les SHA-256 du manifeste historique permettent de vérifier les contenus décompressés.

## Captures à préparer après livraison

La livraison du jeu est prévue le 31/12/2026 à 05:05 Europe/Paris. Vérifier d'abord https://lumen.nopuna.fr/build-info.json : le SHA b1d63043ba3cab4749b166f7677310718e2e0f73, ou un descendant vérifié par GitHub, doit être servi. Le SHA observé pendant la préparation était affdbe57cc2fce9f233e3abd1d64fe72ff9f375a ; il ne valide pas les nouvelles langues. Si la livraison est retardée, différer les captures et le signaler, sans déployer.

Préparer au moins les trois sujets actuels dans chaque langue : grille avec Gardiens, Mon ciel, Défi du jour. Ajouter indices et duels seulement si leur fonctionnement et leur langue sont observés sur le client livré. Aucune future grille officielle ne doit être révélée. Ne jamais fabriquer une UI localisée ni retoucher ses textes pour simuler une fonction ou une traduction. Le Studio ancien FR/EN/ES n'est pas une preuve de l'interface DE/IT/PT-BR.

Privilégier des captures Android réelles. Si seul un navigateur est disponible, préparer des aperçus authentiques du jeu Web/TWA en viewport mobile, les nommer explicitement « aperçu navigateur mobile, contrôle Android restant », et ne pas les certifier comme captures Android. L'environnement de préparation du kit n'avait pas adb ; aucun appareil Android connecté n'a été vérifié.

Format cible : 1080×1920, PNG opaque ou JPEG, moins de 8 Mo, grille entièrement visible. Utiliser les accroches et textes alternatifs validés du CSV. Les accroches sont une surcouche éditoriale ; l'interface de jeu reste intacte. Aucune image générée pour remplacer la grille ou l'interface réelle. Conserver pour chaque capture : locale, sujet, URL/parcours, date Europe/Paris, SHA servi, support exact, dimensions et empreinte. Masquer ou éviter tout compte réel, identifiant, notification privée ou information de paiement ; utiliser une démonstration isolée si possible.

## Revue propriétaire obligatoire

Présenter les PNG et une planche comparative DE/IT/PT-BR à Cédric avec la provenance et les éventuels contrôles restants. Sauvegarder les nouveaux visuels dans ses fichiers privés pour la revue, pas dans la branche publique tant qu'ils ne sont pas validés. Les textes sont déjà validés ; les images et la soumission Google Play attendent un accord distinct. L'heure de livraison du jeu ne vaut jamais permission de soumettre les fiches.

Les courriels/push/Stripe/pages légales restent en anglais et certaines pages publiques en français. Les limites gratuites observées sont actives : 15 nouvelles tentatives et 5 rejeux par jour à partir de la quatrième constellation. Premium facultatif, achat unique sans abonnement ; ne pas inventer un prix local ou un nombre de grilles gratuites. Vérifier à nouveau l'offre en lecture avant toute future demande de publication.
