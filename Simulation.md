# Introduction générale

KiCad possède un outil intégré pour réaliser différents types de simulation sur vos circuits. De plus, certains symboles de base (résistance, condensateurs, bobines, diodes, etc.) viennent avec des modèles génériques et peuvent donc être utilisés tel-quels pour des simulations rapides.

Cette page du wiki ne présente pas des instructions à suivre, mais est plutôt un guide avec quelques exemples pour vous aider à mieux comprendre et utiliser l'outil de simulation. Pour mieux vous familiariser avec ce dernier, je vous conseille de sauter d'une section à l'autre (schéma et modèle <-> fenêtre de simulation, tel qu'indiqué à travers ce guide). Commencer par simuler un petit circuit avant de passer à des circuits plus complexes avec des MOSFET vous aidera à comprendre comment les différents éléments fonctionnent ensemble.

Pour ouvrir l'onglet de simulation, il suffit d'aller dans le menu `Inspect -> Simulator` lorsqu'on se retrouve dans l'éditeur de schémas:

<p align="center">
<img alt="Menu pour ouvrir la fenêtre de simulation" src="https://github.com/user-attachments/assets/9bfc9eb8-fd86-46d8-8af8-50e13e21f527" />
</p>

La fenêtre du simulateur qui s'ouvre ressemble alors à ceci:

<p align="center">
<img alt="Fenêtre de simulation vide" src="https://github.com/user-attachments/assets/5de716b9-73e1-44e3-996b-e301ddacb55c" />
</p>

Cette fenêtre sera expliquée en plus de détails dans la section **Fenêtre de simulation**.

Il est possible de réaliser des simulations de signaux numériques avec le logiciel utilisé pour la simulation (`ngspice`, voir section **Détails techniques**), mais ce ne sera pas couvert dans cette page wiki. Pour plus d'infos sur le sujet, voir les exemples dans la section **Ressources utiles**.

> :warning: KiCad demeure un logiciel *open source* maintenu en grande partie par des bénévoles (bien qu'il est possible de faire des dons pour les aider!). Ainsi, il est possible que le simulateur plante (bien que ça ne me soit pas arrivé très souvent) ou ne fonctionne pas tel qu'attendu. Je vais mentionner certains bugs connus à travers ce guide, mais il se peut que vous en trouviez d'autre. Si c'est le cas, soyez patient et essayez de comprendre quelles actions font planter le logiciel. Il se peut que vous puissiez réaliser votre simulation en procédant différement. Vous pouvez aussi [reporter des bugs](https://www.kicad.org/help/report-an-issue/) directement sur le site de KiCad!

Pour toute question, n'hésitez pas à m'écrire (*moi* étant Eliot) sur Discord!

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

<p align="center">
<img alt="Filtre RC pour simulation" src="https://github.com/user-attachments/assets/3eafe138-197a-446f-a0eb-de121d46bbd5" />
</p>

Ce circuit est composé d'une source `VPULSE` et d'une diode `D` de la section `Simulation_SPICE` ainsi que d'une résistance `R` et d'un condensateur `C` de la section `Device`. Pour configurer la source, vous pouvez double-cliquer sur le texte mauve qui l'accompagne et changer les valeurs pour obtenir les mêmes paramètres que sur la capture:
- `y1` et `y2`: valeurs min et max (on veut aller de 0 à 3.3V dans notre cas)
- `td`: délai supplémentaire avant la première pulsion; ici on le laisse à la valeur par défaut, mais on pourrait aussi bien mettre 0
- `tr` et `tf`: le temps de montée (*rise time*) et temps de descente (*fall time*) déterminent la durée des transitions de `y1` à `y2`. Encore une fois, on les laissera à leur valeur par défaut ici
- `tw` et `per`: `per` représente la période du signal (la durée total d'un cycle) et `tw` représente la durée durant laquelle le signal est à `y2` sur la période (doit donc être plus petit ou égal à `per`)

Les valeurs `y1` et `y2` sont en volts et toutes les autres en secondes. Pour la résistance et le condensateur, il suffit simplement de changer leur valeur. Pour ce faire, on peut appuyer sur la touche `V` lorsqu'un des composants est sélectionné ou double-cliquer pour ouvrir les paramètres du symbole et changer `Value` à la valeur désirée. Pour la diode, rien n'a été changé. N'oubliez pas de mettre la tension de référence (utilisez le symbole `0` dans la section `Simulation_SPICE` et non le symbole `GND` qu'on utilise habituellement), sinon la simulation risque de ne pas fonctionner et de laisser un message d'erreur difficile à comprendre.

Comme vous le verrez à travers les exemples, il n'est pas nécessaire de mettre les unitées; seulement les préfixes sont nécessaires:
- `Meg`: méga-*unité* ($10^6$)
- `k`: kilo-*unité* ($10^3$)
- *sans préfixe*: *unité* ($10^0$)
- `m`: milli-*unité* ($10^{-3}$)
- `u`: micro-*unité* ($10^{-6}$)
- `n`: nano-*unité* ($10^{-9}$)
- `p`: pico-*unité* ($10^{-12}$)
- `f`: femto-*unité* ($10^{-15}$)

Avec ce circuit, je vous conseille maintenant de passer à la sous-section **Présentation** (jusqu'à la sous-section **Graphique et onglets**) de la section **Fenêtre de simulation** pour réaliser votre première simulation avec ce circuit.

## Instructions avec l'outil texte

Il est possible d'ajouter des instructions (directives) `SPICE` directement dans votre schéma. Pour ce faire, il vous suffit d'utiliser l'outil de texte (touche `T` ou le symbole **T** dans le menu de droite) et d'écrire votre instruction à quelque part dans votre schéma. Les instructions commencent par un point (`.`). Par exemple, considérons le circuit de décalage DC suivant:

<p align="center">
<img alt="Circuit de décalage DC pour simulation" src="https://github.com/user-attachments/assets/04c027d6-e84e-45a4-a105-a87177978a1c" />
</p>

Nous avons une source de tension sinusoïdale avec les paramètres suivants (j'ai gardé les paramètres par défaut):
- `dc`: décalage dc (nul dans notre cas)
- `ampl`: amplitude du signal sinusoïdal
- `freq`: fréquence du signal
- `ac`: amplitude à utiliser pour les simulation AC lorsque cette source devient une source petit signal

Ainsi, l'équation de la source `VSIN` est donnée par:

$$
\text{dc} + \text{ampl}\cdot\sin(2\pi\cdot\text{freq}\cdot t)
$$

La source de tension `V3` est une source `VDC` dont la valeur a été changée à 15 (avec la touche `V` ou le champs `Value` des paramètres du symbole). Pour le condensateur C4, le symbole d'un condensateur polarisé (symbole européen ici) a été utilisé, mais ne change rien au modèle de simulation.

J'ai ajouté un *label* `Vout` pour identifier la sortie plus facilement. Pour ce faire, il suffit de créer un label régulier (touche `L` ou bouton *Place Net Labels* à droite). Nous verrons en plus de détails l'utilisation des labels plus loin.

Finalement, deux directives SPICE on été ajoutées:
- `.ic v(/Vout)=2`: cette instruction permet d'imposer une valeur initial au signal `Vout` (identifié par le label) de 2 volts. Il est possible d'enchaîner plusieurs conditions initiales dans une même instruction `.ic`
- `.meas tran meas1 pp v(/Vout) from=70m`: cette directive demande au simulateur de mesurer la tension *peak-to-peak* du signal `Vout` à partir de 70 ms. Le résultat sera appelé `meas1` et sera disponible dans la console de simulation (voir plus bas). Bien sûr, il existe plusieurs autres types de mesures possibles.

Pour davantage d'informations sur les directives disponibles et leurs paramètres, vous pouvez vous référer à la documentation de `ngspice` tel que décrit dans la section **Détails techniques**. La majorité des instructions sont compatibles avec celles de LTSpice ou d'autres logiciels de simulation.

Le résultat de la simulation de ce circuit est présenté dans la sous-section sur les **Curseurs** de la section **Fenêtre de simulation plus bas**.

## Importation de modèles et paramètres

Il est évident que KiCad ne peut pas offrir les modèles SPICE de toutes les pièces disponibles sur le marché. Ainsi, il est parfois nécessaire d'importer des modèles du manufacturier dans KiCad. Malheureusement, les manufacturiers ne fournissent pas toujours des modèles avec leurs composants et, même si disponibles, ces derniers ne sont pas toujours compatibles avec l'outil de simulation de KiCad. Toutefois, utiliser ces modèles permet d'avoir une simulation plus proche de la réalité.

Pour cet exemple, nous allons utiliser le modèle du MOSFET IRFB4321 de Infineon: https://www.infineon.com/part/IRFB4321. Le modèle est disponible dans la section **Simulation models** de **Design resources** plus bas. Assurez-vous de prendre le fichier *Spice Model* dont l'extension devrait être `.spi`. Une fois le fichier téléchargé, vous pouvez aller dans KiCad, placer un symbole `NMOS` (de la section `Simulation_SPICE`), ouvrir ses paramètres (double-clic), puis cliquer sur le bouton **Simulation Model...** en bas à droite. Une fois cette nouvelle fenêtre ouverte, vous pouvez importer le modèle en cliquant sur **SPICE model from file**, puis sur le bouton en forme de dossier pour ouvrir votre navigateur de fichier. Une fois le fichier sélectionné, vous devez ensuite choisir le modèle à utiliser provenant de ce fichier (ces derniers peuvent contenir plus d'un modèle à la fois). Dans notre cas, nous allons utiliser le modèle `irfb4321pbf`:

<p align="center">
<img alt="Éditeur de modèle de simulation pour importer un modèle externe" src="https://github.com/user-attachments/assets/1ecf5a2a-bf65-4681-be17-5cdbcd027a17" />
</p>

> **Note**: les modèles SPICE sont définis par les instructions `.SUBCKT` et `.MODEL`. Si l'on vous fourni ce type d'instruction en format texte, vous pouvez simplement les copier dans un fichier `.txt` (rappel: il peut y en avoir plusieurs dans le même). Il vous suffit ensuite d'importer ce fichier dans KiCad.

:warning: **Attention**: dans certains cas, il peut être nécessaire de réassigner les numéros de pin entre le symbole et le modèle utilisé. Par exemple, certains modèles importés utilisent la pin 1 pour la grille d'un MOSFET, alors que cette dernière est plutôt assignée à la pin 2 du symbole. Pour ce faire, vous pouvez aller dans l'ongler **Pin Assignments** de l'éditeur de modèle de simulation. Vous verrez alors un tableau avec deux colonnes (*Symbol Pin* et *Model Pin*) qui vous permettent d'assigner correctement les pins du modèle. Celles-ce devrait être décrite dans les commentaires du modèle dont le code se retrouve juste en dessous, dans la section **Reference**. **Il y a un bug avec KiCad qui fait en sorte que l'onglet *Pin Assignments* n'apparaît pas correctement juste après avoir changé le modèle. Il faut cliquer sur *Ok*, puis ré-ouvrir la fenêtre d'éditeur de symbole pour qu'il se mette à jour.**. Dans le cas de notre MOSFET, les pins sont correctement assignées par défaut. Voici tout de même à quoi ressemble la fenêtre **Pin Assignments**, avec le commentaire sur les numéros de pin du modèle encadré comme exemple:

<p align="center">
<img alt="Fenêtre d'assignation de pins" src="https://github.com/user-attachments/assets/51ab08b1-dd45-4129-b171-3becba7c722c" />
</p>

Si les noms de pins ne sont pas affichés pour le symbole, vous pouvez cocher l'option **Show pin numbers** en bas à gauche des propriétés du symbole afin d'afficher ces numéros sur le schéma.

Il est aussi possible d'importer un modèle de simulation sur un symbole que vous avez vous-même créé (et cela peut-être nécessaire pour certaines pièces plus spécifiques telles que des gate drivers). À ce moment, il faudra porter une attention particulière à l'assignation des numéros de pin.

Vous aurez peut-être remarqué qu'il existe aussi une section **Build-in SPICE model** dans l'éditeur de modèle de simulation. Dans la majorité des cas, KiCad vous permet de changer les paramètres les plus importants directement dans les *Fields* `Sym.Param` ou `Value` des propriété d'un symbole. Il n'est donc pas nécessaire de modifier les paramètres des modèles par défaut, à moins de bien comprendre comment ils fonctionnent.

Passons maintenant à un petit exemple de simulation avec le transistor que nous avons configuré. Voici le circuit que vous pouvez reproduire:

<p align="center">
<img alt="Circuit avec MOSFET IRFB4321 pour simulation" src="https://github.com/user-attachments/assets/d6df3a5d-f913-4358-a5cd-f5656941cdd1" />
</p>

Les paramètres de la source `V2` sont cachés (voir section suivante), mais sont les suivants: `y1=0 y2=10 td=2n tr=2n tf=2n tw=1m per=2m`. Cette dernière prend essentiellement le rôle d'un *gate driver* dans cette simulation. En réalisant une simulation transitoire d'une durée de `5m`, vous devriez obtenir le graphique suivant pour le courant travserant la résistance:

<p align="center">
<img alt="Courant dans la résistance pour le circuit avec MOSFET" src="https://github.com/user-attachments/assets/0e62dee6-598d-4368-9379-e3da9ff0c878" />
</p>

### Charge de puissance constante
Pour certains projets, il peut être utile d'avoir un modèle de charge à puissance constante. Pour ce faire, vous pouvrez enregistrer le code suivant dans un fichier `.lib` (ex. `power_load.lib`) et l'importer sur un symbole à deux pins dans KiCad (par exemple une résistance):
```spice
.subckt PWRLOAD 1 2 p=100
* 1: +
* 2: -
B 1 2 i=limit(0.000001,p/V(1,2),100000)
.ends PWRLOAD
```

Je n'irai pas en détail sur le fonctionnement du modèle, mais je le partage tout de même, car il peut être utile pour certaines simulations. Il comporte aussi plusieurs limites, notamment le fait qu'il ne fonctionne qu'en polarisation directe et qu'il faut limiter le courant dans le modèle pour que la simulation converge (sinon on pourrait avoir des divisions par zéro, ce qui poserait porblème). Les limites du courant sont tout de même ajustable selon les besoins de la simulation (il s'agit des premier de dernier paramètre de la fonction `limit` dans le code).

Une fois importé dans KiCad, un paramètre `p` devrait apparaître dans la fenêtre de configuration du modèle de simulation (attention: changer le champ `Value` du symbole ne changera pas cette valeur de puissance). Il définit la puissance en watts dissipée dans la charge et peut être changé selon les besoins. Il faut aussi s'assurer que le symbole est correctement orienté dans le schéma, car le modèle s'attend à ce que le courant passe de la pin 1 (+) à la pin 2 (-). Vous pouvez cocher l'option `Show Pin Numbers` du symbole utilisé comme charge pour vous assurer que la pin `1` se trouve bien du côté positif et la pin `2` du côté négatif.

## Organisation du schéma

Afin de bien organiser vos schémas pour simulation, voici quelques conseils généraux qui pourront vous être utiles.

### 1. Noms de signaux

Afin de plus facilement retrouver vos signaux dans la fenêtre de simulation (voir plus bas), il est souvent utile de placer des *labels* sur les différents fils de votre circuit. Ces derniers apparaîtrons alors comme `/<nom du label>` à différents endroits, tel que la liste des signaux dans la fenêtre de simulation. Par exemple, nous avons placé un *label* `Vout` sur le circuit de la sous-section **Instructions avec l'outil texte** ci-dessus pour y faire référence dans nos instructions `.meas` et `.ic`.

Il est aussi possible d'utiliser des symboles *globaux*. Les signaux associés à ces derniers n'auront pas de `/` dans leur nom. KiCad vient d'ailleurs avec plusieurs symboles de puissance globaux, accessibles avec la touche `P`, tels que `VDD`, `VCC`, `+24V`, `+3.3V`, etc. Vous pouvez les utiliser pour brancher différentes parties du circuits, mais assurez vous d'avoir une source `VDC`, car ces symboles ne "produisent" pas automatiquement la tension voulue.

### 2. Séparation en plusieurs pages

Il est possible de réorganiser des circuits complexes en plusieurs pages, voir d'utiliser ces pages pour définir une partie de circuit qui peut être réutilisée à plusieurs endroits. Pour créer une nouvelle page, il faut utiliser la touche `S` du clavier ou le bouton `Draw Hierarchical Sheets` 
<img width="29" height="29" alt="image" src="https://github.com/user-attachments/assets/770f0835-fba7-4776-a122-716c8d8e43e5" />
dans la barre d'outils à droite. Une fenêtre apparaît alors où il est possible de donner le nom de la nouvelle page ainsi qu'un nom de fichier. Si ce dernier n'existe pas, il sera créé et la page sera ajoutée. Vous pouvez alors ouvrir et modifier cette nouvelle page en double-cliquant dessus où en la sélectionnant dans le `Hierarchy Navigator`, accessible avec ce bouton: 
<img width="30" height="32" alt="image" src="https://github.com/user-attachments/assets/7b4deadf-39cd-4edb-b1f7-a80c7fc62fa5" />

Il est possible de réutiliser une page existante en utilisant un nom de fichier existant dans le menu qui apparaît après avoir appuyé sur `S`. Il faut par contre s'assurer d'utiliser un nom de page différent afin de ne pas créer de conflit de nom.

> Pour rappel, il existe trois types principaux de *labels* dans KiCad:
> - `Local`: uniques à la page actuelle;
> - `Global`: partagés entres toutes les pages et
> - `Hierarchical`: permettant d'exposer des entrées/sortie d'une page des les page y faisant référence.
>
> Le nom des signaux globaux sera toujours le nom du *label* lui-même. Pour les signaux locaux et hiéarchiques, il faut ajouter le chemin vers la page où se trouve le *label* (pour les *labels* hiérarchiques, il s'agit de la page où ils sont définis et non la page où ils sont utilisés). Le nom de ces signaux à la forme `<chemin><nom du label>` où `<chemin>` est de la forme `/<nom page 1>/<nom page 2>/[...]`. Le nom des page est celui utilisé en créant la page (ou le lien vers une page existante), mais n'est *pas* le nom du fichier utilisé. Le chemin vers la page principale, appelée `Root` (ou *Racine*) est simplement `/` (d'où le `/` nécessaire au point 1.). Pour les autres pages, il faut inclure le nom de chaque page qu'il faut traverser à partir de la page principale pour trouver le signal. Un chemin devrait toujours commencer et se terminer par une barre oblique (`/`).

### 3. L'option `Exclude from simulation`

Il est parfois utile d'exclure certains composants de votre simulation, par exemple si vous voulez simuler une partie du schéma seulement pour accélérer la simulation ou si certains symboles n'ont pas de modèles SPICE et que vous ne pouvez donc pas les utiliser en simulation. Pour ce faire, il suffit de sélectionner les composants que vous voulez exclure, puis faire un clic droit et cocher `Attributes -> Exclude from Simulation`:

<p align="center">
<img alt="Option pour exclure les éléments sélectionnés de la simulation" src="https://github.com/user-attachments/assets/39132512-13a5-4651-8757-23b9eeeacadc" />
</p>

Vous pouvez aussi exclure des instructions texte de la simulation en ouvrant leurs *Properties* via un double-clic. L'option se situe juste en dessous de la boîte de texte:

<p align="center">
<img alt="Options du texte pour exclure de la simulation" src="https://github.com/user-attachments/assets/2d84729f-5b0d-4cad-93e7-22721a9169b9" />
</p>

Il n'est pas nécessaire d'exclure les textes informatifs si ceux-ci ne contiennent pas d'instructions SPICE, KiCad sera en mesure de les ignorer automatiquement.

Finalement, il est aussi possible d'exclure des pages au complet d'une simulation, d'une manière similaire aux blocs de texte.

### 4. Cacher des paramètres

Afin d'alléger vos schémas, il peut être utile de cacher certains paramètres de vos modèles. Par exemple, il le texte mauve de la première capture d'écran n'est pas toujours nécessaire pour comprendre le circuit simulé. Il est possible de cacher ce texte en double-cliquant dessus puis en décochant `Visible`:

<p align="center">
<img alt="Option de visibilité des paramètres d'une source sinusoïdale" src="https://github.com/user-attachments/assets/257fb9f6-34c9-4821-a546-80296f11acc8" />
</p>

Il est toujours possible de modifier ces paramètres en allant directement dans les `Properties` de votre symbole (via un double-clic ou en appuyant sur `E`), car il s'agit en réalité d'un `Field` de ce dernier.

# Fenêtre de simulation

## Présentation

La fenêtre de simulation permet d'observer les résultats de la simulation, prendre des mesures, exporter les graphiques générés, etc. Dans cette sous-section on verra les principales parties qui la composent. Une fois votre circuit réalisé dans l'éditeur de schémas de KiCad (voir exemple de la sous-section **Modèles de base** de la section **Schéma et modèles ci-dessus**), vous pouvez ouvrir la fenêtre de simulation en allant dans `Inspect -> Simulator`:

<p align="center">
<img alt="Menu pour ouvrir la fenêtre de simulation" src="https://github.com/user-attachments/assets/9bfc9eb8-fd86-46d8-8af8-50e13e21f527" />
</p>

La fenêtre du simulateur qui s'ouvre ressemble alors à ceci:

<p align="center">
<img alt="Fenêtre de simulation vide" src="https://github.com/user-attachments/assets/5de716b9-73e1-44e3-996b-e301ddacb55c" />
</p>

Le simulateur de KiCad permet de réaliser plusieurs types de simulations, tels que:
- OP: pour trouver le point d'opération d'un circuit (ne produit pas de graphique)
- AC: simulation en petit signal (diagrammes de Bode)
- TRAN: simulation dans le temps
- FFT: transformée de Fourier (nécessite une simulation transitoire au préalable)
- DC: pour des balayages en courant continu (valeur d'une résistance, tension et/ou température). Il est possible de faire varier deux paramètres à la fois.

> :warning: **Attention**: il y a un petit *bug*, du moins avec KiCad 9 sur Linux, avec les transformées de Fourier. Après avoir créé un nouvel onglet pour cette simulation et avoir choisi les signaux désirés, il faut relancer la simulation transitoire avant d'obtenir la transformée de Fourier (L'erreur ressemblera à *no such plot named tran1* dans la console).

On ne se concentrera que sur les simulations transitoires pour ce guide.

## Barre d'outils
La barre d'outils de la fenêtre de simulation ressemble à ceci et contient des boutons pour la majorité des actions que vous aurez à effectuer dans le simulateur:

<p align="center">
<img alt="Barre d'outil de la fenêtre de simulation" src="https://github.com/user-attachments/assets/b6c5f3c5-f9b2-439f-a537-cef48ef2abf3" />
</p>

Certains boutons sont inaccessibles, car nous n'avons pas encore lancé de simulation.

De gauche à droite, voici les outils disponibles:
- `Open Workbook...` et `Save Workbook`: KiCad permet de sauvegarder les simulation réalisées (paramètres de simulations, mesures, etc.) pour les ré-ouvrir entre deux sessions
- `New Analysis Tab...` et `Edit Analysis Tab...`: KiCad permet de réaliser plusieurs types de simulation (décrits plus loin), ces boutons permettent de créer configurer une nouvelle simulation et de changer les paramètres de la simulation actuelle
- `Run Simulation` et `Stop Simulation`: Permettent de démarrer ou relancer une simulation (ex. après avoir changé les valeurs de certains composants) ou d'arrêter la simulation en cours si possible
- Options de zoom: permettent de *zoomer* sur les graphiques ou de revenir au *zoom* initial
- `Probe Schematic...` et `Add tuned value...`: Le premier bouton (en forme de sonde) vous permet de sélectionner un signal ou un composant dans votre circuit pour afficher automatiquement sa valeur dans un les graphiques. Nous verrons comment l'utiliser plus loin. Le deuxième bouton (en forme de tournevis) permet de choisir un composant dont un veut rapidement ajuster la valeur. Une petite interface apparaîtra alors sur la fenêtre de simulation, ce qui est plus pratique que de faire plusieurs allers-retours dans l'éditeur de schéma pour tester différentes valeurs.
- `User-defined Signals` et `Show SPICE Netlist`: Le premier bouton permet de définir vos propres signaux (ex. différence entre deux tensions) qu'il pourra ensuite afficher dans un graphique. La *Netlist* est une version textuelle de votre circuit que KiCad génère pour ngspice, qui l'utilisera alors pour les simulations. Pour notre utilisation, elle ne sera jamais réellement utile, à part peut-être pour *débugger* un circuit.

## Graphique et onglets

Lançons maintenant une simulation en appuyant sur le bouton `Run Simulation`. Cela devrait ouvrir une fenêtre pour configurer la nouvelle simulation si c'est la première qui est lancée. À noter qu'on aurait aussi pu cliquer sur le bouton `New Analysis Tab` et ensuite sur le bouton `Run Simulation` pour la lancer, une fois configurée. Dans `Analysis Type`, sélectionnez `TRAN - Transient Analysis`. La fenêtre de configuration devrait alors ressembler à ceci:

<p align="center">
<img alt="Fenêtre de configuration d'une simulation transitoire" src="https://github.com/user-attachments/assets/bcd068b5-94c8-4f80-a488-1b30c932b324" />
</p>

Vous pouvez alors entrer un `Step time` (le pas de temps) et un `Final time` (le temps de simulation). Ces valeurs peuvent être modifiées par la suite en cliquant sur le bouton `Edit Analysis Tab`, qui ouvre une fenêtre similaire à la précédente, à l'exception que le choix du type de simulation ne sera plus présent. Pour notre première simulation, en utilisant le circuit tel que décrit plus haut, nous prendrons un pas de temps de `1u` et un temps de simulation de `5m`.

> **Note**: Pour certaines simulations, on voudra commencer la simulation un peu plus tard afin d'ignorer la réponse transitoire initiale du circuit et ainsi concentrer l'analyse sur le régime permanent. Dans ce cas, le temps de simulation serait plutôt la différence entre la valeur de `Final time` et `Initial time` et la simulation commencerait à `Initial time`. `ngspice` simulera quand même le circuit entre t=0 et le temps de départ, mais n'affichera pas les valeurs dans les graphiques et ne les utilisera pas pour les mesures.

Une fois les paramètre entrés, vous pouvez cliquer sur `OK` pour lancer la simulation (si vous avez utilisé le bouton `New Analysis Tab...` vous devrez ensuite appuyer sur `Run Simulation...`). Un nouvel onglet avec un graphique vide devrait alors apparaître. KiCad permet d'avoir plusieurs onglets pour différentes simulations (différents types et/ou différents paramètres). Si vous vouliez faire une nouvelle simulation, vous pourriez cliquer sur le bouton `New Analysis Tab...`.

Il faut maintenant dire à KiCad quels signaux nous voulons afficher. Pour ce faire, vous pouvez cliquer sur l'outil `Probe Schematic...` <img width="35" height="27" alt="image" src="https://github.com/user-attachments/assets/7da8eb0b-1ee3-4369-aae0-581377753f15" /> qui vous amène alors à votre schéma où vous pouvez sélectionner:
- Des tensions en cliquant sur des fils (qui devraient devenir rose lorsque vous placez votre curseur au-dessus) ou
- Des courants en cliquant sur les *pins* de vos symboles (votre curseur devrait changer d'icône pour une pince ampèrmétrique).

Vous pouvez cliquer sur les fils de chaque côté de la diode, appuyer sur `ESC` (sur votre clavier) pour quitter le mode *Probe* et ensuite retourner à la fenêtre de simulation. Vous devriez alors observer le graphique suivant:

<p align="center">
<img alt="Graphique avec les signaux de chaque côté de la diode pour la première simulation" src="https://github.com/user-attachments/assets/42ad8a13-5f31-497f-85a7-a90c291075cc" />
</p>

> **Note**: Les couleurs peuvent varier selon l'ordre dans lequel vous avez sélectionné les signaux, le thème de couleurs de KiCad, etc.

## Signaux

En haut à droite de la fenête de simulation se trouve une liste des signaux définis par votre circuit:

<p align="center">
<img alt="Affichage des signaux sur la fenêtre de simulation" src="https://github.com/user-attachments/assets/1cb3520b-6172-44e9-8b64-13f186c1031c" />
</p>

Ces derniers représentent:
- La tension dans chaque *net* de votre circuit (`V(<nom du net>)`)
- Le courant entrant ou sortant des pins de vos composants (`I(<nom>:<pin>)`)
- Le courant traversant des dipôles (`I(<nom>)`)
- La puissance dissipée ou générée dans les dipôles (`P(<nom>)`)

> :warning: **Attention**: le sens du courant dans les dipôles (résistances, condesnateurs, etc.) dépend de l'orientation de ces composants dans votre schéma! Le courant est affiché dans la direction allant de la pin 1 à la pin 2 du symbole pour les composants passifs et dans la direction inverse pour les sources. Vous pouvez afficher les numéros de pin dans le schéma pour vous assurer de mesurer le courant dans la bonne direction.

Vous pouvez configurer les signaux (tensions, courants et/ou puissances) à garder dans la simulation dans le menu de configuration de cette dernière.

La liste des signaux est présenté sous forme d'un tableau où la première colonne est le nom du signal. Les deuxième et troisième permettent d'afficher le signal dans le graphique et de configurer sa couleur. Ils devraient se cocher automatiquement quand vous sélectionnez ces signaux avec l'outil `Probe`, mais vous pouvez les ajouter manuellement via la liste de signaux. Les deux denières colonnes permettent d'ajouter des curseurs comme nous le verrons à la sous-section suivante.

## Curseurs

Pour les signaux présents sur le graphique, il est possible d'ajouter des curseurs (jusqu'à deux au total pour tous les signaux) en cochant les cases `Cursor 1` et `Cursor 2` respectivement dans la liste des signaux pour les courbes désirées. Ceux-ci apparaîtrons alors dans le graphique ainsi que dans le tableau de curseurs au milieu à droite:

<p align="center">
<img walt="Fenêtre de simulation avec curseurs" src="https://github.com/user-attachments/assets/b6da60fe-9d03-41b7-ae97-4a0b278f5660" />
</p>

Il est possible de déplacer les curseurs directement dans le graphique ou en changeant la colonne `Time` du tableau. Le tableau présente ensuite les positions en temps et en "valeur" (tension, courant ou puissance) de vos curseurs. Si les deux curseurs sont sur le même signal, KiCad ajoutera aussi une entrée pour la différence (sur les deux axes) entre vos curseurs, comme dans la capture ci-haut.

## Mesures

En faisant un clic droit sur un signal dans le tableau de signaux, vous avez accès à plusieurs mesures:

<p align="center">
<img alt="Mesures possible pour un signal" src="https://github.com/user-attachments/assets/490e59ca-22b0-4e4f-aae8-e91c17173cfd" />
</p>

Lorsque vous en sélectionnez une, elle apparaîtra dans le tableau des mesures en-dessous de celui des curseurs:

<p align="center">
<img alt="Tableau des mesures" src="https://github.com/user-attachments/assets/b236fc0d-1833-41d8-a9e9-1195d5a9537e" />
</p>

À noter que ces mesures s'effectuent sur toute la durée de la simulation visible dans le graphique. Pour limiter le temps pour la mesure, vous pouvez untiliser une instruction avec un texte tel que décrit précédemment. Les valeurs de ces instructions n'apparaîtront par contre pas dans le tableau des mesures, mais plutôt dans la console, tel que décrit plus bas.

> **Note**: Il y a un *bug* avec les mesures après en avoir supprimé. Pour une raison mystérieuse, KiCad continue de demander à `ngpsice` de réaliser la mesure, même si elle n'apparaît plus dans le tableau. Si le signal mesuré est supprimé ou change de nom, une erreur apparaîtra alors dans la console. Elle peut être ignorée sans conséquence. Pour éviter cette erreur, il faut sauvegarder le *workbook* ou fermer, puis ré-ouvrir la fenêtre de simulation.

## Valeurs ajustables (*tuned values*)

Afin de vous aider à choisir certaines valeurs lors de la conception de vos circuits, vous pouvez les ajouter à la liste de valeurs ajustables via l'outil `Add Tuned Value...` (**attention**: ce dernier ne fonctionne pas avec tous les types de simulation) qui vous permet ensuite de chosir un composant dont vous voulez ajuster la valeur. Vous ne pouvez que ajuster la valeur des composants dans le modèle va lire le `Field` "Value" du symbole (ce qui est les cas pour les résistances, condensateurs, bobines et sources continues entre autres). Une fois le ou les composants sélectionés, vous verrez un menu d'ajustement de valeur apparaître en bas à droite de la fenêtre de simulation:

<p align="center">
<img alt="Outil d'ajustement de valeur" src="https://github.com/user-attachments/assets/d0be564a-821a-4578-9a2e-f415cfd9ef93" />
</p>

Ce menu permet de définir les valeurs maximale (en haut), minimale (en bas) et actuelle (au milieu). Il est possible de restreindre les valeurs possibles à certaines séries telles que E24 pour les résistances à 5%. La simulation transitoire est relancée automatiquement à chaque modification de la valeur.

## Console

La console, qui se situe en bas à gauche de la fenêtre de simulation, permet d'obtenir toutes sortes d'informations textuelles sur la commande. Voici quelques exemples:
- Erreurs survenues lors de la simulation (bien qu'elles ne soient jamais très compréhensibles);
- Résultats des mesures (notamment celles définies via des instructions texte);
- Résultats de certaines simulations telles que le calcul du point d'opération.

Voici par exemple ce qui apparaît dans la console après avoir simulé le circuit de la sous-sections **Instructions avec l'outil texte** ci-dessus:

<p align="center">
<img alt="Résultats de l'instruction .meas dans la console" src="https://github.com/user-attachments/assets/8aed9744-b3e7-4c6c-94b4-05e9f931d419" />
</p>

## Signaux définis par l'utilisateur

En cliquant sur le bouton `User-defined Signals...` 
<img width="35" height="28" alt="image" src="https://github.com/user-attachments/assets/a92c5950-43fa-4021-aed7-230fa291220b" />, il est possible de définir de nouveaux signaux à afficher dans le graphique, par exemple la différence entre deux signaux existants. Voici à quoi ressemble le menu qui devrait s'ouvrir (avec un signal comme exemple):

<p align="center">
<img alt="Menu pour signaux définis par l'utilisateur" src="https://github.com/user-attachments/assets/dba60978-4e07-417f-ba2e-c27445c5adf5" />
</p>

Il est possible d'ajouter ou d'enlever un signal avec les boutons en bas à gauche (Le "+" et l'icône de poubelle). Pour plus d'informations sur la syntaxe et les opérations disponibles, vous pouvez cliquer sur le lien `Syntax help`.

## Sauvegarde des graphiques et des simulations

Il existe plusieurs options de sauvegarde et d'export dans le menu `File`:

<p align="center">
<img alt="Options de sauvgarde des simulations" src="https://github.com/user-attachments/assets/980b834d-c6a2-4214-b892-8a626d29f457" />
</p>

Les premières (en vert) concernent la sauvegarde des *workbooks*. Tel que brièvement mentionné précédemment, ces derniers contiennent les paramètres des différents onglets de simulation ainsi que les mesures réalisées. Les quatres autres (en rouge) permettent de sauvegarder ou copier le graphique de l'onglet actuel.

> **Note**: il y a un petit *bug* avec la sauvegarde des *workbook*: lorsqu'on ouvre la fenêtre de simulation, KiCad essaye de ré-ouvrir le dernier *workbook* ouvert pour le projet. Par contre, il n'arrive parfois pas à bien retrouver le fichier si il n'est pas dans le même dossier que le fichier `.kicad_pro`. Vous pouvez alors ignorer l'erreur qui s'affiche à l'ouverture de la fenêtre de simulation et manuellement ré-ouvrir le fichier.

# Détails techniques

KiCad utilise un logiciel de simulation open source nommé [`ngspice`](https://ngspice.sourceforge.io/index.html). Pour des usages plus spécifiques de cet outil, vous pouvez vous référer directement à sa documentation (voir section **Ressources utiles**). Ainsi, il est possible d'utiliser KiCad pour générer un Netlist SPICE que vous pouvez ensuite modifier et rouler directement avec `ngspice`.

`ngspice` est compatible avec une bonne partie des fonctionnalités de simulateur propriétaires tels que LTSpice. Par contre, il est possible que certains modèles ne soient pas compatibles ou que certaines commandes ne soient pas disponible. Malheureusement, les erreurs affichées par `ngspice` sont parfois difficile à comprendre et, sans bonne connaissance de ce logiciel, il est parfois nécessaire d'utiliser des outils tels que LTSpice pour des simulations avec des modèles non compatibles.

# Ressources utiles:

- Section sur la simulation dans la documentation de KiCad: https://docs.kicad.org/9.0/en/eeschema/eeschema.html#simulator
- Exemples de circuits et de simulations réalisés avec KiCad (par l'auteur de `ngspice`): https://forum.kicad.info/t/simulation-examples-for-kicad8-kicad9-eeschema-ngspice/45546
- Vidéos expliquant l'outil de simulation sur YouTube (je ne les ai pas regardé, mais je mets le lien quand même): https://www.youtube.com/@holger8105
- Tutoriels disponibles sur le site de `ngspice` (incluant certains portant sur l'intégration avec KiCad): https://ngspice.sourceforge.io/tutorials.html
- Documentation de `ngspice` (plus avancé): https://ngspice.sourceforge.io/docs/ngspice-html-manual/manual.xhtml
- Manuel `ngpsice` (plus avancé): https://nmg.gitlab.io/ngspice-manual/preface.html