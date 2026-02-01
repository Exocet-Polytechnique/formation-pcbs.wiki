# Introduction

KiCad possède un outil intégré pour réaliser différents types de simulation sur vos circuits. De plus, certains symboles de base (résistance, condensateurs, bobines, diodes, etc.) viennent avec des modèles génériques et peuvent donc être utilisés tel-quels pour des simulations rapides.

Cette page du wiki ne présente pas des instructions à suivre, mais est plutôt un guide avec quelques exemples pour vous aider à mieux comprendre et utiliser l'outil de simulation. Pour mieux vous familiariser avec ce dernier, je vous conseille de sauter d'une section à l'autre (schéma et modèle <-> fenêtre de simulation, tel qu'indiqué à travers ce guide). Commencer par simuler un petit circuit avant de passer à des circuits plus complexes avec des MOSFET vous aidera à comprendre comment les différents éléments fonctionnent ensemble.

Pour ouvrir l'onglet de simulation, il suffit d'aller dans le menu `Inspect -> Simulator` lorsqu'on se retrouve dans l'éditeur de schémas:

<img alt="Menu pour ouvrir la fenêtre de simulation" src="https://github.com/user-attachments/assets/9bfc9eb8-fd86-46d8-8af8-50e13e21f527" />

La fenêtre du simulateur qui s'ouvre ressemble alors à ceci:

<img alt="Fenêtre de simulation vide" src="https://github.com/user-attachments/assets/5de716b9-73e1-44e3-996b-e301ddacb55c" />

Cette fenêtre sera expliquée en plus de détails dans la section **Fenêtre de simulation**.

Il est possible de réaliser des simulations de signaux numériques avec le logiciel utilisé pour la simulation (`ngspice`, voir section **Détails techniques**), mais ce ne sera pas couvert dans cette page wiki. Pour plus d'infos sur le sujet, voir les exemples dans la section **Ressources utiles**.

> :warning: KiCad demeure un logiciel *open source* maintenu en grande partie par des bénévoles (bien qu'il est possible de faire des dons pour les aider!). Ainsi, il est possible que le simulateur plante (bien que ça ne me soit pas arrivé très souvent) ou ne fonctionne pas tel qu'attendu. Je vais mentionner certains bugs connus à travers ce guide, mais il se peut que vous en trouviez d'autre. Si c'est le cas, soyez patient et essayez de comprendre quelles actions font planter le logiciel. Il se peut que vous puissiez réaliser votre simulation en procédant différement. Vous pouvez aussi [reporter des bugs](https://www.kicad.org/help/report-an-issue/) directement sur le site de KiCad!

# Schéma et modèles

## Modèles de base
Tel que mentionné plus haut, KiCad vient avec des symboles qui possèdent des modèles de base. Ces derniers sont accessible dans la section `Simulation_SPICE`, accessible dans la liste de sélection d'un symbole. La section `Device` contient aussi quelques composants passifs tels qu'un modèle de résistance, de condensateur et d'inductance (les mêmes symboles qu'on utilise habituellement dans nos schémas). Voici donc une courte liste des principaux composants qui viennent avec un modèle par défaut dans KiCad (ainsi que leur section):
- `Device/R`: résistance
- `Device/C`: condensateur
- `Device/L`: bobine
- `Simulation_SPICE/0`: potentiel de référence (0V) pour la simulation. Il doit être présent dans votre circuit!
- `Simulation_SPICE/D`: modèle de base de diode
- `Simulation_SPICE/NPN` et `Simulation_SPICE/PNP`: modèles de base pour transistors BJT
- `Simulation_SPICE/OPAMP`: modèle d'ampli op de base (presque idéal)
- `Simulation_SPICE/IDC` et `Simulation_SPICE/VDC`: sources de courant ou tension continues
- `Simulation_SPICE/IPULSE` et `Simulation_SPICE/VPULSE`: sources de courant ou tension pour générer des signaux pwm ou ondes carrées (avec  un *rise time* et un *fall time* configurables)
- `Simulation_SPICE/ISIN` et `Simulation_SPICE/VSIN`: sources de courant ou tenssion sinusoïdales
- `Simulation_SPICE/NMOS` et `Simulation_SPICE/PMOS`: modèles de base de MOSFETs de type N et P
- `Simulation_SPICE/VOLTMETER_DIFF`: utile pour mesurer la tension entre deux point si aucun des deux n'est au potentiel de référence

Bien sûr il en existe plusieurs autre que vous pouvez utiliser, j'ai simplement décrit ici les composants utilisés plus fréquemment. En résumé, ces modèles viennent déjà avec leur modèles de simulation et il est donc possible de les utiliser sans configuration supplémentaire pour réaliser une simulation.

Commençons donc par un circuit simple avec quelques composants de la liste ci-haut. Il s'agit d'un circuit qui permet de garder la pin nRESET du [MCP2515](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP2515-Family-Data-Sheet-DS20001801K.pdf) (section 9.0) en dessous de 0.15 * 3.3V (tableau 13-1) pendant 2 us lorsque le PCB est alimenté. Vous pouvez donc reproduire le circuit suivant:

<img alt="first circuit for simulation" src="https://github.com/user-attachments/assets/3eafe138-197a-446f-a0eb-de121d46bbd5" />

Ce circuit est composé d'une source `VPULSE` et d'une diode `D` de la section `Simulation_SPICE` ainsi que d'une résistance `R` et d'un condensateur `C` de la section `Device`. Pour configurer la source, vous pouvez double-cliquer sur le texte mauve qui l'accompagne et changer les valeurs pour obtenir les mêmes paramètres que sur la capture:
- `y1` et `y2`: valeurs min et max (on veut aller de 0 à 3.3V dans notre cas)
- `td`: délai supplémentaire avant la première pulsion; ici on le laisse à la valeur par défaut, mais on pourrait aussi bien mettre 0
- `tr` et `tf`: le temps de montée (*rise time*) et temps de descente (*fall time*) déterminent la durée des transitions de `y1` à `y2`. Encore une fois, on les laissera à leur valeur par défaut ici
- `tw` et `per`: `per` représente la période du signal (la durée total d'un cycle) et `tw` représente la durée durant laquelle le signal est à `y2` sur la période (doit donc être plus petit ou égal à `per`)

Les valeurs `y1` et `y2` sont en volts et toutes les autres en secondes. Pour la résistance et le condensateur, il suffit simplement de changer leur valeur. Pour ce faire, on peut appuyer sur la touche `V` lorsqu'un des composants est sélectionné ou double-cliquer pour ouvrir les paramètres du symbole et changer `Value` à la valeur désirée. Pour la diode, rien n'a été changé. N'oubliez pas de mettre la tension de référence (utilisez le symbole `0` dans la section `Simulation_SPICE` et non le symbole `GND` qu'on utilise habituellement), sinon la simulation risque de ne pas fonctionner et de laisser un message d'erreur difficile à comprendre.

Comme vous le verrez à travers les exemples, il n'est pas nécessaire de mettre les unitées; seulement les préfixes sont nécessaires:
- `Meg`: méga-*unité* (10^6)
- `k`: kilo-*unité* (10^3)
- *sans préfixe*: *unité* (10^0)
- `m`: milli-*unité* (10^-3)
- `u`: micro-*unité* (10^-6)
- `n`: nano-*unité* (10^-9)
- `p`: pico-*unité* (10^-12)
- `f`: femto-*unité* (10^-15)

Avec ce circuit, je vous conseille maintenant de passer à la sous-section **Introduction** de la section **Fenêtre de simulation** pour réaliser votre première simulation avec ce circuit.

## Instructions avec l'outil texte

Il est possible d'ajouter des instructions (directives) `SPICE` directement dans votre schéma. Pour ce faire, il vous suffit d'utiliser l'outil de texte (touche `T` ou le symbole **T** dans le menu de droite) et d'écrire votre instruction à quelque part dans votre schéma. Les instructions commencent par un point (`.`). Par exemple, considérons le circuit de décalage DC suivant:



Pour davantages d'informations sur les directives disponibles, vous pouvez vous référer à la documentation de `ngspice` tel que décrit dans la section **Détails techniques**. La majorité des instructions sont compatibles avec celles de LTSpice ou d'autres logiciels de simulation.

TODO:
- Modèles de base (ex. 1 circuit rectificateur) + tension de référence + liste des symboles les plus courants pour simulation
- Ajout d'instructions `spice` avec l'outil texte (ex. avec l'instruction `.meas`)
- Ajout de modèles de pièces et fenêtre de configuration des modèles (/!\ direction des résistances, numéros de pins pour modèles importés
- Organisation du schéma pour la simulation (*exclude from simulation* + incluant pour texte, pages, noms de signaux, etc.)

# Fenêtre de simulation

TODO:
- Introduction à la fenêtre de simulation: barre d'outils, plot, console, signaux, curseurs, mesures
- Types de simulation (et problèmes avec la simulation de FFT)
- Valeurs *tuned*, signaux définis par l'utilisateur, probe, netlist SPICE
- Sauvegarder les notebooks (et problèmes avec nom de fichier, mesures qui ne disparaîssent pas), export en PNG ou CSV

# Détails techniques

KiCad utilise un logiciel de simulation open source nommé [`ngspice`](https://ngspice.sourceforge.io/index.html). Pour des usages plus spécifiques de cet outil, vous pouvez vous référer directement à sa documentation (voir section **Ressources utiles**). Ainsi, il est possible d'utiliser KiCad pour générer un Netlist SPICE que vous pouvez ensuite modifier et rouler directement avec `ngspice`.

`ngspice` est compatible avec une bonne partie des fonctionnalités de simulateur propriétaires tels que LTSpice. Par contre, il est possible que certains modèles ne soient pas compatibles ou que certaines commandes ne soient pas disponible. Malheureusement, les erreurs affichées par `ngspice` sont parfois difficile à comprendre et, sans bonne connaissance de ce logiciel, il est parfois nécessaire d'utiliser des outils tels que LTSpice pour des simulations avec des modèles non compatibles.

# Ressources utiles:

- Section sur la simulation dans la documentation de KiCad: https://docs.kicad.org/9.0/en/eeschema/eeschema.html#simulator
- Exemples de circuits et de simulations réalisés avec KiCad (par l'auteur de `ngspice`): https://forum.kicad.info/t/simulation-examples-for-kicad8-kicad9-eeschema-ngspice/45546
- Vidéos expliquant l'outil de simulation sur YouTube (je ne les ai pas regardé, mais je mets le lien quand même): https://www.youtube.com/@holger8105
- Tutoriels disponibles sur le site de `ngspice` (incluant certains portant sur l'intégration avec KiCad): https://ngspice.sourceforge.io/tutorials.html
- Documentation de `ngspice` (plus avancé): https://ngspice.sourceforge.io/docs/ngspice-html-manual/manual.xhtml