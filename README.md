# Sulvania Launcher

L’espace joueur de Sulvania pour Windows x64. La version 0.0.3 permet de tester les comptes locaux et les mises à jour du launcher en attendant le client Minecraft officiel.

[Installer Sulvania Launcher](https://github.com/Sulvania-Group/launcher/releases/latest/download/Sulvania-Setup.exe) · [Télécharger le portable](https://github.com/Sulvania-Group/launcher/releases/latest/download/Sulvania-Launcher.exe) · [Toutes les versions](https://github.com/Sulvania-Group/launcher/releases)

![Accueil](media/accueil.png)

## Révision 2 de la version 0.0.3

Cette révision corrige la connexion HTTPS de l’assistant Windows à GitHub. La fenêtre du launcher affiche toujours 0.0.3. Si tu utilisais la 0.0.1, la 0.0.2 ou la première compilation 0.0.3, installe cette révision manuellement pour recevoir les prochaines versions automatiques. Ferme l’application et lance le nouveau setup ou remplace ton portable. Les comptes de test de la 0.0.3 sont conservés.


## Ton espace joueur

**Connexion** ouvre la fenêtre d’identification et de création d’un compte de test propre à ce PC. Choisis un pseudo et un mot de passe réservé au test. Le menu connecté affiche le visage du skin, le pseudo et les actions **Profil**, **Paramètres** et **Déconnexion**. Importe un skin PNG de 64 × 64 ou 64 × 32 pixels dans les paramètres pour personnaliser le visage.

Le bouton **Jouer** demande la connexion. Une fois connecté, il indique que le client Minecraft de Sulvania est en préparation. La 0.0.3 ne lance aucun jeu et ignore le chemin enregistré dans les versions précédentes. Les comptes locaux sont indépendants d’Azuriom, sans synchronisation ni récupération de mot de passe. La session se termine quand le launcher se ferme.

## Mise à jour du launcher pour Windows x64

Depuis 0.0.1 ou 0.0.2, ferme le launcher et exécute **Sulvania-Setup.exe** ou remplace ton portable par **Sulvania-Launcher.exe**. Ce passage à la 0.0.3 est manuel.

À partir de 0.0.3, le launcher vérifie au démarrage la dernière version stable publiée ici. Si elle est plus récente et possède un manifeste signé valide, une petite fenêtre prend le relais, télécharge la bonne édition, contrôle le fichier, applique la mise à jour et redémarre le launcher. Le dossier du portable doit être accessible en écriture. L’assistant utilise .NET Framework 4.8 sur Windows. La vérification peut prendre quelques secondes. Hors ligne, le launcher reste accessible. Le résultat figure dans **Nouveautés**.

`update.txt` sert à la vérification automatique (signature RSA et empreintes SHA-256). `SHA256SUMS.txt` permet le contrôle manuel. Les exécutables restent sans signature Authenticode et Windows peut avertir que l’éditeur est inconnu.

[Voir la fenêtre de connexion](media/connexion.png) · [Voir le menu connecté](media/compte.png)

## Données et dépannage

Les comptes de test sont stockés dans `%APPDATA%\Sulvania Desktop\test-accounts` avec un dérivé salé du mot de passe et le visage du skin. Utilise un mot de passe unique. Ne saisis jamais tes identifiants Azuriom ou Microsoft ici. Les éditions installée et portable partagent ce dossier. Après fermeture, supprimer ce dossier efface tous les comptes de test de ce profil Windows. La désinstallation conserve les données.

Si un téléchargement échoue, rouvre le launcher depuis l’assistant ou installe la dernière édition manuellement. Si le setup a été interrompu, utilise le setup officiel pour réparer l’installation. Pour contrôler le fichier, compare le résultat de `Get-FileHash .\Sulvania-Setup.exe -Algorithm SHA256` avec `SHA256SUMS.txt` de la même release. En cas de différence, supprime le téléchargement. Les dossiers temporaires `update-*` du profil peuvent être supprimés lorsque le launcher et l’assistant sont fermés.

[Notes 0.0.3](versions/0.0.3.md) · [0.0.2](versions/0.0.2.md) · [0.0.1](versions/0.0.1.md) · [Signaler un problème](https://github.com/Sulvania-Group/launcher/issues)

Le dépôt public contient le guide et les publications. Le code est maintenu dans le dépôt privé de l’organisation.
