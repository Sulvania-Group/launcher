# Sulvania Launcher

L’espace joueur de Sulvania pour Windows x64. La 0.0.4 relie le launcher aux comptes Azuriom du site officiel.

[Installer Sulvania Launcher](https://github.com/Sulvania-Group/launcher/releases/latest/download/Sulvania-Setup.exe) · [Édition portable](https://github.com/Sulvania-Group/launcher/releases/latest/download/Sulvania-Launcher.exe) · [Toutes les versions](https://github.com/Sulvania-Group/launcher/releases)

![Accueil](media/accueil.png)

## Ton compte Sulvania dans le launcher

Ouvre **Connexion** et utilise le pseudo ou l’adresse e-mail et le mot de passe de ton [compte Sulvania](https://185.248.33.240:8091/). Si ton compte utilise la double authentification, le launcher te demande le code à l’étape suivante. [Créer un compte](https://185.248.33.240:8091/user/register) et [Mot de passe oublié](https://185.248.33.240:8091/user/password/reset) ouvrent les pages du site dans ton navigateur. Termine la démarche sur le site puis reviens dans le launcher.

Le menu affiche le pseudo renvoyé par le site. **Profil** indique ton rôle et **Paramètres** permet de choisir le visage d’un skin PNG sur ce PC. **Déconnexion** ferme la session locale et demande sa révocation à Azuriom. La session reste en mémoire pendant l’utilisation du launcher. Les anciens comptes de test et leurs mots de passe restent sur le PC, sans migration ni envoi au site. Aucun compte de test ne donne accès à la 0.0.4.

Le bouton **Jouer** demande la connexion ou revérifie la session auprès du site. Le client Minecraft officiel reste en préparation. Aucun exécutable de jeu externe ne peut être lancé.

## Mettre à jour sur Windows x64

Depuis **0.0.3 révision 2**, ferme et rouvre le launcher pour déclencher la mise à jour automatique. Depuis les versions précédentes, utilise le nouveau setup ou remplace le portable manuellement. En cas d’échec réseau, réessaie ou télécharge la mise à jour depuis cette release.

Les deux exécutables sont accompagnés du manifeste signé `update.txt` et des empreintes `SHA256SUMS.txt`. Les fichiers Windows restent sans signature Authenticode et peuvent afficher un avertissement d’éditeur inconnu.

[Connexion](media/connexion.png) · [Double authentification](media/double-authentification.png) · [Menu connecté](media/compte.png). Les captures de démonstration utilisent un profil fictif.

## Confidentialité et dépannage

- Saisis tes identifiants uniquement dans la version officielle ou sur le site Sulvania. L’application transmet la connexion en HTTPS à `https://185.248.33.240:8091`. Elle ne sauvegarde aucun mot de passe ni jeton sur disque. Fermer le launcher termine la session locale. La révocation distante à la fermeture dépend du réseau. Pour vérifier le résultat, utilise **Déconnexion**.
- Le profil affiche le pseudo et le rôle Azuriom. Le visage personnalisé est conservé dans `%APPDATA%\Sulvania Desktop\azuriom-faces` par identifiant de compte. Le skin du site n’est pas synchronisé. Les données des anciens tests restent dans `test-accounts` et peuvent être supprimées après fermeture du launcher si tu souhaites les effacer.
- En cas d’erreur HTTPS, vérifie que [le site](https://185.248.33.240:8091/) est accessible sans avertissement. Pour un code expiré, attends le prochain code. Pour un problème de compte, essaie la [connexion sur le site](https://185.248.33.240:8091/user/login). Ne communique jamais de mot de passe, de code ou de jeton dans un ticket.
- L’assistant de mise à jour utilise .NET Framework 4.8. Le portable doit être placé dans un dossier accessible en écriture. Pour un contrôle manuel, compare le résultat de `Get-FileHash .\Sulvania-Setup.exe -Algorithm SHA256` au fichier `SHA256SUMS.txt` de la même release.

[Notes 0.0.4](versions/0.0.4.md) · [0.0.3 révision 2](versions/0.0.3-r2.md) · [Historique](https://github.com/Sulvania-Group/launcher/releases) · [Signaler un problème](https://github.com/Sulvania-Group/launcher/issues)
