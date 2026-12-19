> Traduit du [README original en chinois](/README.md). [English](/en/README.md)

README
===========================

Ce fichier sert à tester et à présenter les différentes syntaxes Markdown utilisées pour rédiger un README. La syntaxe Markdown de GitHub étend le Markdown standard et s'appelle `GitHub Flavored Markdown`, abrégé `GFM`. Le GFM est largement utilisé sur GitHub : en plus des fichiers README, les issues et les wikis prennent aussi en charge la syntaxe Markdown.

****

|Auteur|果冻虾仁 (Guodong Xiaren)|
|---|---
|Zhihu|[![zhihu-shield]][zhihu]
|Compte officiel WeChat|编程往事 (Programming Past)


****
## Table des matières
* [Lignes horizontales](#lignes-horizontales)
* [Titres](#titres)
* [Texte](#texte)
    * Texte brut
    * Texte sur une seule ligne
    * Texte sur plusieurs lignes
    * Surlignage de texte
    * Sauts de ligne
    * Italique
    * Gras
    * Barré
* [Images](#images)
    * Images provenant du web
    * Images d'un dépôt GitHub
* [Liens](#liens)
    * Hyperliens textuels
        *  Lien vers une URL externe
        *  Lien vers une URL de ce dépôt
    *  Ancres
    * [Images cliquables](#images-cliquables)
* [Listes](#listes)
    * Listes non ordonnées
    * Listes ordonnées
    * Listes de cases à cocher
* [Citations](#citations)
* [Coloration syntaxique](#coloration-syntaxique)
* [Tableaux](#tableaux)
* [Alertes](#alertes)
* [Émojis](#émojis)
* [Syntaxe diff](#syntaxe-diff)
* [Syntaxe HTML courante](#syntaxe-html-courante)
    * [Sections repliables](#sections-repliables)
    * [Centrage](#centrage)
* [Autres](#autres)
    * [Badges](#badges)
    * [Historique des stars](#historique-des-stars)

### Lignes horizontales
-----------
***, --- et ___ permettent d'afficher une ligne horizontale

***
---
___



## Titres
```
# Titre de niveau 1
## Titre de niveau 2
### Titre de niveau 3
#### Titre de niveau 4
##### Titre de niveau 5
###### Titre de niveau 6
```
Le résultat est le suivant :

# Titre de niveau 1
## Titre de niveau 2
### Titre de niveau 3
#### Titre de niveau 4
##### Titre de niveau 5
###### Titre de niveau 6


## Texte
### Texte brut
Ceci est un paragraphe de texte brut.
### Texte sur une seule ligne
    Bonjour à tous ! Je suis 果冻虾仁 (Guodong Xiaren).
Ajoutez une tabulation ou quatre espaces en début de ligne.
### Blocs de texte
#### Syntaxe 1
Ajoutez une tabulation ou quatre espaces au début de plusieurs lignes consécutives de texte.

    Bienvenue
    Ravi de vous voir
    Bonjour, bon après-midi, bonsoir, bonne nuit

#### Syntaxe 2
Utilisez une paire de trois accents graves :
```
Bienvenue
Je suis un développeur C++
Vous pouvez me trouver sur Zhihu, CSDN et Jianshu en recherchant « 果冻虾仁 (Guodong Xiaren) »
```
Cette syntaxe permet aussi la coloration syntaxique ; voir [Coloration syntaxique](#coloration-syntaxique)
### Surlignage de texte
Le surlignage de texte met en évidence une partie du texte d'une ligne. Entourez ce texte d'une paire d'accents graves.
Syntaxe :
```
`linux` `programmation réseau` `socket` `epoll`
```
Résultat : `linux` `programmation réseau` `socket` `epoll`

Cela convient aussi très bien pour les étiquettes d'un article.
#### Sauts de ligne
Un simple appui sur Entrée ne crée pas de saut de ligne,
mais vous pouvez ajouter deux espaces à la fin de la ligne précédente,
et la ligne suivante commencera alors sur une nouvelle ligne.

Ou bien, laissez simplement une ligne vide entre les deux lignes de texte.

Cela produit aussi un saut de ligne, mais l'interligne est un peu grand.
#### Italique, gras et barré

|Syntaxe|Résultat|
|----|-----|
|`*italique 1*`|*italique 1*|
|`_italique 2_`| _italique 2_|
|`**gras 1**`|**gras 1**|
|`__gras 2__`|__gras 2__|
|`Ceci est un ~~barré~~`|Ceci est un ~~barré~~|
|`***gras italique 1***`|***gras italique 1***|
|`___gras italique 2___`|___gras italique 2___|
|`***~~gras italique barré 1~~***`|***~~gras italique barré 1~~***|
|`~~***gras italique barré 2***~~`|~~***gras italique barré 2***~~|

    Italique, gras et barré peuvent être combinés

## Images
Format de base :
```
![alt](URL title)
```
alt et title correspondent aux attributs alt et title du HTML (les deux sont facultatifs) :
- alt est le texte de remplacement affiché lorsque l'image ne s'affiche pas
- title est le texte affiché lorsque la souris survole l'image (notez qu'il doit être placé entre guillemets)

URL est l'adresse de l'image. Pour référencer une image de ce dépôt, il suffit d'utiliser un **chemin relatif**. Pour référencer une image d'un autre dépôt GitHub, respectez le format suivant : `adresse-du-dépôt/raw/nom-de-branche/chemin-de-l-image`, par exemple :
```
https://github.com/guodongxiaren/ImageCache/raw/master/Logo/foryou.gif
```

|#|Syntaxe|Résultat|
|---|---|----
|1|`![baidu](http://www.baidu.com/img/bdlogo.gif "Logo Baidu")`|![baidu](http://www.baidu.com/img/bdlogo.gif "Logo Baidu")
|2|`![][code-past]`|![][code-past]

Notez que l'exemple 2 utilise la forme à **identifiant d'URL**, expliquée dans la section [Liens](#liens).
>La définition de code-past se trouve à la fin du document :
```
[code-past]:/img/codepast-logo.jpg "Compte officiel WeChat : 编程往事 (Programming Past)"
```

## Liens
### Liens vers des URL externes

|#|Syntaxe|Résultat|
|---|----|-----|
|1|`[Mon blog](http://blog.csdn.net/guodongxiaren "Affichage au survol")`|[Mon blog](http://blog.csdn.net/guodongxiaren "Affichage au survol")|
|2|`[Mon Zhihu][zhihu] `|[Mon Zhihu][zhihu] |

La syntaxe 2 se compose de deux parties :
- La première partie utilise deux paires de crochets. L'identifiant placé entre [ ] (ici, zhihu) peut être une combinaison de chiffres, de lettres, etc. Il suffit qu'il corresponde à l'identifiant de la définition (**appelons-le pour l'instant « identifiant d'URL »**).
- La seconde partie indique l'URL réelle.

>Les identifiants d'URL permettent la réutilisation. En général, on regroupe tous les identifiants d'URL du document à la fin de l'article, ce qui rend le texte plus propre. Au-delà de cet aspect, ils permettent aussi la réutilisation : si vous voulez utiliser le même lien à plusieurs endroits, vous utilisez l'identifiant dans le texte et ne définissez l'URL réelle qu'une seule fois, en bas, un peu comme une variable dans un langage de programmation.
>>« Identifiant d'URL » est un nom que j'ai moi-même choisi, et je ne suis pas sûr qu'il soit juste. (Gêné...)

### Liens vers des URL de ce dépôt

|Syntaxe|Résultat|
|----|-----|
|`[Mon profil](/fr/example/profile.md)`|[Mon profil](/fr/example/profile.md)|
|`[example](./example)`|[example](./example)|

### Images cliquables
Ajouter un lien à une image revient essentiellement à combiner la syntaxe d'image et la syntaxe de lien classique. Dans un lien classique, le texte placé entre [ ] est le texte du lien affiché, alors que dans un lien d'image, ce qui se trouve entre [ ] est l'image affichée.
Il est tout à fait possible de combiner directement les deux syntaxes, mais c'est très lourd. C'est pourquoi nous pouvons utiliser la forme à identifiant d'URL.

|#|Syntaxe|Résultat|
|---|----|:---:|
|1|`[![weibo-logo]](http://weibo.com/linpiaochen)`|[![weibo-logo]](http://weibo.com/linpiaochen)|
|2|`[![](/img/zhihu.png "Mon Zhihu, n'hésitez pas à me suivre")][zhihu]`|[![](/img/zhihu.png "Mon Zhihu, n'hésitez pas à me suivre")][zhihu]|
|3|`[![csdn-logo]][csdn]`|[![csdn-logo]][csdn]|

Comme les images et les liens prennent tous deux en charge la forme à identifiant d'URL, un lien d'image peut aussi être très concis (voir l'exemple 3).
Notez que le texte affiché au survol est désormais le titre de l'image, et non le titre du lien lui-même.
> Tous les identifiants d'URL de ce document sont placés à la fin

### Ancres
En réalité, chaque titre est une ancre, un peu comme les ancres HTML (`#`). Par exemple :

|Syntaxe|Résultat|
|---|---|
|`[Retour en haut](#readme)`|[Retour en haut](#readme)|

Attention toutefois : toutes les lettres latines des titres sont converties en **minuscules**.
> Autrefois, GitHub prenait mal en charge le chinois, si bien que les titres en chinois n'étaient pas correctement reconnus comme ancres. Ce problème est désormais résolu !

## Listes
### Listes non ordonnées
#### Syntaxe
```
* Surnom : Guodong Xiaren (果冻虾仁)
- Alias : Old Wang Next Door
* Nom en anglais : Jelly
```
#### Résultat
* Surnom : Guodong Xiaren (果冻虾仁)
- Alias : Old Wang Next Door
* Nom en anglais : Jelly

### Listes non ordonnées imbriquées
#### Syntaxe
```
* Langages de programmation
    * Langages de script
        * Python
```
#### Résultat
* Langages de programmation
    * Langages de script
        * Python

### Listes ordonnées de premier niveau
#### Syntaxe
Il suffit d'un nombre suivi d'un point puis d'une espace. Cela peut ne pas sembler évident au premier abord.
```
Les trois caractéristiques fondamentales de la programmation orientée objet :

1. Encapsulation
2. Héritage
3. Polymorphisme
```

#### Résultat
Les trois caractéristiques fondamentales de la programmation orientée objet :

1. Encapsulation
2. Héritage
3. Polymorphisme


### Listes ordonnées imbriquées
Comme les listes non ordonnées, les listes ordonnées peuvent aussi être imbriquées.
#### Syntaxe
```
1. Ceci est une liste ordonnée de premier niveau ; le chiffre 1 reste 1
   1. Ceci est une liste ordonnée de deuxième niveau ; les chiffres arabes s'affichent en chiffres romains
      1. Ceci est une liste ordonnée de troisième niveau ; les nombres s'affichent en lettres
```

#### Résultat

1. Ceci est une liste ordonnée de premier niveau ; le chiffre 1 reste 1
   1. Ceci est une liste ordonnée de deuxième niveau ; les chiffres arabes s'affichent en chiffres romains
      1. Ceci est une liste ordonnée de troisième niveau ; les nombres s'affichent en lettres


### Listes de cases à cocher
#### Syntaxe
```
- [x] Analyse des besoins
- [x] Conception du système
- [x] Conception détaillée
- [ ] Codage
- [ ] Tests
- [ ] Livraison
```
#### Résultat

- [x] Analyse des besoins
- [x] Conception du système
- [x] Conception détaillée
- [ ] Codage
- [ ] Tests
- [ ] Livraison

Vous pouvez utiliser cette fonctionnalité pour suivre l'avancement des tâches d'un projet.
> Astuce :
>> Dans une **issue** GitHub, vous pouvez cliquer sur les cases à cocher pour les cocher ou les décocher en temps réel, sans modifier le texte d'origine de l'issue.

## Citations

### Usage courant pour citer du texte
#### Extrait de *Computer Systems: A Programmer's Perspective*, p. 27
Il est étonnant de constater à quel point les gens s'emportent lorsqu'il s'agit de décider quel est le bon ordre des octets. En fait, les termes « little endian » (petit-boutiste) et « big endian » (gros-boutiste) viennent du livre *Les Voyages de Gulliver* de Jonathan Swift, dans lequel deux factions en guerre ne parvenaient pas à s'accorder sur le bout par lequel il fallait ouvrir un œuf à la coque. La querelle a donc tourné à la polémique politique et sociale. Du moment qu'on choisit une règle et qu'on s'y tient de façon constante, le choix de l'ordre des octets est en fait arbitraire.
> **L'origine de « endian »**
Voici le récit que Jonathan Swift fait en 1726 de l'histoire de la querelle entre petit et gros bouts :
« ……Ce que je vais vous dire, c'est que Lilliput et Blefuscu, ces deux grandes puissances, se livrent depuis trente-six mois à une guerre acharnée. La guerre a commencé pour la raison suivante : nous avons tous considéré que, avant de manger un œuf, la méthode originelle consistait à casser le gros bout de l'œuf. Or le grand-père de l'empereur actuel, étant enfant, s'est coupé un doigt en cassant un œuf selon l'ancienne méthode. Son père, alors empereur, a donc publié un édit ordonnant à tous les sujets de casser le petit bout des œufs, sous peine de lourdes sanctions pour les désobéissants. »

### Citations imbriquées
#### Syntaxe
```
> Structures de données
>> Arbres
>>> Arbres binaires
>>>> Arbres binaires équilibrés
>>>>> Arbres binaires complets
```
#### Résultat
> Structures de données
>> Arbres
>>> Arbres binaires
>>>> Arbres binaires équilibrés
>>>>> Arbres binaires complets

## Coloration syntaxique

### Syntaxe
Ajoutez le nom du langage de programmation juste après les trois accents graves, commencez le code à la ligne suivante, puis terminez par trois accents graves sur la dernière ligne.

### Résultat
```Java
public static void main(String[]args){} //Java
```
```c
int main(int argc, char *argv[]) //C
```
```Bash
echo "hello GitHub" #Bash
```
```javascript
document.getElementById("myH1").innerHTML="Welcome to my Homepage"; //javascipt
```
```cpp
string &operator+(const string& A,const string& B) //cpp
```
## Tableaux
Syntaxe de base :
```
| En-tête 1  | En-tête 2|
| ---------- | -----------|
| Cellule   | Cellule   |
| Cellule   | Cellule   |
```

| En-tête 1  | En-tête 2|
| ---------- | -----------|
| Cellule   | Cellule   |
| Cellule   | Cellule   |

Syntaxe compacte :
```
En-tête 1  | En-tête 2|
--------- | --------|
Cellule  | Cellule |
Cellule  | Cellule |
```
En-tête 1  | En-tête 2|
--------- | --------|
Cellule  | Cellule |
Cellule  | Cellule |


### Alignement
Vous pouvez spécifier l'alignement des colonnes d'un tableau.
```
| Gauche | Centre  | Droite |
| :------------ |:---------------:| -----:|
| col 3 is      | some wordy text | $1600 |
| col 2 is      | centered        |   $12 |
| zebra stripes | are neat        |    $1 |
```


| Gauche | Centre  | Droite |
| :------------ |:---------------:| -----:|
| col 3 is      | some wordy text | $1600 |
| col 2 is      | centered        |   $12 |
| zebra stripes | are neat        |    $1 |

### Combinaison avec d'autres syntaxes
Le contenu des cellules peut être combiné avec la plupart des autres syntaxes GFM, par exemple :
#### Utilisation du barré, de l'italique et d'autres effets de texte

| Nom | Description |
| ------------- | ----------- |
| Help      | ~~Display the~~ help window.|
| Close     | _Closes_ a window     |

#### Intégrer des images (liens) dans un tableau
En réalité, les exemples d'affichage d'images et de liens d'images présentés plus haut ont été placés dans des tableaux pour plus de clarté.

| Image | Description |
| ---- | ---- |
|![baidu][baidu-logo] | Baidu|

## Alertes
```
> [!NOTE]
> Ceci est un message d'information

> [!TIP]
> Ceci est un conseil

> [!IMPORTANT]
> Ceci est une information importante

> [!WARNING]
> Ceci est un message d'avertissement

> [!CAUTION]
> Ceci est un avertissement de danger
```
Le résultat est le suivant :
> [!NOTE]
> Ceci est un message d'information

> [!TIP]
> Ceci est un conseil

> [!IMPORTANT]
> Ceci est une information importante

> [!WARNING]
> Ceci est un message d'avertissement

> [!CAUTION]
> Ceci est un avertissement de danger

## Émojis
La syntaxe Markdown de GitHub permet d'ajouter des émojis. En saisissant différents codes (des chaînes encadrées de deux deux-points), on affiche différents émojis.

Par exemple, `:blush:` s'affiche :blush:.

Pour connaître le code de chaque émoji, vous pouvez consulter la page officielle de GitHub à l'adresse [http://www.emoji-cheat-sheet.com](http://www.emoji-cheat-sheet.com).

Mais cette page est **terriblement lente** à ouvrir à chaque fois… C'est pourquoi j'ai rassemblé les émojis dans ce dépôt, et vous pouvez les consulter directement ici : [emoji](./emoji.md).

## Syntaxe diff
Tous les systèmes de contrôle de version ont besoin d'une fonctionnalité de diff, qui montre les ajouts et les suppressions dans le contenu d'un fichier.
Le GFM peut afficher un rendu de diff : le vert indique les ajouts et le rouge indique les suppressions.
#### Syntaxe
La syntaxe est proche de celle de la coloration syntaxique, à la différence qu'on écrit diff après les trois accents graves,
et que, dans le contenu, les lignes commençant par `+ ` désignent des ajouts et celles commençant par `- ` désignent des suppressions.
Il existe aussi des syntaxes avec `!` et `#`.

#### Résultat

```diff
+ Au repos, les fleurs d'osmanthus tombent,
- Dans la nuit calme, la montagne printanière est vide.
! La lune se lève et effraie les oiseaux de la montagne,
# De temps à autre, ils chantent dans le ravin printanier.
```
## Syntaxe HTML courante
Le Markdown prend en charge la syntaxe HTML. Bien qu'il ne faille pas en abuser, car cela va à l'encontre de l'intérêt du Markdown, certaines syntaxes HTML sont un excellent complément pour rédiger un README.
### Sections repliables
```
<details>
<summary>Environnement Linux</summary>

##### Compilation
xxxx

##### Installation
xxxx
</details>
```
<details>
<summary>Environnement Linux</summary>

##### Compilation
xxxx

##### Installation
xxxx

</details>

### Centrage

Le centrage est utilisé à de nombreux endroits. Par exemple, le contenu suivant centre un tableau sur la page :

```
<div align="center">

| En-tête 1  | En-tête 2|
| ---------- | -----------|
| Cellule   | Cellule   |
| Cellule   | Cellule   |

</div>
```

<div align="center">

| En-tête 1  | En-tête 2|
| ---------- | -----------|
| Cellule   | Cellule   |
| Cellule   | Cellule   |

</div>

Toute autre syntaxe qui doit être centrée peut aussi être placée à l'intérieur.

## Autres
Voici quelques composants qui ne relèvent pas de la syntaxe Markdown, mais qui sont très utiles dans les fichiers README.
### Badges
Le premier choix pour créer des badges est [shields.io](https://shields.io/)  Consultez le site officiel pour la syntaxe détaillée.

![LICENSE](https://img.shields.io/badge/license-MIT-green)
![Author](https://img.shields.io/badge/Author-guodongxiaren-blue.svg)
![zhihu-shield]

Certaines plateformes tierces proposent également des badges pratiques, comme Gitter :

[![Join the chat at https://gitter.im/guodongxiaren/README](https://badges.gitter.im/guodongxiaren/README.svg)](https://gitter.im/guodongxiaren/README?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

### Historique des stars
Vous pouvez utiliser ce site pour créer un graphique de l'historique des stars : [star-history.com](https://star-history.com/)
```
[![Star History Chart](https://api.star-history.com/svg?repos=guodongxiaren/README&type=Date)](https://star-history.com/#guodongxiaren/README&Date)
```
Le rendu de ce code est le suivant :

[![Star History Chart](https://api.star-history.com/svg?repos=guodongxiaren/README&type=Date)](https://star-history.com/#guodongxiaren/README&Date)


--------------------------------
[csdn]:http://blog.csdn.net/guodongxiaren "Mon blog"
[zhihu]:https://www.zhihu.com/people/guodongxiaren "Mon Zhihu, n'hésitez pas à me suivre"
[weibo]:http://weibo.com/linpiaochen
[baidu-logo]:http://www.baidu.com/img/bdlogo.gif "Logo Baidu"
[weibo-logo]:/img/weibo.png "Cliquez sur l'image pour accéder à mon Weibo"
[csdn-logo]:/img/csdn.png "Mon blog CSDN"
[code-past]:/img/codepast-logo.jpg "Compte officiel WeChat : 编程往事 (Programming Past)"
[zhihu-shield]:https://img.shields.io/badge/dynamic/json?color=0084ff&logo=zhihu&label=%E6%9E%9C%E5%86%BB%E8%99%BE%E4%BB%81&query=%24.data.totalSubs&url=https%3A%2F%2Fapi.spencerwoo.com%2Fsubstats%2F%3Fsource%3Dzhihu%26queryKey%3Dguodongxiaren
