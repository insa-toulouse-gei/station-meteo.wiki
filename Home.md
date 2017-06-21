# STATION METEO WIKI!

![](http://www.lextronic.fr/doc/produit/img1_4452_1473323149.jpg)

# Exigences

La station météo doit disposer de capteurs transmettant les grandeurs physiques de la manière suivante :
* Analogique 0V/3,3V destiné à passer par un ADC de résolution 12 bits
* Numérique
  * SPI
  * Codeur incrémental (<kbd>pas pour l'instant</kbd>)

Il y aura 1 station météo sur le toit du département et 6 station présentent en salle de TP. 

# Matériels

Pour répondre à chacune des exigences nous avons retenu les éléments suivant \:
## Les capteurs

|Grandeur physique |Capteur                |Interface
|------------------|-----------------------|---------------
| T° | PT100 + conditionneur | 0V / 3,3V (vers ADC 12 bits)
| Direction du vent| Girouette             | Réseau de résistances 
| Vitesse du vent  | Anémomètre            | ILS
| Pression atmosphérique | Baromètre       | <u>SPI</u> (et I2C)
| Pluviométrie     | Jauge de pluie        | Contact à fermeture pour 0,2794 mm d'eau
| Luminosité       | [Module "Light Click Board"]()| SPI (MISO seulement)

Kit station [Weather Sensor Assembly p/n 80422](http://www.lextronic.fr/P4452-capteurs-pour-station-mto.html) \([Datasheet](https://www.sparkfun.com/datasheets/Sensors/Weather/Weather%20Sensor%20Assembly..pdf)\)
à 86,51 €.
Il inclus de 3 capteurs qui sont fixés sur un mat et bénéficient d'un raccordement via des prises RJ11. Ces derniers ne contiennent pas d'électronique active, au lieu de cela, des commutateurs magnétiques scellés son utilisé pour les mesures.

**<u>Assemblage</u>**<br>
Le bras du capteur de vent se monte sur le mât en métal constitué de 2 pièces et prend en charge la girouette et l'anémomètre. Un câble court relie les 2 capteurs de vent. Les clips en plastique sur le dessous du bras tiennent ce
câble en place. Des vis sont fournies pour sécuriser les capteurs sur le bras.<br>
Le pluviomètre peut être monté plus bas sur le mât en utilisant son propre bras de montage et la vis, ou il peut être monté de manière indépendante.

<b><u>Le pluviomètre</u></b> <br>
Le pluviomètre est un godet basculant à auto-vidange. Chaque (0.011") 0.2794 mm de pluie provoque la fermeture momentanée du contact qui peut être enregistrée avec un compteur numérique ou une entrée d'interruption de microcontrôleur.
Le commutateur de la jauge est relié aux 2 conducteurs centraux de la prise RJ11.

<b><u>un anémomètre</u></b> <br>
L'anémomètre à cuillères mesure la vitesse du vent en fermant un contact comme si un aimant se déplace devant un commutateur. Une vitesse de vent de (1,492 MPH) 2,4 km/h ferme l'interrupteur une fois par seconde.<br>
L'anémomètre est relié aux 2 conducteurs intérieurs du câble RJ11 partagé par l'anémomètre et la girouette (broches 2 et 3.)

<b><u>une girouette</u></b> <br>
Il dispose de 8 commutateurs, chacun connecté à une résistance différente. L'aimant de la palette peut fermer 2 interrupteurs en même temps, ce qui permet d'indiquer jusqu'à 16 positions différentes. Une résistance externe peut être utilisée pour former un diviseur de tension, produisant une tension de sortie qui peut être mesurée avec un convertisseur analogique-numérique.

# Machin
![](http://img.20mn.fr/VSuKcRZyTHmrtcNlGElYlA/2048x1536-fit_pamela-anderson-alerte-malibu-1995.jpg)

