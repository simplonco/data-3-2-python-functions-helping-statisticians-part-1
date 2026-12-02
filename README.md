---
title: "3.2 Python - Functions - Helping Statisticians - Part 1"
description: "Apprends à utiliser les fonctions intégrées de Python, à créer tes propres fonctions, à gérer leurs arguments et à contrôler ce qu'elles retournent."
show_toc: true
---

Dans cette ressource, tu découvriras ce que sont les fonctions, comment les utiliser en Python et comment les créer toi-même. Tu entendras probablement aussi parler de méthodes, c'est à peu près la même chose qu'une fonction, mais dans un contexte particulier (POO).

Garde à l'esprit que ce que tu vas apprendre ici n'est pas propre à Python, et qu'on le retrouve également dans de nombreux autres langages.
{:.alert-info}

## Objectifs

- ✅ Savoir comment utiliser une fonction
- ✅ Créer tes propres fonctions
- ✅ Gérer le passage des arguments
- ✅ Contrôler ce que retourne une fonction

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "3.1 Python - Function Introduction"](https://simplonco.github.io/data-3-1-python-function-introduction/)

## Utiliser une fonction

Dans ton travail, tu peux avoir besoin de la même fonctionnalité de manière répétée. Comme connaître le total de différents montants. Tu découvriras que tu en auras besoin plus souvent que tu ne le penses.

Considérons cette liste à titre d'exemple :

```python
amounts_list = [12, 24, 36, 51, 62]
```

Nous avons donc une liste contenant différents montants, et tu souhaites connaître la somme totale.  
En raison de ta récente maîtrise des boucles, tu pourrais être tenté de coder toi-même la fonction suivante :

```python
total = 0
for i in amounts_list:
  total += i
print("Total amount is : ",total)
```

Et chaque fois que tu voudras avoir un total de montants, ou plus génériquement, calculer la somme d'une liste contenant des nombres entiers, tu devras faire cette petite boucle, ou dupliquer le code.

Pour cet exemple très simpliste, tu te dis que copier et coller une simple boucle n'est pas mal. Sauf qu'il existe déjà quelque chose en Python qui te permet d'obtenir le même résultat, beaucoup plus simplement, rapidement, et avec de meilleures performances : la fonction `sum`.

```python
print("Total amount is : ", sum(amounts_list) )
```

Il suffit d'appeler la fonction `sum` suivie de 2 parenthèses `()` à l'intérieur desquelles tu dois préciser ta liste, qui est appelée **argument** (ou **paramètre**).

C'est plus efficace de cette façon. L'utilisation d'une fonction peut alléger considérablement ton code en réduisant fortement le nombre de lignes. Imagine combien tu peux économiser en utilisant des fonctions qui font des choses plus complexes.

Python dispose d'un grand nombre de fonctions, dont tu peux user et abuser. Elles sont appelées **"built-in functions"**. Tu entendras également parler de **"fonctions standard"**. Certaines sont tellement courantes et utiles que tu les maîtriseras parfaitement. Bien sûr, elles sont trop nombreuses pour qu'on puisse toutes les faire entrer dans sa tête.

A l'usage, tu en connaîtras certaines, et tu auras une idée de ce que tu peux et ne peux pas faire avec les fonctions intégrées de Python. Pour cela, tu disposes de la documentation officielle de Python (voir les ressources ci-dessous).

**Note bien que comme le reste en Python, les noms de fonctions sont sensibles à la casse !** Si tu appelles `Sum()`, Python ne comprendra pas que tu penses à la fonction `sum()`.

**Documentation officielle**

Voici ton nouveau meilleur ami, la documentation officielle de Python ! C'est grâce à elle que tu pourras savoir exactement comment utiliser telle ou telle fonction.

[https://docs.python.org/3/library/functions.html](https://docs.python.org/3/library/functions.html)
{:.alert-info}

## Créer tes propres fonctions

Tu l'auras compris, Python contient déjà de nombreuses fonctions intégrées que tu peux utiliser au quotidien. Mais, tu seras aussi souvent amené à créer tes propres fonctions. Comme vu précédemment, une fonction exécute un ensemble de code prédéterminé et peut être appelée quand tu le souhaites. Cela te permettra d'exécuter le même algorithme encore et encore sans jamais faire de copier-coller. Comme tu le découvriras bientôt, moins tu copies-colles, plus le code sera propre, bien structuré et cohérent.

> Le principe de se répéter le moins possible dans son code est le principe du code **DRY** (**D**on't **R**epeat **Y**ourself).  
> En programmation, tu découvriras qu'il existe de nombreux "courants philosophiques", prônant différentes approches pour produire un code propre, fonctionnel et optimisé. DRY est l'un d'entre eux.

Pour la **définition d'une fonction** en Python, tu devras d'abord faire appel au mot-clé `def`.

Ensuite, il suffit de lui donner un nom. Tu es libre de l'appeler comme bon te semble ! Tant que tu respectes les contraintes imposées par Python, qui sont les mêmes que pour les variables. Pour rappel :

- Un nom de fonction ne peut pas commencer par une valeur numérique,
- Ne doit pas contenir de caractères interdits : `@` ou `-`.
- Chaque nom doit être unique et ne pas être un nom réservé. Comme `list()` ou `str()` par exemple. (En Python, ce n'est pas vraiment interdit, mais c'est une très mauvaise pratique)

Tu devras également penser à la propreté et à la maintenabilité du code. Comme pour le nommage des variables, il est important de nommer les fonctions correctement. Un script rempli de `toto()`, `tata()`, `function1()`, `function2()` et `doSomething()` ou `getStuff()` ne sera pas très facile à comprendre.  
Utilise des noms cohérents, représentatifs de ce qu'ils font, et utilisant la syntaxe recommandée : en minuscules, en séparant les mots avec des underscores si nécessaire pour améliorer la lisibilité. Par exemple, `get_total_price(price, tax_rate)` ou `filter_subscribed_users(users)`.

Ce qui te donne, pour définir une fonction appelée `ma_fonction` la définition ci-dessous :

```python
def ma_fonction(argument) :
  return something
```

Et pour appeler la fonction, fraîchement définie, tu devras faire exactement comme pour une fonction intégrée :

```python
ma_fonction()
```

### Les arguments

Dans le premier chapitre, pour que la fonction `sum()` _"fonctionne"_, tu devais donner comme "argument", la liste `amounts_list`. Le code ne peut pas deviner ce que tu avais en tête, tu devras lui donner des détails.

Essayons de coder une nouvelle fonction pour additionner une liste :

```python
def my_sum(list_argument):
  tot = 0
  for i in list_argument:
    tot += i
  print(tot)
```

Nous pouvons appeler cette fonction pour imprimer le résultat.

```python
my_sum(amounts_list)
```

Tu peux nommer ton argument comme tu le souhaites. C'est comme une `variable locale` présente uniquement dans ta fonction.

![](images/anatomie-fonction-my-sum.png)

Si tu essayes d'afficher un argument en dehors d'une fonction, tu obtiendras un message d'erreur.

```python
print(list_argument)
```

NameError: name 'list_argument' is not defined
{:.alert-warning}

C'est la même chose pour une `variable locale` :

```python
print(tot)
```

NameError: name 'tot' is not defined
{:.alert-warning}

Comment cela fonctionne-t-il pour l'ordinateur ? Il remplace d'abord l'argument par la variable, puis la variable par les données.

![](images/argument-variable-globale-donnees.png)

Concrètement voici le code que tu lances :

1. Définition d'une fonction
2. Affectation d'une donnée à une variable
3. Exécution de la fonction sur la variable

```python
def my_sum(list_argument):
  tot = 0
  for i in list_argument:
    tot += i
  print(tot)

amounts_list = [12, 24, 36, 51, 62]

my_sum(amounts_list)
```

Mais voici les étapes réellement effectuées par l'ordinateur :

1. Définition d'une fonction
2. Affectation de données à une variable
3. Remplacement du nom de la fonction par le script :  
![](images/remplacement-nom-fonction.png)
4. Remplacement de l'argument par la variable globale
5. Remplacement de la variable globale par les données  
![](images/remplacement-argument-donnees.png)

> #### Quelle est la différence entre argument et paramètre ?
> La principale différence est que le paramètre est ce qui est déclaré dans la fonction, tandis que l'argument est ce qui est transmis lors de l'appel de la fonction.

### Arguments multiples

Le nombre d'arguments est différent pour chaque fonction, en fonction de ce qu'elle fait, et des informations dont elle a besoin pour fonctionner.

Essayons de créer une fonction `substraction`. Nous avons besoin d'un premier nombre, et d'un second nombre à soustraire du premier.

```python
def substraction(nb, nb_to_substract):
  print(nb - nb_to_substract)
```

Lorsqu'une fonction attend plusieurs arguments, c'est **l'ordre** qui importe.

```python
substraction(12 , 7)
```

```shell
>>> 5
```

Tu peux préciser les noms des arguments, si tu préfères :

```python
substraction(nb = 12 , nb_to_substract = 7)
```

```shell
>>> 5
```

On obtient le même résultat si on change l'ordre et si on précise le nom des arguments :

```python
substraction(nb_to_substract = 7 , nb = 12 )
```

```shell
>>> 5
```

Mais bien sûr, le résultat est différent si nous changeons l'ordre sans les noms des arguments :

```python
substraction(7 , 12)
```

```shell
>>> -5
```

### Valeurs de retour

Une fonction devrait rarement afficher un résultat. Même si la plupart du temps, le but est d'afficher du contenu à l'utilisateur, à quelques exceptions près, tu ne devrais jamais appeler `print()` directement dans une fonction. *Hey, mais c'est ce que nous avons fait depuis le début de cette ressource !* Oui c'est vrai, mais maintenant c'est fini.  
Tu dois maintenant utiliser le mot-clé `return` suivi des données à retourner.  
C'est-à-dire qu'au lieu d'écrire :

```python
def substraction(nb, nb_to_substract):
  print(nb - nb_to_substract)
```

tu dois plutôt écrire :

```python
def substraction(nb, nb_to_substract):
  return (nb - nb_to_substract)
```

**Pourquoi est-il préférable d'utiliser `return` ?**  
Parce que `print` est une fonction pour **afficher** un message sur ton écran.  
Et `return` est une commande pour **retourner**, ainsi tu peux utiliser plus tard le résultat de ta fonction. Par exemple :

```python
def substraction(nb, nb_to_substract):
  print(nb - nb_to_substract)

substraction(10 , 3) + 2
```

unsupported operand type(s) for +: 'NoneType' and 'int'
{:.alert-warning}

Nous avons une erreur, car nous disons à l'ordinateur "*pourquoi ne pas imprimer quelque chose, et ajouter `2` à cette impression*". Mais un ordinateur ne comprend pas comment ajouter quelque chose à une impression.

Avec la syntaxe correcte :

```python
def substraction(nb, nb_to_substract):
  return (nb - nb_to_substract)

substraction(10 , 3) + 2
```

```shell
>>> 9
```

N'oublie jamais qu'à partir du moment où l'interpréteur rencontre l'instruction `return` celle-ci **s'arrêtera là** et sortira de la fonction. Si jamais tu as du code écrit après un `return`, il ne sera jamais lu. Normalement, ton IDE devrait t'avertir de ce genre d'incohérence. Une erreur courante est de placer un `return` au milieu d'une boucle. Évidemment, dès la première itération (premier tour), l'interpréteur quitte la boucle et la boucle n'est jamais terminée.
{:.alert-warning}

## Quiz

{% capture quiz_data %}
[{"question": "Une fonction 'python' ne peut traiter que des valeurs numériques :", "options": ["Faux", "Vrai"], "correct": 0}, {"question": "Seule l'équipe de la fondation python peut créer de nouvelles fonctions :", "options": ["Faux, tout le monde peut créer de nouvelles fonctions.", "Vrai"], "correct": 0}, {"question": "Quelle est la commande pour créer une nouvelle fonction en python ?", "options": ["def new_function():", "func new_function():", "function new_function():", "definition new_function():"], "correct": 0}, {"question": "Une fonction python ne peut avoir qu'un seul argument :", "options": ["Faux", "Vrai"], "correct": 0}, {"question": "Quels sont les synonymes ?", "options": ["Argument et Paramètre", "Variable et Fonction", "Variable et Argument"], "correct": 0}, {"question": "Quelle est la commande pour retourner une valeur à la fin d'une fonction ?", "options": ["return", "print", "end"], "correct": 0}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

Lis le code ci-dessous, puis réponds au questionnaire suivant :

```python
def add(first, second):
    new = first + second
    return new

test1 = 3
test2 = 4

add(test1, test2)
```

{% capture quiz_data %}
[{"question": "\"add\" est :", "options": ["une fonction", "un argument/un paramètre", "une variable", "peut être considéré comme une variable locale"], "correct": 0}, {"question": "\"first\" est :", "options": ["une fonction", "un argument/un paramètre", "une variable", "peut être considéré comme une variable locale"], "correct": [1, 3]}, {"question": "\"new\" est :", "options": ["une fonction", "un argument/un paramètre", "une variable globale", "une variable locale"], "correct": 3}, {"question": "\"test1\" est :", "options": ["une variable locale", "une variable globale", "une fonction", "un argument"], "correct": 1}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## Ressources

**Une bonne explication sur les fonctions en Python (en français)**

[https://courspython.com/fonctions.html](https://courspython.com/fonctions.html)
{:.alert-info}

**Une bonne ressource sur les fonctions lambda en Python (en anglais)**

[https://www.youtube.com/watch?v=hYzwCsKGRrg](https://www.youtube.com/watch?v=hYzwCsKGRrg)
{:.alert-info}

**Un cheatsheet très complet sur les fonctions python**

[https://github.com/ehmatthes/pcc/releases/download/v1.0.0/beginners_python_cheat_sheet_pcc_functions.pdf](https://github.com/ehmatthes/pcc/releases/download/v1.0.0/beginners_python_cheat_sheet_pcc_functions.pdf)
{:.alert-info}

## Challenge

Il fait beau, le soleil brille, les oiseaux gazouillent. Tu aperçois un groupe de collègues statisticiens qui se dirigent résolument vers ton bureau. Ils ont l'air abattu. Que leur est-il arrivé ?

Quel est leur problème ? Ils veulent apprendre à programmer en Python. Ils suivent un cours en ligne, mais ils ont du mal depuis le début.

Tu décides gentiment de les aider. Mais avant de te faire une confiance aveugle, ils décident de te lancer un défi qui consiste à réaliser toutes les missions contenues dans ce notebook : [3.2 Python - Functions Helping statisticians Part 1](https://colab.research.google.com/github/simplonco/data-3-2-python-functions-helping-statisticians-part-1/blob/main/challenge.ipynb)

Tu dois créer une copie du notebook et réaliser les missions qu'il contient.

Tu trouveras aussi tous les exercices du notebook ci-dessous.

### Mission 1

Crée une fonction qui retourne simplement la chaîne de caractères `"Hello Python"`.

### Mission 2

Crée une fonction qui prend 2 nombres en paramètres et retourne un booléen qui indique s'ils sont égaux ou non.

### Mission 3

Crée une fonction qui prend un nombre en paramètre et retourne les 10 premiers multiples de ce nombre, sous forme de liste.

Par exemple : `2` → `[2, 4, 6, 8, 10, 12, 14, 16, 18, 20]`

### Mission 4

Crée une fonction qui prend une chaîne de caractères en entrée et ne retourne que ses voyelles, en conservant les majuscules et les minuscules. On considère ici que `y` est une voyelle.

Par exemple :
- `"Antidisestablishmentarianism"` → `"Aiieaieaiai"`
- `"TO BE OR NOT TO BE"` → `"OEOOOE"`

### Mission 5

Crée une fonction qui prend 2 nombres en paramètres et retourne le résultat de la division du premier par le second.  
Teste si le dénominateur est égal à 0 : dans ce cas, affiche le message `"You can't divide by zero"`.

### Mission 6

Choisis d'abord deux opérations arithmétiques (comme `+`, `-`, `*` ou `/`).  
Crée ensuite une fonction qui prend 3 nombres en paramètres et qui :
- effectue ces deux opérations ;
- affiche un message qui indique si le résultat est positif, négatif ou nul ;
- retourne le résultat.

Si une division par zéro est tentée, affiche un message d'erreur.

Exemple avec une multiplication puis une addition : l'appel avec `0, 32, 2` calcule `(0 * 32) + 2`, affiche `"Positive result"` et retourne `2`.

Exemple avec une division puis une addition : l'appel avec `21, 0, 3` tente de calculer `(21 / 0) + 3` et affiche `"Divide-by-zero error"`.

### Mission 7

Crée une fonction qui prend en paramètre un nombre correspondant à un salaire brut et retourne le salaire net d'un cadre.  
Tu peux choisir le montant des cotisations à déduire, ou t'appuyer sur l'exemple de ton pays.

### Mission 8

Crée une fonction qui permet d'échanger les valeurs de deux variables : par exemple, si la variable `A` vaut 1 et la variable `B` vaut 2, après avoir appliqué la fonction, `A` vaut 2 et `B` vaut 1.

### Critères de réussite

* Toutes les missions sont correctement codées et testées.

---

[Voir la solution](solution){:.alert-info}
