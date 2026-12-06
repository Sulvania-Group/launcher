# Sulvania Launcher

Retrouve ton client de jeu Windows depuis un accueil aux couleurs de Sulvania. Choisis son exécutable une fois, puis clique sur **Jouer** à chaque session.

![Accueil de Sulvania Launcher 0.0.2](media/accueil.png)

## Télécharger pour Windows x64

[Installer avec Sulvania-Setup.exe](https://github.com/Sulvania-Group/launcher/releases/latest/download/Sulvania-Setup.exe) · [Télécharger l’édition portable](https://github.com/Sulvania-Group/launcher/releases/latest/download/Sulvania-Launcher.exe) · [Parcourir les versions](https://github.com/Sulvania-Group/launcher/releases)

## Utiliser Sulvania Launcher 0.0.2

Sulvania Launcher 0.0.2 propose un profil local, le démarrage d’un client Windows choisi sur ton PC, un guide et les notes de version. Le client de jeu doit déjà être installé et disposer d’un fichier `.exe` lançable directement. Le jeu et l’authentification restent à la charge de ce client.

| Fichier | Usage |
| --- | --- |
| `Sulvania-Setup.exe` | Installe le launcher pour ton compte Windows. |
| `Sulvania-Launcher.exe` | Ouvre le launcher sans installation. |
| `SHA256SUMS.txt` | Contient les empreintes SHA-256 des deux exécutables. |

Après ouverture, clique sur **Profil local**, puis **Choisir un .exe**. Sélectionne un client de confiance, ferme la fiche et clique sur **Jouer**. Les deux éditions partagent le réglage dans `%APPDATA%\Sulvania Desktop`. Cette version utilise des mises à jour manuelles. Les exécutables sont distribués sans signature Authenticode. Windows peut afficher un avertissement d’éditeur inconnu.

[Nouveautés et mise à jour depuis la 0.0.1](versions/0.0.2.md) · [Première édition](versions/0.0.1.md)

## Vérifier le téléchargement

Depuis PowerShell, dans le dossier de téléchargement, exécute `Get-FileHash .\Sulvania-Setup.exe -Algorithm SHA256` ou la même commande pour `Sulvania-Launcher.exe`. Compare le résultat au fichier `SHA256SUMS.txt` de **la même version**. En cas de différence, n’ouvre pas le fichier. Télécharge les exécutables depuis les publications de cette organisation.

## Utilisation et dépannage

- Si le client a été déplacé, sélectionne son nouvel emplacement dans **Profil local**. **Oublier** retire le chemin enregistré sans toucher au jeu.
- Si le jeu ne démarre pas, essaie d’ouvrir directement son fichier dans l’Explorateur Windows. La 0.0.2 démarre l’application sans arguments et ne prend pas en charge les fichiers JAR.
- Pour mettre à jour, ferme le launcher et utilise le nouveau setup ou remplace l’exécutable portable. Pour désinstaller, passe par les applications Windows ou supprime le fichier portable. Le profil est conservé. Pour le retirer entièrement, ferme l’application et supprime son dossier `%APPDATA%\Sulvania Desktop`.
- [Signaler un problème](https://github.com/Sulvania-Group/launcher/issues) en précisant la version et l’édition utilisées. Masque tes chemins personnels sur les captures.

Ce dépôt contient la documentation et les distributions publiques. Les archives « Source code » créées par GitHub correspondent à cette documentation. Le développement se fait dans un dépôt privé.

L’application installée apparaît sous le nom **Sulvania Launcher Desktop** dans Windows et ses raccourcis. La fenêtre porte le titre **Sulvania Launcher**.
