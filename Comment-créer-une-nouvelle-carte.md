# En Français

Une map est défini dans un fichier de config en utilisant le format JSON. Une fois le fichier construit il faudra le stocker dans le répertoire ./maps

## Structure du fichier
    {
        "NomLaby"           : "-=- S P I R A L E -=-",
        "Theme"             : "Spirale",
        "IsShadowEnabled"   : true,
        "PlayerSponeCode"   : "@",
        "MonsterSponeCode"  : "#",
        "Carte"   : [
                "+--------------------------------------+",
                "| @      U          u              <  T|",
                "|        ZZZZZZZZZZZZZ             ZZPZ|",
                "|        <                             |",
                "|ZZZZZ Z ZZsZZZZZZZZ                   |",
                "|BZq Z Z  ZZZ      ZZZ                 |",
                "|uZZ   ZZZZ    ZZ    ZZZZ              |",
                "| Z  ZZZ    ZZZZZZZZ    ZZZ            |",
                "|   ZZ   ZZZZ   > TZZZZ   ZZu          |",
                "| ZZZ  ZZZ    Z ZZ^Z qZZZ  ZZ          |",
                "|QZ   ZZ   ZRZZsZZQZ ZZ ZZ ZZ          |",
                "| P   Z  ZZZSZZZZ     Z TZ  Z          |",
                "|_ZZ_ZZ rZ  # S   ZZ  Z ZZZ Z          |",
                "|       ZZ    Z  ZZ   Z ZZ  Z          |",
                "|ZZZZZZ^Z #   ZPZZ  A ZPZZ ZZ          |",
                "|  LZ ZQZ     Z  ZZZ  Z_Z  ZZ   ZZZZZZ |",
                "| ZZ    Z   # Z    ZZZZ   ZZ   ZZ      |",
                "|  Z ZZZZZ   ZZZZZ  Z   ZZZ  Z Z   ZZZZ|",
                "|Z Z Z   ZZZZZ   ZZ    ZZ    Z <  ZZ  B|",
                "|  Z Z Z     Z Z  ZZZZZZZ   ZZZZZ >   Z|",
                "| ZZ Z ZZZZZ Z Z          ZZZ ZpZZZZZ  |", 
                "|    Z     > Z ZZ     ZZZ Z   ZUZu     |",
                "|  Z ZZ ZZ Z    Z  ZZZZ ZZZ   Z ZZZZZ_Z|",
                "|u Z      BZ ZZLZ  <  B                |",
                "+--------------------------------------+"
        ],
        
        "Light" : [
                "+--------------------------------------+",
                "| @      U          u                  |",
                "|        ZZZZZZZZZZZZZ                 |",
                "|        <                             |",
                "|ZZZZZ Z ZZsZZZZZZZZ                   |",
                "|BZq Z Z  ZZZL L L ZZZ                 |",
                "|uZZ   ZZZZ L  ZZ L  ZZZZ              |",
                "| Z  ZZZ L LZZZZZZZZLL LZZZ            |",
                "|   ZZ  LZZZZ   >  ZZZZ  LZZu          |",
                "| ZZZ LZZZ    Z ZZ Z  ZZZ  ZZ          |",
                "|QZ LLZZ   ZRZZsZZ^Z ZZ ZZLZZ          |",
                "| P L Z  ZZZSZZZZL L  Z TZ  Z          |",
                "|_ZZ_ZZ rZ L  S LLZZL Z ZZZLZ          |",
                "|       ZZ LL Z LZZ L Z ZZ  Z          |",
                "|ZZZZZZ^Z  LL ZL Z LLLZPZZLZZ          |",
                "|  TZ ZQZ LLL Z  ZZZL Z_ZL ZZ   ZZZZZZ |",
                "| ZZ    Z LLL Z L LZZZZ L ZZ   ZZ      |",
                "|  Z ZZZZZ   ZZZZZ LZ L ZZZ  Z Z   ZZZZ|",
                "|Z Z Z   ZZZZZ   ZZ LL ZZ    Z <  ZZ  B|",
                "|  Z Z Z     Z Z  ZZZZZZZ   ZZZZZ >   Z|",
                "| ZZ Z ZZZZZ Z Z          ZZZ ZpZZZZZ  |",
                "|    Z     > Z ZZ     ZZZ Z   ZUZu     |",
                "|  Z ZZ ZZ Z    Z  ZZZZ ZZZ   Z ZZZZZ_Z|",
                "|u Z      BZ ZZT   <  B                |",
                "+--------------------------------------+"    
        ],
    
        "FXList"    : [
            { "MapCode"     : "T", 
              "FXHandler"   : "LabyTextFxTunnel.LTFxTunnel"},
        
            { "MapCode"     : "A", 
              "FXHandler"   : "LabyTextFxAspirateur.LTFxAspirateur"},
    
            { "MapCode"     : "^", 
              "FXHandler"   : "LabyTextFxSensUnique.LTFxSensUnique",
              "FXOptions"   : { "dir" : "N" } },
            { "MapCode"     : "_", 
              "FXHandler"   : "LabyTextFxSensUnique.LTFxSensUnique",
              "FXOptions"   : { "dir" : "S" } },
            { "MapCode"     : "<", 
              "FXHandler"   : "LabyTextFxSensUnique.LTFxSensUnique",
              "FXOptions"   : { "dir" : "O" } },
            { "MapCode"     : ">", 
              "FXHandler"   : "LabyTextFxSensUnique.LTFxSensUnique",
              "FXOptions"   : { "dir" : "E" } },
              
            { "MapCode"     : "P", 
              "FXHandler"   : "LabyTextFxPorte.LTFxPorte"},
    
            { "MapCode"     : "Q", 
              "FXHandler"   : "LabyTextFxPorte.LTFxPorte",
              "FXOptions"   : { "closeTime" : 8} },
              
            { "MapCode"     : "R", 
              "FXHandler"   : "LabyTextFxPorte.LTFxPorte",
              "FXOptions"   : { "closeTime" : 4} },
            
            { "MapCode"     : "S", 
              "FXHandler"   : "LabyTextFxPorteEt.LTFxPorteEt"},
            { "MapCode"     : "U", 
              "FXHandler"   : "LabyTextFxPorteEt.LTFxPorteEt",
              "FXOptions"   : { "closeTime" : 90} },
    
            { "MapCode"     : "B", 
              "FXHandler"   : "LabyTextFxBlackOut.LTFxBlackOut"},
    
            { "MapCode"     : "L", 
              "FXHandler"   : "LabyTextFxLightOn.LTFxLightOn"} 
              
            ]
    }

### Propriété : "NomLaby" 
Définit le nom d'affichage du Labyrinthe (visible dans l'interface graphique)
* Type: Chaîne de carcatère
* Exemple: "Le nom de mon Labyrinthe"
### Propriété : "Theme" 
* Type: Chaîne de carcatère
* Exemple: "Blue"

Définit le thème graphique, fait référence à un répertoire dans ./sprite. Ce répertoire contient toutes les icônes, bitmap (etc..) utilisés pour déssiner le labyrinthe.

### Propriété : "IsShadowEnabled"
* Type: Booléan
* Exemple: false

Inidque si le labyrinthe doit être découvert (cas true) ou directement visible (cas false).
Dans le cas où le labyrinthe doit être découvert, des effets supplémentaires peuvent être utilisé : 
* LabyTextFxBlackOut.LTFxBlackOut : Recache toutes les parties découvertes du labyrinthe, sauf partie éclairée de manière permante voir la propriété `"Light"`
* LabyTextFxLightOn.LTFxLightOn : Eclaire tout le labyrinthe

### Propriété : "PlayerSponeCode" et "MonsterSponeCode"
* Type: Chaîne de carcatère composé d'un seul caractère
* Exemple: "#" ou "@"

Définit le caractère (qui sera utiliser dans la carte du labyrinthe) pour définir le lieu d'apparation des joueurs, ou des monstres. Les lieux pourront être multiples dans la carte. 

### Propriété : "Carte"

C'est la propriété qui définit la carte, c'est un tableau de chaîne de caractères qui doivent avoir toutes la même longueur. 
Pour materialiser un mur, vous pouvez utiliser les caractères suivants (indiférament) : ``Z | - +``
par exemple :

    +---+         ZZZZZ       +ZZZ+      +++++
    |   |    ou   Z   Z  ou   |   Z  ou  +   +
    +---+         ZZZZZ       +---Z      +++++

Les autres caractères correspondront à des effets (comme les portes, les sens uniques etc..), la propriété ``FXList`` définit les effets qui pourront être utilisés dans la carte. Chaque effet sera associé à un caractère (qui pourra être utilisé en Majuscule et minuscule dans la carte). Par exemple si nous definisson l'effet porte :

    { "MapCode"     : "P", 
      "FXHandler"   : "LabyTextFxPorte.LTFxPorte"}

Alors le caractère 'P' désignera la porte et le caractère 'p' le bouton permettant d'ouvrir la porte, exemple:

    +------------------+
      p     P          |
    +------------------+

Cela donnera ceci:
![](https://github.com/yoann-darche/PyLabyrinthe/blob/master/doc/screenshoot/Carte_001.png)

Pour plus de détails sur les effet voir la page correspondante

### Propriété : "Light" (optionel)

Cette propriété permet de définir dans la carte des lumières qui seront permanantes ou temporaires (activées uniquement en début de partie). 

La taille de la carte doit être exactement celle de la carte définissant le labyrinthe (propriété ``Carte``).

L'effet lumière est disponnible que si la propriété [``IsShadowEnabled``](#propriété--isshadowenabled) est positionné sur ``true``.

Une méthode simple pour définir cette propriété est de copier la propriété ``"Carte"`` et de la renommer en ``"Light"`` . Ensuite vour pourrez la modifier.

Dans la carte des lumières uniquement les codes ``L`` et ``T`` seront interprétés, les autres seront ignorés.
Le code ``L`` indique une lumière permanante, le code ``T`` indique une lumière temporaire.

Exemple:

    "Carte"   : [
            "+---------------------------------+",
            "|                                 |",
            "|   @   L                        #|",
            "|                                 |",
            "|                                 |",
            "|    ZZZZZ  ZZZZZ  ZZZZZZZZZ      |",
            "|    Z Z Z  Z   Z  Z   Z   Z      |",
            "|    ZZZZZ  ZZZZZ  Z   Z   Z      |",
            "|                  Z   Z   Z      |",
            "|           ZZZZ   ZZZZZZZZZ      |",
            "|  ZZZ      Z  Z   Z   Z   Z      |",
            "|  Z Z      Z  Z   Z   Z   Z      |",
            "|  ZZZ      ZZZZ   Z   Z   Z      |",
            "|                  ZZZZZZZZZ      |",
            "|            A                    |",
            "+---------------------------------+"
    ],
	"Light" : [
            "+---------------------------------+",
            "|                                 |",
            "|   @                            #|",
            "|                                 |",
            "|                                 |",
            "|    ZZZZZ  ZZZZZ  ZZZZZZZZZ      |",
            "|    Z ZLZ  Z L Z  Z   Z   Z      |",
            "|    ZZZZZ  ZZZZZ  Z L Z L Z      |",
            "|                  Z   Z   Z      |",
            "| L L L    LZZZZL  ZZZZZZZZZ      |",
            "|           Z  Z   ZL LZ   Z      |",
            "| L   L     Z  Z   Z L Z L Z      |",
            "|          LZZZZL  ZL LZ   Z      |",
            "| L L L            ZZZZZZZZZ      |",
            "|            A                    |",
            "+---------------------------------+"
    ],
![](https://github.com/yoann-darche/PyLabyrinthe/blob/master/doc/screenshoot/TestLumiere.png)

### Propriété : "FXList"

Cette propriété permet de "déclarer" les effets qui seront utilisés dans le labyrinthe. L'idée est d'associé un carctère avec une classe d'effet. 

Les classes d'effet sont prédéfinies :
<table>
<tr>
<th>Classes</td>
<th>Effets</td>
</tr>
<tr>
<td>LabyTextFxTunnel.LTFxTunnel</td>
<td>Matérialise un téléporteur.</td>
</tr>
<tr>
<td>LabyTextFxTunnel.LTFxTunnelMonster</td>
<td>Matérialise un téléporteur pour monstre uniquement.</td>
</tr>
<tr>
<td>LabyTextFxAspirateur.LTFxAspirateur</td>
<td>Matérialise l'aspirateur à monstre</td>
</tr>
<tr>
<td>LabyTextFxSensUnique.LTFxSensUnique</td>
<td>Matérialise un passage à sens unique</td>
</tr>
<tr>
<td>LabyTextFxPorte.LTFxPorte</td>
<td>Matérialise une porte (type OU logiqiue entre les déclencheurs)</td>
</tr>
<tr>
<td>LabyTextFxPorte.LTFxPorteEt</td>
<td>Matérialise une porte (type ET logique entre les déclencheurs, tous les déclencheurs doivent être actifs pour que la porte s'ouvre)</td>
</tr>
<tr>
<td>LabyTextFxLightOn.LTFxLightOn</td>
<td>Matérialise un interrupteur visible pour éclairé l'ensemble du labyrinthe</td>
<tr>
<td>LabyTextFxPorte.LTFxBlackOut</td>
<td>Matérialise un interrupteur invisible pour plonger la labyrinthe dans l'ombre (nécessite IsSahdowEnabled  = True)</td>
</tr>
</table>

La déclaration prend la forme suivante:

        { "MapCode"     : "<code associé>", 
          "FXHandler"   : "<non de la classe (tableau ci-dessus)>"
          [ "FXOptions" : { "<nom option>" : <valeur> [, ...] } ]
         }

``MapCode`` : Correspond au caractère qui sera associé à l'effet. Ce caractère est Majuscule dans le cas d'un effet qui nécessite d'un déclancheur comme les portes par exemple. Dans le cas d'un effet sans déclancheur tel l'aspirateur ou l'effet téléporteur, le carcatère peut être minuscule ou majuscule.

``FXHandle`` : Correspond à la classe d'effet (tableau ci-dessus)

``FXOptions`` : Permet de positionner des valeurs optionelles pour l'effet en question. Par exemple dans le cas d'une porte, il est possible de définir un delais avant que cette dernière se referme automatiquement via l'option ``"closeTime"``.

Exemple:

    "FXList"    : [
        { "MapCode"     : "T", 
          "FXHandler"   : "LabyTextFxTunnel.LTFxTunnel"},
        
        { "MapCode"     : "A", 
          "FXHandler"   : "LabyTextFxAspirateur.LTFxAspirateur"},
          
        { "MapCode"     : "^", 
          "FXHandler"   : "LabyTextFxSensUnique.LTFxSensUnique",
          "FXOptions"   : { "dir" : "N" } },
        { "MapCode"     : "_", 
          "FXHandler"   : "LabyTextFxSensUnique.LTFxSensUnique",
          "FXOptions"   : { "dir" : "S" } },
        { "MapCode"     : "<", 
          "FXHandler"   : "LabyTextFxSensUnique.LTFxSensUnique",
          "FXOptions"   : { "dir" : "O" } },
        { "MapCode"     : ">", 
          "FXHandler"   : "LabyTextFxSensUnique.LTFxSensUnique",
          "FXOptions"   : { "dir" : "E" } },

          
        { "MapCode"     : "P", 
          "FXHandler"   : "LabyTextFxPorte.LTFxPorte"},

        { "MapCode"     : "Q", 
          "FXHandler"   : "LabyTextFxPorte.LTFxPorte",
          "FXOptions"   : { "closeTime" : 8} },
        
        { "MapCode"     : "S", 
          "FXHandler"   : "LabyTextFxPorteEt.LTFxPorteEt"},
        { "MapCode"     : "U", 
          "FXHandler"   : "LabyTextFxPorteEt.LTFxPorteEt",
          "FXOptions"   : { "closeTime" : 90} },
		  
        { "MapCode"     : "B", 
          "FXHandler"   : "LabyTextFxBlackOut.LTFxBlackOut"},

        { "MapCode"     : "L", 
          "FXHandler"   : "LabyTextFxLightOn.LTFxLightOn"}   
        ]

Dans cette exemple nous avons défini:
<table>
<tr>
<th>Effet</th><th>Caractère associé</th><th>Caractère déclencheure</th><th>Options</th>
</tr>
<tr><td>LabyTextFxTunnel.LTFxTunnel</td><td>T</td><td></td><td></td></tr>
<tr><td>LabyTextFxAspirateur.LTFxAspirateur</td><td>A</td><td></td><td></td></tr>
<tr><td>LabyTextFxSensUnique.LTFxSensUnique</td><td>^</td><td></td><td>dir=N (indique la direction Nord)</td></tr>
<tr><td>LabyTextFxSensUnique.LTFxSensUnique</td><td>_</td><td></td><td>dir=S (indique la direction Sud)</td></tr>
<tr><td>LabyTextFxSensUnique.LTFxSensUnique</td><td>&lt;</td><td></td><td>dir=O (indique la direction Ouset)</td></tr>
<tr><td>LabyTextFxSensUnique.LTFxSensUnique</td><td>&gt;</td><td></td><td>dir=E (indique la direction Est)</td></tr>
<tr><td>LabyTextFxPorte.LTFxPorte</td><td>P</td><td>p</td><td></td></tr>
<tr><td>LabyTextFxPorte.LTFxPorte</td><td>Q</td><td>q</td><td>closeTime=8 (8s avant fermeture automatique </td></tr>
<tr><td>LabyTextFxPorte.LTFxPorteEt</td><td>S</td><td>s</td><td></td></tr>
<tr><td>LabyTextFxPorte.LTFxPorteEt</td><td>U</td><td>u</td><td>closeTime=90 (1'30s avant fermeture automatique </td></tr>
<tr><td>LabyTextFxBlackOut.LTFxBlackOut</td><td>B</td><td></td><td></td></tr>
<tr><td>LabyTextFxLightOn.LTFxLightOn</td><td>L</td><td></td><td></td></tr>
</table>

> Notez la possibilité de définir plusieurs fois la même classe avec des carcatères différents. Dans ce cas les calsses opéreront de manière indépendante. Par exemple si deux classes de type ``LabyTextFxTunnel.LTFxTunnel`` sont définis alors l'échange entre les lieux de téléporation seront distincts. Pareil avec deux calsses ``LabyTextFxPorte.LTFxPorte``, les déclencheurs d'une porte n'ouvriront pas la seconde porte.
