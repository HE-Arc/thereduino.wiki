# Programmation

## Installation de l'environnement de développement Arduino

1. Télécharger l'environnement de développement ici : https://www.arduino.cc/en/Main/Software
2. Installer le fichier téléchargé
3. L'exécuter
4. Brancher le montage avec le cable mini-USB

## Configuration

1. Cliquer *Préférences* dans le menu *Fichier*, et cocher les cases :
  * Afficher les résultats détaillés compilation et téléversement
  * Afficher les numéros de ligne
  * Activer le repli du code
  * Sauvegarder pendant la vérification ou le transfert

2. Dans le menu *Outils*, choisir les valeurs suivantes :
  * Type de carte : *Arduino Nano*
  * Processeur : *ATMega328*
  * Port : *COM X* (choisir le plus grand nombre proposé pour X)

## Télécharger le programme du theremin : 

1. Télécharger https://github.com/HE-Arc/thereduino/archive/master.zip 
2. Décompresser l'archive téléchargée
3. Ouvrir le dossier src (on doit voir 2 dossiers : theremin et testHW)

## Tester le montage

1. ouvrir le dossier testHW et double-cliquer le fichier testHW.ino
2. Cliquer *Moniteur Série* dans le menu Outils
3. Téléverser le programme vers l'arduino (bouton =>)

Si le montage est juste :
* On doit entendre 3 notes d'une seconde
* Lorsque l'on éclaire ou masque un des phototransistors, on doit voir sa valeur varier (entre 20 et 900 environ). Vérifier chacun des 2 phototransistors


