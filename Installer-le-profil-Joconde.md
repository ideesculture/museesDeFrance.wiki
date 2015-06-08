## Important

![new](http://www.ddindia.gov.in/Technical/PublishingImages/gif_new.gif) A partir de juin 2015, le plugin compte désormais 2 profils : joconde-sans-thesaurus.xml et 
[joconde-thesaurus-archives-documentation.xml](https://raw.githubusercontent.com/ideesculture/museesDeFrance/master/assets/profile/joconde-thesaurus-archives-documentation.xml)

Ce second profil est assez volumineux et peut prendre jusqu'à 1h30 pour être déployé (patience !). En contrepartie, il contient à la fois les structures EAD/ISAD-G ; Joconde ; et une structure Livre/Périodiques simple.

## A propos

Le profil Joconde vous permet d'installer la structure requise pour l'inventaire et la gestion documentaire des collections des Musées de France.

CollectiveAccess grâce à ce module développé par idéesculture, a pu être validé par le Service des Musées de France, Ministère de la Culture en janvier 2014.

## Si vous n'avez pas encore installé CollectiveAccess et pas de base

Recopier le fichier du plugin suivant : museesDeFrance/assets/profile/joconde-sans-thesaurus.xml dans providence/install/profiles/xml

Lancez ensuite l'installation de CollectiveAccess via http://votre_serveur/providence/install, vous verrez Joconde dans la liste des profils disponibles.

## Si vous avez déjà une base CollectiveAccess ou que vous utilisez un package Quickstart

Installez le plugin dans CollectiveAccess, connectez vous dans Providence et dans le menu Procédures réglementaires, choisissez Installation du profil.

### Message d'erreur

Si vous voyez **Attention, votre setup.php ne permet pas d'écraser la base existante.**
Vous devez modifier le fichier setup.php situé à la racine de l'installation de Providence.

A l'aide d'un éditeur de texte, cherchez la ligne __CA_ALLOW_INSTALLER_TO_OVERWRITE_EXISTING_INSTALLS__ et passez la valeur à true

Une fois ceci fait, vous pourrez relancer l'installation de la base de données, voir plus haut.