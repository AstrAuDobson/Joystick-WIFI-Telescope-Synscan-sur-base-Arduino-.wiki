Welcome to the Joystick-WIFI-Telescope-Synscan-sur-base-Arduino- wiki!

## Ce Joystick permet de contrôler en WIFI un télescope équipé du système SYNSCAN WIFI.
![](https://github.com/AstrAuDobson/Joystick-WIFI-Telescope-Synscan-sur-base-Arduino-/blob/main/Joystick_wifi_visuel.jpg)
Pour comprendre le fonctionnement du projet, voici trois vidéos qui vous montreront comment cela fonctionne : 

PARTIE 1 : COMPRENDRE LE PROTOCOLE DE COMMUNICATION DE LA CARTE MOTEUR
https://youtu.be/2gYn5AzsyNo

PARTIE 2 : CODER UNE CARTE ESP POUR ENVOYER UNE COMMANDE "SIMPLE" A UN TELESCOPE SYNSCAN
https://youtu.be/RdEDZprllwM

PARTIE 3 : ELECTRONIQUE - SYNTHESE DU CODE COMPLET - CONCEPTION DU BOÎTIER 
https://youtu.be/8nhZ8b6X71U

Pour obtenir les 3d du boîtier, voici le lien thingiverse
https://www.thingiverse.com/thing:5381094


## Photo de la partie électronique

![](https://github.com/AstrAuDobson/Joystick-WIFI-Telescope-Synscan-sur-base-Arduino-/blob/main/photo_electronique.jpg)


## Schéma électronique

![](https://github.com/AstrAuDobson/Joystick-WIFI-Telescope-Synscan-sur-base-Arduino-/blob/main/schema_electronique.jpg)

## Rappel des connexions

Joystick vertical      34 </br>
Joystick horizontal    35 </br>
Joystick bouton        32 </br>
</br>
Led on/off             26 </br>
Led statut wifi        25 </br>
Led mode vitesse       27 </br>
</br>
Nota : ces pins sont disponibles sur les cartes EPS32 AZDelivery, si votre carte ESP ne dispose pas d'autant de pins, vous pouvez parfaitement modifier le code arduino et attribuer d'autres pins
