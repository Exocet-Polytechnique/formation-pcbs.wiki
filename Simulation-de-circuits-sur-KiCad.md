# Introduction

KiCad possède un outil intégré pour réaliser différents types de simulation sur vos circuits. De plus, certains symboles de base (résistance, condensateurs, bobines, diodes, etc.) viennent avec des modèles génériques et peuvent donc être utilisés tel-quels pour des simulations rapides.

Cette page du wiki ne présente pas des instructions à suivre, mais est plutôt un guide avec quelques exemples pour vous aider à mieux comprendre et utiliser l'outil de simulation. Pour mieux vous familiariser avec ce dernier, je vous conseille de sauter d'une section à l'autre (schéma et modèle <-> fenêtre de simulation, tel qu'indiqué à travers ce guide). Commencer par simuler un petit circuit avant de passer à des circuits plus complexes avec des MOSFET vous aidera à comprendre comment les différents éléments fonctionnent ensemble.

Pour ouvrir l'onglet de simulation, il suffit d'aller dans le menu `Inspect -> Simulator` lorsqu'on se retrouve dans l'éditeur de schémas:

<img width="555" height="224" alt="image" src="https://github.com/user-attachments/assets/9bfc9eb8-fd86-46d8-8af8-50e13e21f527" />

La fenêtre du simulateur qui s'ouvre ressemble alors à ceci:

<img width="1152" height="732" alt="image" src="https://github.com/user-attachments/assets/5de716b9-73e1-44e3-996b-e301ddacb55c" />

Cette fenêtre sera expliquée en plus de détails dans la section **Fenêtre de simulation**.

Il est possible de réaliser des simulations de signaux numériques avec le logiciel utilisé pour la simulation (`ngspice`, voir section **Détails techniques**), mais ce ne sera pas couvert dans cette page wiki. Pour plus d'infos sur le sujet, voir les exemples dans la section **Ressources utiles**.

> :warning: KiCad demeure un logiciel *open source* maintenu en grande partie par des bénévoles (bien qu'il est possible de faire des dons pour les aider!). Ainsi, il est possible que le simulateur plante (bien que ça ne me soit pas arrivé très souvent) ou ne fonctionne pas tel qu'attendu. Je vais mentionner certains bugs connus à travers ce guide, mais il se peut que vous en trouviez d'autre. Si c'est le cas, soyez patient et essayez de comprendre quelles actions font planter le logiciel. Il se peut que vous puissiez réaliser votre simulation en procédant différement. Vous pouvez aussi [reporter des bugs](https://www.kicad.org/help/report-an-issue/) directement sur le site de KiCad!

# Schéma et modèles

TODO:
- Modèles de base (ex. 1 circuit rectificateur) + tension de référence + liste des symboles les plus courants pour simulation
- Ajout d'instructions `spice` avec l'outil texte (ex. avec l'instruction `.meas`)
- Ajout de modèles de pièces et fenêtre de configuration des modèles (/!\ direction des résistances, numéros de pins pour modèles importés
- Organisation du schéma pour la simulation (*exclude from simulation*, pages, etc.)

# Fenêtre de simulation

TODO:
- Introduction à la fenêtre de simulation: barre d'outils, plot, console, signaux, curseurs, mesures
- Types de simulation (et problèmes avec la simulation de FFT)
- Valeurs *tuned*, signaux définis par l'utilisateur, probe, netlist SPICE
- Sauvegarder les notebooks (et problèmes avec nom de fichier, mesures qui ne disparaîssent pas), export en PNG ou CSV

# Détails techniques

KiCad utilise un logiciel de simulation open source nommé [`ngspice`](https://ngspice.sourceforge.io/index.html). Pour des usages plus spécifiques de cet outil, vous pouvez vous référer directement à sa documentation. Ainsi, il est possible d'utiliser KiCad pour générer un Netlist SPICE que vous pouvez ensuite modifier et rouler directement avec `ngspice`.

`ngspice` est compatible avec une bonne partie des fonctionnalités de simulateur propriétaires tels que LTSpice. Par contre, il est possible que certains modèles ne soient pas compatibles ou que certaines commandes ne soient pas disponible. Malheureusement, les erreurs affichées par `ngspice` sont parfois difficile à comprendre et, sans bonne connaissance de ce logiciel, il est parfois nécessaire d'utiliser des outils tels que LTSpice pour des simulations avec des modèles non compatibles.

# Ressources utiles:

- Section sur la simulation dans la documentation de KiCad: https://docs.kicad.org/9.0/en/eeschema/eeschema.html#simulator
- Exemples de circuits et de simulations réalisés avec KiCad (par l'auteur de `ngspice`): https://forum.kicad.info/t/simulation-examples-for-kicad8-kicad9-eeschema-ngspice/45546
- Vidéos expliquant l'outil de simulation sur YouTube (je ne les ai pas regardé, mais je mets le lien quand même): https://www.youtube.com/@holger8105
- Tutoriels disponibles sur le site de `ngspice` (incluant certains portant sur l'intégration avec KiCad): https://ngspice.sourceforge.io/tutorials.html
- Documentation de `ngspice` (plus avancé): https://ngspice.sourceforge.io/docs/ngspice-html-manual/manual.xhtml