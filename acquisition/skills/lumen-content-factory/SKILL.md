---
name: lumen-content-factory
description: "Produire des captures, vidéos verticales, tutoriels, aperçus saisonniers et exports de campagnes à partir du véritable moteur LUMEN; utiliser pour tout contenu marketing visuel."
---

# Studio de contenu LUMEN

- Lire le README de https://github.com/Anuponk/lumen-marketing et studio/source.json. Le Studio web https://lumen.nopuna.fr/studio/?date=2026-12-30&lang=fr affiche uniquement une démonstration isolée ; date, langue FR/EN/ES, Jeu/Mon ciel/Victoire et inscription, format mobile/paysage/ordinateur. Pas de connexion ou export MP4 intégré constaté.
- Utiliser le Studio vidéo en CLI dans deux clones jetables propres; épingler le jeu au SHA de source.json (ou --game et --sha exact documenté), Node >=22, Chromium, FFmpeg/FFprobe, npm ci. Depuis marketing : npm run video:generate -- --lang fr --scenario last-guardian --duration 24 --game ../lumen-video-game-reference --output output/demo-fr.mp4. Consulter --help. Pour habillage : --seasonal-preview --date AAAA-MM-JJ. Ne pas modifier le clone du jeu.
- Utiliser la vraie grille, les vrais gestes, la vraie célébration. Ne pas afficher compte, solutions des défis officiels à venir, QA ni données privées. Les langues vidéo admises sont FR/EN/ES ; localiser la légende séparément en DE/PT sans feindre une interface traduite.
- Exporter MP4 + rapport JSON; vérifier 1080x1920, H.264, durée 20–25 s, lisibilité, CTA, preuve de capture et droits. Par défaut sans musique; n'utiliser qu'une piste autorisée.
- Pour le défi officiel, utiliser uniquement les visuels datés approuvés et le générateur natif documenté. Ne jamais activer le calendrier privé, publier une grille future ou diffuser automatiquement.
- Livrer fichier, SHA, scénario, langue, droits et état de validation. Toute diffusion nécessite autorisation conforme au workflow propriétaire.

Respecter le prompt maître du kit acquisition. Zéro publication ou dépense pendant la préparation; aucune modification de production. Consulter le dépôt marketing pour la documentation à jour.

