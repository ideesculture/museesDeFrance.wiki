## Important

Lien de téléchargement direct du profil :

🆕 15/09/2025 : [profil_joconde_v3.xml](https://raw.githubusercontent.com/ideesculture/museesDeFrance/refs/heads/master/assets/profile/profil_joconde_v3.xml)

Attention, selon votre installation, il est possible que vous ayez un message d'erreur de validation. Dans ce cas, vous pourrez avoir besoin de remplacer le fichier [profile.xsd](https://raw.githubusercontent.com/ideesculture/museesDeFrance/refs/heads/master/assets/profile/profile.xsd) dans le même répertoire.

Le répertoire contenant les versions du profil :

https://github.com/ideesculture/museesDeFrance/tree/master/assets/profile

Ce profil contient à la fois les structures EAD/ISAD-G ; Joconde ; et une structure Livre/Périodiques simple. Vous devrez toutefois utiliser le plugin pour charger les thésaurus des Musées de France.

## A propos

Le profil Joconde vous permet d'installer la structure requise pour l'inventaire et la gestion documentaire des collections des Musées de France.

CollectiveAccess grâce à ce module développé par idéesculture, a pu être validé par le Service des Musées de France, Ministère de la Culture en janvier 2014.

## Si vous n'avez pas encore installé CollectiveAccess et pas de base

Recopier le fichier du plugin suivant : museesDeFrance/assets/profile/joconde-sans-thesaurus.xml dans providence/install/profiles/xml

Lancez ensuite l'installation de CollectiveAccess via http://votre_serveur/providence/install, vous verrez Joconde dans la liste des profils disponibles.

## Si vous avez installé CollectiveAccess avec un autre profil, par exemple celui par défaut, et que vous voulez l'écraser avec la structure de données Joconde

Situation de départ :
- XAMP/MAMP/autre installation Apache+PHP+MySQL
- CollectiveAccess accessible dans http://localhost/providence
- Dans Nouveau > Objets, vous ne voyez pas "Objets affectés" parmi les types d'objet

Avant tout, assurez vous d'avoir copié le profil (ici : https://raw.githubusercontent.com/ideesculture/museesDeFrance/refs/heads/master/assets/profile/profil_joconde_v3.xml) dans install/profiles/xml, sous le nom profil_joconde_v3.xml

Dans le fichier setup.php, à la racine, vous avez un paramètre __CA_ALLOW_INSTALLER_TO_OVERWRITE_EXISTING_INSTALLS__ remplacez la valeur false par true

Dans votre navigateur, allez sur l'adresse d'installation, probablement quelque chose comme http://localhost/providence/install/ et refaites l'installation de la base en ayant choisi "Joconde" dans la liste déroulante.

## Si vous avez déjà une base CollectiveAccess ou que vous utilisez un package Quickstart

Installez le plugin dans CollectiveAccess, connectez vous dans Providence et dans le menu Procédures réglementaires, choisissez Installation du profil.

### Message d'erreur

Si vous voyez **Attention, votre setup.php ne permet pas d'écraser la base existante.**
Vous devez modifier le fichier setup.php situé à la racine de l'installation de Providence.

A l'aide d'un éditeur de texte, cherchez la ligne __CA_ALLOW_INSTALLER_TO_OVERWRITE_EXISTING_INSTALLS__ et passez la valeur à true

Une fois ceci fait, vous pourrez relancer l'installation de la base de données, voir plus haut.

## Installer en ligne de commande

Se placer en ligne de commandes dans le répertoire racine de Providence, recopier le profil dans install/profiles/xml puis : 
````
./bin/caUtils install -n joconde -p /chemin/vers/le/profil -e contact@ideesculture.com --overwrite
````