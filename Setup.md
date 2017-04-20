**# Prérequis :**

* Avoir Domoticz installé sur le Canal _Beta_
* Python 3.4 installé (nécessaire pour exécuter les plugins python)
* Les plugins pythons fonctionnels (cf : https://www.domoticz.com/wiki/Using_Python_plugins)


**# Installation :**

Créer un sous-repertoire dans le répertoire plugins de domoticz et y déposer le fichier plugin.py

Relancer Domoticz



**# Configuration:**

Dans Réglages>Matériel, vous trouverez le matériel RfPlayer, le sélectionner, 

![](https://github.com/sasu-drooz/Domoticz-Rfplayer/blob/master/images/PluginRfPlayer.png)
puis:

Choisir un nom pour le plugin, 

laisser DataTimeout à Disable,

Choisir le port série utilisé (ComX pour Windows, ttyUSBx pour linux),

Choisir une Mac adresse ou laisser par defaut,

Activer ou non le learning mode (ajoute automatiquement les péripheriques RF détectés)

Et enfin activer ou non le mode Debug.



**# NB:**

Actuellement, seul les capteurs de pluviométrie et le protocole X2D ne sont pas du tout supportés (en cours d'ajout)


Pour les interrupteurs seuls les fonctions ON et OFF sont supportés, les fonctions ALL_ON/ALL_OFF et Dim restent à inclure




**ATTENTION :** Ce plugin est en cous de développement, des modifications sont encore à venir pour supporter l'ensemble des fonctions du RfPlayer
