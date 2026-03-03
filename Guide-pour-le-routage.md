Cette page présente une liste de choses à prendre en compte lors du routage d'un PCB. Malheureusement, le routage du PCB est une tâche assez longue et parfois répétitive. Pour être le plus efficace possible, on vous conseille donc de bien lire cette page, prendre des notes et la consulter fréquement, pour vous éviter de devoir re-router certaines parties de votre PCB. Il n'y a pas d'ordre précis pour les sections de ce guide.

# Organisation du PCB

Une fois le PCB imprimé, il est important de pouvoir facilement retrouver les composants et les différentes parties du circuit. Lorsque vous placer les éléments sur le circuit, n'hésitez pas à leur laisser de l'espace et de les grouper d'une manière similaire au schéma. Pour que le PCB soit plus facile à débugger, il est crucial que les références de chaque composant (ex. `R13`, `J2`, `U3`) soient à côté de ces derniers pour pouvoir facilement les repérer et faire l'association avec le schéma.

Avec la place supplémentaire, vous pourrez aussi encadrer et décrire les différentes parties du circuit sur le Silkscreen, comme Guillaume a fait sur un précédent PCB:

<p align="center">
<img alt="Utilisation du Silkscreen" src="https://github.com/user-attachments/assets/f7e80b11-3cff-4c24-80fd-ea0075fc0b82" />
</p>

Comme vous pouvez le voir, toutes les références sont présentes, les composants sont groupés et ces groupes sont étiquetés afin qu'ils soit plus facile de retrouver les différents composants en cas de problème.

**Mise à jour 02/03/2026**: Pour permettre à l'équipe de programmation de plus facilement repérer les PCBs, vous pouvez ajouter le nom du PCB sur le *silkscreen*. Comme ça n'a pas été ajouté dans le template avant de créer certains projets, vous aurez à l'ajouter manuellement à vos PCB si il n'est pas présent.

> **En résumé**: utilisez le silkscreen et n'hésitez pas à agrandir le PCB au besoin!

# Angles des traces

Bien qu'il y ait souvent des débats sur le sujet, le courant d'électrons agit *un peu* comme un courant d'eau: les virages serrés ralentissent le flux. Ainsi, il est recommandé de toujours router ses traces avec des angles d'au plus 45 degrés. Ainsi pour faire passer une trace vertical à l'horizontale, vous pouvez faire deux plus petits virages moins serrés à un angle de 45 degrés chacun.

Il existe aussi des plugins KiCad permettant de faire des traces courbes, mais nous ne devrions pas avoir besoin de les utiliser pour Exocet.

**Mise à jour 02/03/2026**: Cette restriction s'applique tout particulièrement au traces de signaux, mais on vous recommande de l'appliquer sur toutes vos traces quand même par soucis d'esthétique. Gardez aussi cette recommandation en tête lorsque vous placez des vias!

> **En résumé**: évitez de router des traces avec des angles de 90 degrés

# Taille des traces

Certaines traces, en particulier au niveau de l'alimentation, verrons passer plus de courant que d'autres. Il est donc parfois nécessaire d'augmenter leur taille par rapport à la taille par défaut utilisée par KiCad. Pour connaître l'épaisseur nécessaire d'une trace, vous pouvez ouvrir les **Calculator Tools** qui viennent avec KiCad (accessibles depuis le menu de projet):

<p align="center">
<img alt="Bouton 'calculator tools'" src="https://github.com/user-attachments/assets/56fd0568-d8e9-4f8b-8d29-f32b7f494573" />
</p>

Vous pouvez ensuite vous rendre à la section **Track Width** et entrer les données pour votre trace:

<p align="center">
<img alt="Calculatrice d'epaisseur de trace" src="https://github.com/user-attachments/assets/4d79e213-a141-48fe-b7a1-544d65d5bf65" />
</p>

Dans la section *Parameters* (en jaune), vous pouvez indiquer:
- Le courant nominal qui va passer à travers votre trace
- L'augmentation maximale de la température que vous pouvez tolérer; 10 degrés est très raisonnable dans notre cas
- La longueur de votre trace: inscrivez ici une approximation de la longueur prévue

Comme nos PCB ne comportent que deux couches, ces denières sont automatiquement externes. Vous n'avez donc qu'à vous soucier de la section *External Layer Tracks* et, plus précisément, du *Track thickness* (en vert) qui sera toujours de 1 oz/ft² (d'après le manufacturier de PCB). La valeur de l'épaisseur nécessaire apparaît alors dans le champ **Track Width** juste au-dessus, avec son unité.

Une fois la largeur de la trace calclulée, vous pouvez retourner dans l'éditeur de PCB. Il y a alors plusieurs manières de changer l'épaisseur d'une trace:
- En appuyant sur `Q` pendant que vous routez une trace. Un menu apparaîtera alors, vous permettant de changer l'épaisseur des traces que vous placerez par la suite. La valeur par défaut est de 0.2 mm
- Une fois la trace placée, vous pouvez double-cliquer dessus et ajuster son épaisseur dans la fenêtre de paramètres de la trace qui s'ouvre
- **Option recommandée**: vous pouvez aller dans les paramètres de votre PCB (bouton vert et rouge **Board Setup...** en haut à gauche), puis dans la section **Pre-defined Sizes** et ajouter une liste de dimensions dans la section **Width** (voir capture d'écran; il n'est pas nécessaire d'ajouter l'épaisseur par défaut de KiCad). Dans l'éditeur de PCB, vous serez maintenant en mesure de changer entres les différentes épaisseures configurées en appuyant sur `W` ou `Shift+W`.

<p align="center">
<img alt="Options du PCB pour l'épaisseur des traces par défaut" src="https://github.com/user-attachments/assets/477d483c-bca7-4fb7-bb78-1822f9f8f725" />
</p>

Bien sûr, cette considération ne s'applique pas vraiment aux *nets* qui sont sur un *plane* (généralement `GND` et `+3.3V`), à moins de travailler avec des courants très élevés ( > 10A). Ces deniers peuvent être considérés commes des traces d'une largeur très grande voir infinie.

> **En résumé**: faites attention à la taille des traces est des composants là où vous savez qu'il y aura un courant considérable.

# Signaux différentiels et/ou synchrones

Certains protocoles utilisent des signaux en mode différentiel. C'est à dire qu'au lieu d'utiliser un fil pour le signal et une référence (GND) représentant 0V, les deux fils transportent le même signal, mais en polarité inversée. Cela permet de réduire l'effet d'interférences externes, tant que les deux fils restent suffisament proche pour qu'ils soient affectées de la même manière par des effets parasites externes. Voici quelques exemples de protocoles en mode différentiel:
- RS-485
- USB
- CAN

Dans le cas ou le nom de vos deux *nets* (pour chaque signal de la paire) terminent par "N"/"P" ou "+"/"-", vous pouvez utiliser l'outil **Route Differential Pair** de KiCad. Ce dernier est accessible en restant appuyé sur le bouton **Route Single Track** ou en appuyant sur la touche `6` de votre clavier. Malheureusement cet outil n'est pas disponible pour l'instant pour les signaux qui ne suivent pas cette nomenclature (par exemple `CAN_H`/`CAN_L` dans notre cas). Il faut alors manuellement placer les traces et s'assurer de leur symmétrie. Voici un exemple avec les signaux `CAN_H`/`CAN_L` du template:

<p align="center">
<img alt="Exemple de routage de signaux différentiels" src="https://github.com/user-attachments/assets/db2cd24f-4d86-444f-a56b-f22491ec1ad2" />
</p>

Ici, j'ai encadré en vert deux endroits où nous avons dû s'assurer que les traces soient symmétriques.

D'autres protocoles nécessitent quant à eu plusieurs fils pour transférer des données (ex. une *clock* et un fil de données). Il est alors important que l'information portée par les deux fils arrive en même temps à destination. Cette contrainte s'applique au signaux différentiels, mais aussi à une bonne partie des protocoles dits "synchrones", dont voici quelques exemples:
- SPI (signaux `MISO`, `MOSI`, `SCLK`)
- I2C (`SDA`, `SCL`)

Afin de vous assurer que le délai de propagation soit le même entre deux traces, vous pouvez vous baser sur leur longueur. Cela permet en même temps de faire en sorte que les deux traces aient la même résistance (bien que très faible, elle peut causer de légères différences dans les signaux). Dans une version de KiCad à venir (KiCad 10), vous aurez aussi des outils pour mesurer directement les temps de propagation; dans notre cas, on peut se contenter de mesurer la longueur, en s'assurant que les traces soient les plus symmétriques possible. Pour vous assurer que deux traces aient la même longueur, vous pouvez utiliser l'outil **Tune Length of Single Track** (touche `7`) qui se trouve juste en-dessous de l'outil pour placer des traces dans le menu de droite. Une fois sélectionné, vous pouvez placer votre curseur sur vos traces pour qu'il vous donne leur longueur. Vous pouvez ensuite cliquer sur les plus courte et il vous proposera alors de faire un serpentin pour augmenter leur longueur. Voici un exemple tiré du template:

<p align="center">
<img alt="Exemple d'ajustement de longueur de trace" src="https://github.com/user-attachments/assets/6faf8075-9a60-4aca-b870-af2cfd66235d" />
</p>

De manière générale, il est quand même recommandé de garder la même longueur de trace pour les signaux de tous les protocoles si possible

> **En résumé**: portez attention à la symmétrie et la longueur de vos traces pour tous les signaux de protocoles de communication.

# Contraintes du manufacturier

Nous faisons imprimer nos PCBs par JLCPCB. Il faut donc s'assurer de respecter leur contraintes d'impression et d'assemblage avant d'envoyer notre PCB. Ces dernières sont disponibles sur leur site et sont mises à jour de temps en temps: https://jlcpcb.com/capabilities/. Normalement, vous n'aurez pas de problèmes avec ça si vous utilisez les paramètres par défaut de KiCad.

Il se peut quand même que vous ayez à changer certaines dimensions ou autres paramètres (ex. taille de texte, largeur d'une trace, forme du board (edge cuts), etc.). Si c'est le cas, assurez vous de respecter les valeurs listées sur le site du manufacturier.

Ces contraintes s'appliquent aussi à l'assemblage du PCB (pour rappel, l'assemblage c'est l'étape de soudure des composants sur le PCB après qu'ils soit imprimé). Nous faisons assembler nos pièces *surface mount* ainsi que quelques pièces *through hole* par JLCPCB pour se sauver du temps. Par contre, nous cherchons toujours à payer le forfait "Economic PCBA". Vous pouvez aller voir les capacités pour l'assemblage de JLCPCB dans l'onglet **PCB Assembly**: https://jlcpcb.com/capabilities/pcb-assembly-capabilities, dans la colonne **Economic PCBA**. Une caractéristique importante de ce forfait est qu'il n'est possible de faire assembler le PCB que d'un côté.

> **En résumé**: assurez vous de respecter les contraintes du manufacturier, bien que les paramètres par défaut de KiCad les respectent pour la grande majorité des cas. Assurez vous aussi de placer vos composant sur une seule face du PCB.

# Condensateurs de découplage

Plusieurs circuits intégrés recommendent l'installation de condensateurs de découplage, généralement au niveau des alimentations. C'est le cas par exemple de nos microcontrôleurs STM32 (voir section 5.1.6 de la datasheet disponible ici: https://www.st.com/en/microcontrollers-microprocessors/stm32g474rb.html). Généralement, ces derniers sont placés près des pins d'alimentation. Leur taille est très souvent décrite dans les datasheets des composants que vous utilisez.

Ainsi, il y a souvent 1 condensateur de 10nF par pin et un condensateur un peu plus gros (100nF, voir quelques uF) pour un ensemble de pins. Les petits doivent être placés le plus proche possible de la pin à laquelle ils sont associés (il est donc recommandé de prendre un petit *package* comme 0402). Ne laissez jamais une pin qui nécessite un condensateur de découplage sans ce dernier, même si cela respecterait techniquement le schéma! Pour les plus gros condensateurs, vous pouvez les placer un peu plus loins, car ils sont partagés par plusieurs pins. Parfois, les manufacturiers de composants vont aussi indiquer des recommandations pour le placement de ces condensateurs dans les datasheets.

Les condensateurs de découplage permettent de réduire les effets de bruits externes sur l'alimentation d'un microcontrôleur. De plus, ils sont utiles lorsque la demande en courant du composant découplé augmente soudainement. Grâce aux condensateurs de découplage, ce "pic" de courant sera attéuné et n'aura pas à se propager à travers le reste du circuit.

> **En résumé**: assurez vous de bien identifier les condensateurs de découplage et de les mettres près des pin où ils sont utiles.

# Recommandations des datasheets et des manufacturiers

Les manufacturiers de composants électroniques ajoutent parfois des recommandations pour le placement et le routage de leur composant. Celles-si se trouvent souvent dans les datasheets, mais des fois aussi des des documents supplémentaires appelés "Application Notes" (ou "AN"). Il faut alors les trouver sur la page produit du manufacturier. Par exemple, le document AN4794 de la puce MCP2515 (page produit: https://www.microchip.com/en-us/product/MCP2515) présente des exemples de routage pour plusieurs parties des circuits entourant la puce dans la section 2 dédiée au MCP2515. Vous pourrez trouver des exemples similaires tout dépendant des pièces que vous utilisez.

Si vous êtes en mesure de trouver de telles recommandations, je vous conseille fortement de les suivre le plus possible!

> **En résumé**: pour les puces et autres composants électroniques avec plusieurs pins, allez fouiller la documentation du manufacturier pour des recommandations sur le routage autours de la pièce!

# DRC

L'éditeur de schéma de KiCad possède un outil très utile pour vous aider lors du placement et routage: le **Design Rules Checker**. Cette fenêtre est accessible par un petit bouton dans le menu du haut de KiCad (voir flèche rouge) et ressemble à ceci:

<p align="center">
<img alt="Fenêtre du Design Rules Checker" src="https://github.com/user-attachments/assets/c4a51156-36d6-4252-b288-5223926a2e9a" />
</p>

Gardez les options cochées comme sur la capture et appuyez sur le bouton **Run DRC** pour que KiCad réalise une analyse de votre routage. Il pourra vous indiquer si vous manquez de connexions tel que décrit dans le schéma et pourra vous prévenir de certains problèmes éventuels d'impression (ex. Texte par-dessus un pad) ou d'assemblage (ex. composant qui dépasse sur un autre). Chaque erreur ou avertissement vient avec une petite flèche jaune qui apparaîtera sur votre PCB, vous aidant à les identifier et les localiser. Vous pouvez cliquer sur un item dans la liste du DRC pour la localiser rapidement. Dans l'éditeur de PCB, vous pouvez aussi double-cliquer sur une flèche jaune (qui seront apparues après avoir roulé le DRC) pour ouvrir la fenêtre du DRC et afficher le message. Les flèches en question ressemblent à ceci:

<p align="center">
<img alt="Flèche résultante du DRC dans l'éditeur de PCB" src="https://github.com/user-attachments/assets/1ee319ac-7feb-4f56-b31d-478fe2cba2f7" />
</p>

Je vous conseille de rouler fréquemment le DRC, car il vous permettra de réaliser rapidement des erreurs en cours de conception. Il peut-être très compliqué de re-router certaines partie du PCB une fois qu'il est trop avancé, donc c'est très utile de remarquer ces problèmes le plus tôt possible. Si vous ne comprenez pas un message d'erreur ou d'avertissement, vous pouvez envoyer un message sur Discord ou faire une recherche rapide en ligne. Dans la prochaine version de KiCad (KiCad 10), vous aurez aussi certaines options de résolution automatiques de problèmes.

Il est possible de configurer quels messages vous voulez afficher dans la fenêtre du DRC et même de définir vos propres règles et message d'avertissement/d'erreur. Pour ce faire, vous pouvez aller dans la section *Design Rules* de la configuration du *board* (accessible par l'icône pointé par la flèche rouge):

<p align="center">
<img alt="Configuration des règles de design" src="https://github.com/user-attachments/assets/60eb07bd-e81c-48be-a2f1-7b0d20749bb4" />
</p>

Malheureusement, nous n'avons pas encore de fichier décrivrant tous les paramètres de notre manufacturier ou pour Exocet, mais cela pourrait arriver dans le futur! Normalement, il n'y a rien à changer, mais vous pourriez être portés à changer la sévérité des différents messages sur la page *Violation Severity* si vous trouvez qu'un message apparaît trop souvent, mais ne nécessite pas d'être réglé.

> **En résumé**: lancez fréquemment le DRC afin d'être certains de toujours le respecter