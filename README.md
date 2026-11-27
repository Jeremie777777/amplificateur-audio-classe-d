# Amplificateur audio classe D

Ce dépôt montre la conception d'un prototypage d’ampli audio classe D. Le travail comprend l’étude du circuit (Je me suis inspiré de la vidéo de la chaîne youtube **Incroyables Expériences** https://youtu.be/bRGRYZX_AT4?si=Qdc0SaGipTobP7gY ), la conception de cartes sous KiCad, la fabrication de prototypes et l’observation de signaux à l’oscilloscope.

> **État :** première version testée et ayant produit du son avec un haut-parleur ; deuxième version en cours de prototypage. La première version ne possède pas encore de protection contre les courts-circuits en sortie.

## Fonctionnement

Le montage est divisé en deux grand blocs. Nous avons le bloc de commande constitué essentiellement d'un amplificateur basic et d'un système de traitement analogique du signal (conversion du signal audio analogique en signal numérique par comparateur "lm393"). Un NE555 conventionnel comme vous le savez surement dans ce cas de figure crée le signal triangulaire. La fréquence de découpage est donnée par la formule du ne555 1.44/(C*(R1+2R2)). Pour mon exemple, j'ai essayé plusieurs fréquences en dessous de 300kHz.
Le circuit suit les étapes représentées dans le schéma et les captures d’essai :

```mermaid
flowchart LR
    A[Entrée audio analogique] --> B[Amplification du signal<br/>LM386]
    B --> C[Comparateur<br/>LM393]
    C --> D[Génération des commandes complémentaires<br/>avec temps mort]
    D --> E[Pilotes de grille<br/>IR2110S]
    E --> F[Étage de puissance en pont complet<br/>MOSFET IRF3205 utilisés lors des essais]
    F --> G[Sortie vers le haut-parleur]
```

1. Le signal audio analogique est amplifié. La capture « signal d’entrée et de sortie » identifie le signal analogique après amplification.
2. Le comparateur convertit le signal observé en MLI. La même capture montre le signal numérique après le comparateur.
3. Le circuit de commande produit des signaux complémentaires avec un temps mort afin de piloter les interrupteurs de puissance. Deux signaux complémentaires on été générés par le UC3715 de Texa Instrument.
4. Les pilotes IR2110S commandent les MOSFET de l’étage de puissance. Les MOSFET IRF3205 ont été utilisés pendant les essais, dans une configuration en pont complet.
5. La commutation de l’étage de puissance fournit le signal de sortie destiné au haut-parleur.

Les images d’oscilloscope documentent les signaux de commande et de sortie du pont. 

### D'après mon expérience, un bon PCB avec gestion des plans de masses (4 GND dans mon cas) pour les problèmes de CEM est requis. (Un gros point de masse et une version miniaturisée est un meilleur compromis).

## Versions du prototype

### Version 1

La première version a été fabriquée, assemblée et testée. Elle a produit du son avec un haut-parleur. Elle ne dispose pas encore de protection contre les courts-circuits en sortie. Les fichiers de conception disponibles sont rangés dans [`KiCad/Version_1/`](KiCad/Version_1/).

### Version 2

La deuxième version aussi est testé et génère une plus meilleur qualité de son. Son schéma, son routage et ses rendus 3D sont documentés dans les images et dans [`KiCad/Version_2/`](KiCad/Version_2/). Une capture présente une simulation de devis JLCPCB ; elle ne confirme pas qu’une commande a été passée ni qu’une carte a été reçue.

### Une dernière version devra intégrer une résistance shunt de mesure du courant du pont en H avec un etage d'amplification et de comparaison pour la protection de mes MOSFETs.

## Réalisations

- Conception individuelle des schémas et des circuits imprimés sous KiCad.
- Routage et visualisation 3D des cartes.
- Usinage et assemblage de prototypes.
- Essais des signaux à l’oscilloscope.
- Test audio avec un haut-parleur, rapporté par l’auteur.
- Révision de la conception pour préparer une nouvelle version et ajouter les protections de sortie.

## Composants visibles ou utilisés ##

- **IRF3205 :** MOSFET utilisés lors des essais de l’étage de puissance.
- **IR2110S :** pilotes de grille présents dans les fichiers de conception de l’étage de puissance.
- **LM386, LM393, NE555P et UC3715 :** références visibles dans les schémas et la nomenclature des différentes étapes du projet.

Les fichiers KiCad correspondent à plusieurs étapes de conception. Les références affichées dans une nomenclature ou un schéma ne signifient pas nécessairement que tous ces composants ont été montés ou testés sur la même version.

## Galerie

Les images sélectionnées pour le portfolio sont dans [`Images/`](Images/).

### Signaux observés

![Signal analogique après amplification et signal numérique après comparateur](Images/signal-entree-et-sortie.jpg)

![Signaux de sortie du pont de commande avec temps mort](Images/signaux-sortie-pont-commande-mise-a-jour.jpg)

### Cartes et fabrication

![Prototype avec MOSFET et carte d’étage de puissance](Images/usinage-et-montage-etage-puissance.png)

![Prototype assemblé](Images/prototype-assemble.jpg)

## Prochaine étape

Les limites rencontrées lors de la réalisation de ce projet est la sécurité. Un court-circuit en sortie grille immédiatement les deux MOSFET complémentaires. Pour cela un dispositif de sécurité sera inclus. Pour l'instant, j'ai fait une réplique miniaturisée de ce qui existait déjà.


![Routage de la carte de la version 2](Images/routage-carte-version-2.png)

![Rendu 3D de la carte de la version 2](Images/vue-3d-carte-version-2.png)

Les autres images montrent la première carte, les vues avant et arrière, des détails de fabrication et la configuration indicative du devis JLCPCB.

## Fichiers KiCad

Le dossier [`KiCad/`](KiCad/) contient les fichiers de conception disponibles :

- `Version_1/` : schéma, circuit imprimé et projet de la première étape.
- `Version_2/` : schéma, circuit imprimé et projet de la deuxième étape.
- `Etage_puissance/Projet_Circuit/` : schéma et carte de l’étage de puissance.
- `Etage_puissance/Routage_complet/` : autre routage de carte de puissance conservé dans le dossier de travail.
- `Fabrication/` : fichier de panneau KiCad disponible.

Les fichiers de préférences locales KiCad (`.kicad_prl`) ne sont pas inclus.

## Prochaines étapes

- Ajouter les protections contre les courts-circuits en sortie.
- Finaliser et fabriquer la deuxième version du PCB.
- Refaire les essais audio et documenter les conditions de test.
- Mesurer les performances audio avant de publier des valeurs de puissance, de distorsion ou de rendement.

## Album de photos et vidéos

[Consulter l’album Google Photos du projet](https://photos.app.goo.gl/ZRUQXKDRbtAWHAbc6)
