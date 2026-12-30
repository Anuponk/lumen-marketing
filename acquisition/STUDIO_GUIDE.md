# LUMEN Studio : deux outils complémentaires

## Aperçu web
https://lumen.nopuna.fr/studio/?date=2026-12-30&lang=fr (ou en/es). Chargement vérifié sans connexion. Date AAAA-MM-JJ, écran Jeu, Mon ciel, Victoire et inscription; format Mobile, Paysage, Ordinateur. Résultats fictifs sur une grille d'initiation réelle; stockage isolé, sans client Supabase selon la doc native. Pas de bouton export vidéo constaté. Le Studio ne représente pas le défi officiel du jour; ne pas présenter la date sélectionnée comme preuve d'un score, d'une partie classée ou d'une grille future.

## Studio vidéo local
Sources : [README](https://github.com/Anuponk/lumen-marketing/blob/main/README.md), [source.json](https://github.com/Anuponk/lumen-marketing/blob/main/studio/source.json), [video.mjs](https://github.com/Anuponk/lumen-marketing/blob/main/studio/video.mjs). Version épinglée observée : 1.11.1+811, SHA 63afd2c6b445ab4d5918636c2cf6665b423cc6c8. Vérifier la source à chaque usage; ne pas modifier la référence dans ce kit.

Pré-requis : Git, Node ≥22, npm, Chrome/Chromium, FFmpeg libx264, FFprobe, Playwright Core verrouillé par npm ci. Travailler en clones neufs, jamais dans le checkout de Claude.

```sh
git clone https://github.com/Anuponk/lumen-marketing.git
git clone https://github.com/Anuponk/project-menlu.git lumen-video-game-reference
git -C lumen-video-game-reference checkout --detach 63afd2c6b445ab4d5918636c2cf6665b423cc6c8
cd lumen-marketing
npm ci
npm run video:generate -- --help
npm run video:generate -- --lang fr --scenario last-guardian --duration 24 --game ../lumen-video-game-reference --output output/demo-fr.mp4
```

Paramètres : --lang fr/en/es; --scenario gameplay/last-guardian; --duration 20..25 secondes entières; --speed 0.7..1.25; --quest ID/numéro, --constellation, --difficulty, --size; --copy JSON (hook, constellations, free, play, url); --no-finger, --keep-capture; --date YYYY-MM-DD, --seasonal-preview; --game et --sha (SHA complet pour autre version); --chrome, --ffmpeg, --ffprobe. --music seulement piste locale autorisée, sinon laisser silencieux. Le script capture vrais appuis en Chromium local, compare solution catalogue/solveur, bloque requêtes externes, produit MP4 et JSON de preuve et vérifie avec FFprobe. Avant partage, vérifier 1080x1920, H.264, durée, contraste, texte mobile, droits, écran réel et absence de données privées. Les variables CHROME_PATH, FFMPEG, FFPROBE sont également admises.

## Défis quotidiens
Lire [événements natifs](https://github.com/Anuponk/project-menlu/blob/main/docs/marketing/EVENEMENTS_SAISONNIERS.md) et [acquisition organique](https://github.com/Anuponk/project-menlu/blob/main/docs/marketing/ACQUISITION_ORGANIQUE.md). Exemple d'export préparatoire (n'envoie rien) :
```sh
node studio/export-posts.mjs --game ../lumen-video-game-reference --sha 63afd2c6b445ab4d5918636c2cf6665b423cc6c8 --from 2027-01-01 --to 2027-01-31 --output output/janvier.csv
```
Le catalogue événementiel natif et la vraie grille font autorité. Les JPEG officiels issus du calendrier privé sont à obtenir du propriétaire après validation, pas à publier par anticipation. La doc saisonnière native plus restrictive indique que les CSV peuvent avoir Picture Url 1 vide : joindre le JPEG daté approuvé manuellement. Ne pas activer un calendrier ni exécuter de SQL. Ne pas réimporter un lot existant. Les liens publics datés /d/AAAA-MM-JJ/ restent le contrat pour le défi. Les autres campagnes utilisent /go/ avec attribution.

Rendu non exécuté durant l'audit; la documentation est vérifiée dans les sources, pas un certificat de recette du rendu.
