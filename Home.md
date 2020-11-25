![sdfsf](https://raw.githubusercontent.com/wiki/roco666/raspberry/images/adafruit.jpg)

![SID_import](roco666/raspberry/images/abc.png)

[TOC]

[[.../images/abc.jpg]]

<img src = “.../images/abc.jpg” width =100 >


![hello](.../images/abc.jpg)

# h1. Rendu 5, Projet personnel: étude de la broche GPIO de la Raspberry Pi.

# h1. Résumé.
[abc](www.lemonde.fr)
[chgc](https://www.lemonde.fr/)


$-b \pm \sqrt{b^2 - 4ac} \over 2a$
$x = a_0 + \frac{1}{a_1 + \frac{1}{a_2 + \frac{1}{a_3 + a_4}}}$
$\forall x \in X, \quad \exists y \leq \epsilon$

La broche GPIO (constituée de 40 pins) sert d'interface entre le SOC du Raspberry Pi et les [[Rendu1#Capteurs et actionneurs|capteurs et actionneurs]] qui permettent la confection d'automates et de projets de robotique que nous pouvons faire dans le cadre de nos cours. C'est à travers les pins du GPIO que le Raspberry Pi peut recevoir de l'information de capteurs et/ou actionner des moteurs, allumer des leds etc. 
Nous commençons par présenter l’architecture de la broche, le rôle des différents pins et les connections avec le SOC (system on chip).
Nous présentons ensuite en détails 4 capteurs et actionneurs ainsi que les protocoles de communication avec la Raspberry Pi :

* Un relais 5V contrôlé par un pin GPIO.
* Un servo moteur dont la position du bras est contrôlée par un pin GPIO via un signal PWM.
* Un détecteur de mouvement qui communique avec la Raspberry via un pin.
* Un capteur de pression et de température qui communique via le protocole I2C, ce protocole ne nécessite que 2 pins pour transmettre jusqu’à 400kbits/s. Son étude sera faite en détail.

L’étude approfondie de ces appareils permettra au lecteur de comprendre comment la Raspberry peut interagir avec son environnement via le GPIO et donnera une idée des applications possibles.

h1. Table de matières.

{{toc}}

h1. Démarche.

Lors de l'étude de l'architecture du port GPIO, nous avons trouvé beaucoup d'informations sur le site du fabriquant de la Raspberry Pi: www.raspberrypi.org/.

Au niveau de l'interaction du GPIO avec le SOC (system on chip) nous avons étudié le document de Broadcom décrivant les périphériques présents dans le SOC BCM2837 (document#16), le GPIO permet l'accès à certains de ces périphériques. Ce document explique en détails les protocoles et la maintenance des registres qui permettent au SOC de lire et de traiter les informations transitants par les pins du GPIO.

Au niveau de l'interaction avec les capteurs et actionneurs nous nous référerons à la notice des fabricants des composants ainsi qu'au site web: https://www.adafruit.com. Ce vendeur propose en effet de longues notices détaillées sur le fonctionnement de différents composants que l'on peut relier au port GPIO. Ce vendeur donne aussi des exemples de code python.

Finalement lors de l'étude d'un composant tel que ce GPIO il est nécessaire de faire de la pratique. Nous nous sommes procuré un multimètre AMPROBE 30XR-A, un ensemble de capteurs ainsi que qu'un "breadboard" permettant des branchements faciles sans soudures. Voici une photo de l'installation ainsi qu'une photo où on voit les branchements sur la broche GPIO:

p=. !{width:500px}IMG_20201020_202907b.jpg!
_Installation avec différents capteurs et notre voltmètre. Source: C. Rordorf_


p=. !{width:500px}IMG_20201019_221700_1.jpg!
_Branchements sur le port GPIO. Source: C. Rordorf_

Nous avons passé beaucoup de temps à coder sur python (avec une bonne dose de reverse engineering), tester les branchements avec le voltmètre et calibrer les appareils.
Ceci nous a permis de mieux comprendre les protocoles de communication, les librairies et les périphériques du SOC Broadcom. Nous sommes parvenus à monter un petit prototype qui permet à différents appareils de communiquer avec la Raspberry Pi.

La broche GPIO est le composé qui fait l'interface entre les capteurs, les actionneurs et l'ordinateur.
Nous avons trouvé l'étude de ce composant intéressante pour illustrer la transmission d'informations sous forme binaire selon différents protocoles.
Pour des élèves, la sélection des PIN, la visualisation des tensions sur un volmètre ou un oscilloscope pourra faire comprendre comment on peut transmettre de l'information avec des signaux électriques. Elle les aidera aussi à mieux appréhender le caractère binaire de l'information.

h1. Développement du rendu.

h1. Architecture du GPIO

h2. La broche GPIO.

La broche GPIO est la broche constituée de 2 rangées de 20 pins que l'on trouve au bord de laRaspberry.
Chacun de ses pins a un numéro.
Il y a plusieurs conventions pour nommer ces pins, dans ce rapport nous adopterons la nomenclature BCM (Broadcom). C'est le nom des pins associés à leur connexion dans le SOC. Nous avons adopté cette convention car cela facilitait la lecture du document décrivant les périphériques du SOC et leurs connexions avec le GPIO (document#16).
 
p=. !{width:600px}gpiomap4.png!
_Rôle des différents PINs du GPIO (la nomenclature BCM est le nom en orange, exemple GPIO 2 pour la ligne SDA).
Source: https://jeremylindsayni.wordpress.com/2016/05/08/a-servo-library-in-c-for-raspberry-pi-3-part-1-implementing-pwm/ 
& C. Rordorf pour les modifications_

p=. !{width:400px}GPIO-colors.png!
_Numéro BCM de chaque pin. Source: https://www.raspberrypi.org/documentation/usage/gpio/_

h2. Rôle des différents pins.

Le GPIO (general-purpose input/output) est composé de 40 pins.

Ces pins ont des usages divers:

h3. 12 Pins de tension.

On trouve 2 pins d'alimentation 5V, 2 pins d'alimentation 3.3V ainsi que des masses (8pins). On peut relier la Raspberry Pi à un générateur grâce à ces pins et donc il est possible d'alimenter le Raspberry Pi directement via le GPIO. Mais on peut aussi les utiliser pour donner du courant à des actionneurs ou à des capteurs (nous discuterons dans ce rapport des courants à ne pas dépasser).

h3. Pins GPIOs Input/Output (I/O).

Les pins GPIOs sont identifiés par "GPIO" suivi d'un chiffre: GPIO2, GPIO3, (c'est la convention BCM décrite plus haut)...
Les pins GPIO utilisables comme entrée/sortie numérique sont au nombre de 26. Ils ne fonctionnent qu’en tout ou rien, 0 ou 1, 0V ou 3,3V. Par exemple, un détecteur de mouvement transmettra l'information au SOC que quelqu'un est rentré dans une pièce en faisant passer une pin de 0V à 3.3V. Nous discuterons dans ce projet d'autres exemples de transmission d'information grâce à ces pins. 
Certains de ces pins ont une fonction supplémentaire (certaines sont mentionnées dans la colonne grise). Cette fonction n’empêche pas d’utiliser les GPIO de façon classique, comme entrée/sortie numérique (0 ou 1).

En plus de donner des signaux on/off certains des 26 pins GPIO I/O permettent aux capteurs/actionneurs d'interagir avec différents périphériques du SOC et ainsi de communiquer avec la Raspberry selon différents protocoles:

h3. Le signal PWM (pulse-width modulation).

L'ensemble des pins GPIO peuvent générer des signaux PWM via le software. Certains pin (GPIO12, GPIO13, GPIO18, GPIO19) peuvent aussi générer un signal PWM directement produit par le SOC (hardware PWM via un contrôleur). Les signaux PWM sont utilisés entre autres pour contrôler des moteurs. Nous discuterons en détail du PWM dans notre description du moteur servo.

h3. Les protocoles de communication disponibles.

Le SOC Broadcom a trois contrôleur qui gèrent des communication via différents protocoles (ce qui permet d'échanger des données avec certains capteurs et actionneurs). Ces contrôleurs sont décrit en détail dans le document décrivant les périphériques présents dans le SOC: document#16. Ces protocoles sont les protocoles I2C, SPI et UART. Les appareils peuvent communiquer avec la Raspberry en utilisant ces protocoles via les pins du GPIO. Ces trois protocoles sont des protocoles qui fonctionnent en série. Ils utilisent peu de pins (typiquement 2 à 4) et envoient/reçoivent 1 bit d'information à chaque cycle. Chacun de ses protocoles a des utilisations spécifiques. Les deux images suivantes décrivent le fonctionnement de ses protocoles et les termes dédiés:

p=. !{width:300px}uart-spi-i2c.png!
_Schéma. Source: https://www.mbtechworks.com/hardware/raspberry-pi-UART-SPI-I2C.html_


p=. !{width:450px}datacomm.PNG!
_Source: https://www.mbtechworks.com/hardware/raspberry-pi-UART-SPI-I2C.html_

*Le protocole I2C:
Il est possible de communiquer avec des capteurs via le protocole I2C. Ce protocole nécessite 2 pins, les pins dédiés sont les pins GPIO2 (signal de data SDA) et GPIO3 (signal d'horloge SCL). Ce protocole est un protocole série synchrone qui fonctionne en half duplex. Le SOC à un contrôleur dédié au protocole I2C. Nous décrivons ce protocole en détail lors de la discussion sur le capteur de pression/température.

*Le protocole SPI:
La liaison SPI (Serial Périphérique Interface) est un bus série utilisé pour la transmission synchrone de données entre un maître et un ou plusieurs esclaves (multipoints), la transmission a lieu en full duplex.
Deux protocoles SPI sont implémentables sur certains PINs (chaque protocole nécessite 4 à 6pins).
Le SPI0; MOSI (Master Out Slave In) :GPIO10, MISO (Master In Slave Out) :GPIO9, SCLK (Clock):GPIO11, CE0 (Chip select 0):GPIO8, CE1:GPIO7. 
Le SPI1; MOSI:GPIO20, MISO:GPIO19, SCLK:GPIO21, CE0:GPIO18, CE1:GPIO17, CE2:GPIO16.  
Le protocole SPI est utilisé pour communiquer avec des lecteurs rfid, des capteurs...  Ce protocole est plus complexe que le protocole I2C, nous ne discuterons pas de ce protocole dans ce projet.

*Le protocole UART:
Deux pins sont dédiés aux cartes HAT: les pins TX ( GPIO14 ) et RX ( GPIO15 ). Ils permettent d'interagir avec les cartes d'extension HAT via le protocole UART. Le protocole UART est un protocole série full duplex asynchrone dont le signal est généré dans le SOC via un contrôleur). Nous ne discuterons pas des cartes cartes HAT  et du protocole UART dans ce projet.

h3. Pins interdits.

L’utilisation des broches GPIO0 et GPIO1 (ID_SD et ID_SC) est interdite. Ces broches sont réservées à l’accès aux mémoires EEPROM des cartes HAT connectées sur le Raspberry Pi.

h3. Schéma électronique du GPIO.

Finalement nous montrons ci-dessous le schéma électronique du port GPIO. Il est aisé de reconnaître sur ce schéma les lignes de tension ainsi que les connections entre le SOC et le port GPIO.

p=. !{width:300px}Schema.png!
_Schéma. Source: https://www.raspberrypi.org/documentation/hardware/raspberrypi/schematics/rpi_SCH_3b_1p2_reduced.pdf_

h2. Limites de courant de la broche GPIO.

Les broches d'alimentation en 5V sont connectées directement à l'arrivée de courant de la Rasberry Pi. Toutefois il ne faudra pas dépasser une consommation de courant de ~200/300mA sous peine de faire sauter un fusible.

L'alimentation en 3.3V de la Raspi à une capacité de courant d'à peu près 50 mA. Ces 50mA sont à partager entre les pin I/O (les pins input/output reliés au SOC) et les deux pins d'alimentation 3.3V. Ceci est assez pour faire fonctionner quelques LEDs ou un microcontrôleur, mais pas beaucoup plus. Il faudra aussi veiller à ne pas tirer plus de 16mA d'un seul pin I/O relié au SOC.

Pour limiter les courants tirés de la Raspberry Pi, nous alimentons directement le breadboard depuis une source de courant 5V extérieure (la même qui alimente la Raspberry). Les capteurs/actionneurs ne sont donc pas alimentés en courant par la Raspberry. Seuls les pin I/O transmettant les signaux sont connectés à la Raspberry, ceci limite la consommation de courant de la Raspberry.


p=. !{width:300px}mw.jpg!
_Générateur de courant utilisé pour alimenter notre prototype (MeanWell LRS 50W 5V). 
Source: https://www.amazon.fr/gp/product/B07C8S8XR2_

h2. Mode lecture et mode écriture.

Comme nous l'avons déjà mentionné, les pins GPIO sont soit en mode lecture (la tension sur la pin est régulée par le capteur et le processeur la lit) soit en mode écriture (dans ce mode la tension est régulée par le processeur et l'actionneur la lit).

C'est dans le SOC Broadcom (system on chip) que se trouve le circuit qui gère l'état du pin GPIO, en voici le schéma:

p=. !{width:300px}GPIOdiagram.png!
_Schéma du circuit de connexion au GPIO dans le SOC. Source: https://asa.bcnet.ch/redmine/documents/16_

C'est aussi au niveau du SOC que l'on peut appliquer une résistance pull-up ou pull-down sur chaque pin. Ceci permet à un pin libre d'avoir une tension définie.

h1. GPIO et interactions avec l'environnement extérieur à la Raspberry Pi.

h2. Capteurs et actionneurs.

Avant de continuer plus loin dans la discussion des protocoles de communication il nous paraît important de discuter ce que nous entendons par capteurs et actionneurs.

*«Un capteur est un élément capable de détecter un phénomène physique ( déplacement, présence d’un objet, d’un obstacle, quantité de lumière, humidité, niveau de température … ).
Son rôle est d’envoyer une information correspondant à la détection vers une partie commande ( ordinateur, carte électronique programmable) …

*Un actionneur est un appareil capable de créer un phénomène physique (mise en route d'un moteur, création de lumière , création de chaleur, émission de sons, activation d'un relais...). Le rôle de ces appareils sera soit de transmettre de l'information à l'humain sous forme analogique (allumage d'une led, écran avec texte, émission d'un son...), soit d'actionner des moteurs qui auront un effet mécanique dans l'automate ou de démarrer un autre appareil à travers l'activation d'un relais (on pense ici aux utilisations dans le domaine de la domotique). » Source:document#17.

p=. !{width:350px}entree-sortie2.jpg!
_Actionneurs et capteurs. Source: document#17_

h2. Le GPIO comme interface de communication avec l'extérieur.

Le raspberry Pi est un appareil pour lequel la presque totalité des sorties et entrée sont numériques.
Pour interagir avec le monde extérieur (qui est par nature analogique), il faut connecter le Raspberry à des capteurs et actionneurs. Cela se fait en grande partie via le port GPIO.
Pour illustrer l'interaction entre la broche GPIO et les capteurs et actionneurs, nous avons choisi quatre appareils qui vont nous permettre d'illustrer les protocoles de communication ainsi que les possibilités offertes par ces pins. Ces 4 appareils consistent en deux capteurs (capteur de mouvement et capteur de température/pression) et deux actionneurs (moteur servo et relais).
 
Nous avons construit un prototype où ces 4 appareils interagissent ensemble:
* Nous commençons par activer le relais (la lumière rouge s'allume), ceci met sous tension le capteur de mouvement, le moteur servo et le capteur de température et de pression.
* Tant qu'aucun mouvement n'est détecté, la position du servo dépend de la température, ceci permet d'afficher la température de manière analogique (avec une aiguille).
* Quand un mouvement est détecté, le bras du servo tourne complètement à gauche.
* Après quelques instants, le bras du servo retourne indiquer la température.
* Finalement nous éteignons le relais, ce qui éteint les trois appareils.

Voila une vidéo où ce processus a été filmé (source C.Rordorf):
https://www.youtube.com/watch?v=LZ_DSbbUXNA&feature=youtu.be

Discutons maintenant le fonctionnement et les protocoles de communication entre ces appareils et la Raspberry Pi (il faut cliquer sur le titre des chapitres pour aller voir la page dédiée). Lors de l'étude des ces 4 appareils nous présenterons aussi le code python qui aidera le lecteur à comprendre comment interagir avec ces appareils dans de possibles futurs projets (les détails sur les commandes et les librairies sont donnés).

h3. [[Capteur de mouvement HC-SR501.]]

Ce capteur détecte les changements d'émission de rayonnement infrarouge par des corps en mouvement. S'il détecte un mouvement il transmet une tension de 3.3V au GPIO, après quelque temps (réglable) la tension retombe à 0V.
L'étude de ce capteur (disponible en cliquant sur le lien du titre de la section), permet de comprendre comment un capteur peut transmettre de l'information à la Raspberry juste en faisant varier une tension entre "haut" et "bas".

p=. !{width:200px}Movement.jpg !
_HC-SR501 avec ses vis de réglage. Source: https://www.elektor.de/hc-sr501-pir-motion-sensor-module_

h3. [[Un servo moteur|Servo moteur SG90 et signal PWM]].

L'orientation du bras d'un servo moteur peut être commandée avec un signal de contrôle venant de la Raspberry.
Le signal de contrôle est un signal PWM, ce signal de tension variable permet d'ajuster la position du bras.
La discussion de ce capteur (voir lien du titre) permet de comprendre comment on peut transmettre des ordres à un actionneur  à l'aide d'un seul pin via un signal variable. 

p=. !{width:200px}servo4.png!
Servo moteur et ses cables. Source: https://www.maddison.ca/mad-029612.html

h3.  [[Relay 5V|Relais 5V]].

En faisant varier une tension de contrôle la raspberry peut, via l'utilisation d'un relais, commander l'allumage ou l'extinction d'un appareil fonctionnant avec du 220V. L'utilisation de relais permet d'envisager beaucoup d'applications du raspberry en domotique et pour toute application où il faut interagir avec des puissances que la raspberry ne peut pas fournir.
Le relais est aussi une application où le raspberry peut contrôler un autre appareil (actionneur) à l'aide d'un seul pin.


p=. !{width:150px}relais.jpg !
_Relais contrôlable par la Raspberry.
Source: https://hackspark.fr/fr/bases-de-l-electronique/1592-relais-5v-10a-250vac-songle-srd-05vdc-sl-c-mini-relay-module-arduino-raspberry.html_

h3.  [[Capteur de température et de pression Adafruit MPL115A2 I2C|Capteur de température et de pression Adafruit MPL115A2 et protocole I2C]].

Ce capteur interagit avec le Raspberry suivant le protocole I2C. Ce capteur permet de mesurer la pression et la température ambiante.
Son étude (voir lien de titre) nous permettra d'étudier ce protocole de transmission de données. Effectivement ce protocole permet la transmission de données jusqu'à 400kbits/seconde à l'aide de 2 pins uniquement.


p=. !{width:300px}adafruit.jpg !
_MPL115A2. Source: https://www.adafruit.com/product/992_
