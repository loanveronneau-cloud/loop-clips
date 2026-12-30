# LOOP CLIPS

App Windows gratuite qui transforme un lien vidéo en rush prêt à monter dans Premiere Pro.

Colle un lien YouTube, Instagram, TikTok, X ou Twitch, choisis la qualité, le format et, si besoin, le passage à garder. L'app sort un fichier ProRes, DNxHR, H.264 ou WAV.

- Sans pub, sans compte, sans collecte de données : tout se passe sur ton ordinateur.
- Uniquement les vidéos publiques : ni privées, ni payantes, ni protégées.
- N'utilise que des vidéos que tu as le droit d'utiliser.

## Télécharger

**[Dernière version](https://github.com/loanveronneau-cloud/loop-clips/releases/latest)** : prends le fichier qui finit par `setup.exe`. Il faut Windows 10 ou 11 (64 bits).

Windows peut afficher « Windows a protégé votre ordinateur », car l'installeur n'a pas de certificat payant. Clique sur **Informations complémentaires**, puis **Exécuter quand même**. Pour vérifier le fichier, compare son empreinte à celle affichée avec la version :

```
Get-FileHash "LOOP-CLIPS_<version>_x64-setup.exe"
```

Au premier lancement, l'app propose de télécharger trois outils gratuits (yt-dlp, Deno et ffmpeg) depuis leurs sources officielles, environ 190 Mo.

## Mises à jour

L'app annonce elle-même les nouvelles versions. Un clic les installe, rien ne s'installe sans ce clic.
