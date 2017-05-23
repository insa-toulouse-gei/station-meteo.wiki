# STATION METEO WIKI!

[](http://www.lextronic.fr/doc/produit/img1_4452_1473323149.jpg)

# Exigences

La station météo doit disposer de capteurs transmettant les grandeurs physiques de la manière suivante :
* Analogique 0V/3,3V destiné à passer par un ADC de résolution 12 bits
* Numérique
  * SPI
  * Codeur incrémental (<kbd>pas pour l'instant</kbd>)

Il y aura 1 station météo sur le toit du département et 6 station présentent en salle de TP. 

# Matériels

Pour répondre à chacune des exigences nous avons retenu les éléments suivant \:

## Analogique
|Grandeur physique|Capteur|Sortie |
|-----------------|-------|---------------
| T°               | PT100 + conditionneur | 0V / 3,3V (vers ADC 12 bits)
| Direction du vent| Girouette| Réseau de résistances 

## Numérique
|Grandeur physique|Capteur|Sortie |
|-----------------|-------|---------------
| Vitesse du vent| Anémomètre | ILS
| Pression atmosphérique | Baromètre | <u>SPI</u> (et I2C)
| Pluviométrie | jauge de pluie | contact à fermeture pour 0,2794 mm d'eau
 
## Capteurs

### 1ère solution : Achat de capteurs individuels

#### Anémomètre / girouette

Pro-WSF-10030P-Peet Bros : 110 €

#### Baromètre

Le BMP280 I2C/SPI développé pour Raspberry Pi

### 2ème solution : Achat d'un ensemble de capteur

Kit station [Weather Sensor Assembly p/n 80422](http://www.lextronic.fr/P4452-capteurs-pour-station-mto.html) \([Datasheet](https://www.sparkfun.com/datasheets/Sensors/Weather/Weather%20Sensor%20Assembly..pdf)\)
à 86,51 €, composé de 3 capteurs distincts. Un anémomètre, une jauge de pluie et d'une girouette.
Ces derniers sont fixés sur un mat et bénéficient d'un raccordement via des prises RJ11.

|Capteur | Datasheet | Commentaire
|---|---|---
|Anémomètre|
|Girouette|
|Jauge de pluie|