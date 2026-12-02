---
title: "3.2 Python - Functions - Helping Statisticians - Part 1 - Solution"
description: "Apprends à utiliser les fonctions intégrées de Python, à créer tes propres fonctions, à gérer leurs arguments et à contrôler ce qu'elles retournent."
show_toc: true
parent: "3.2 Python - Functions - Helping Statisticians - Part 1"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-3-2-python-functions-helping-statisticians-part-1/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## Mission 1

> Crée une fonction qui retourne simplement la chaîne de caractères `"Hello Python"`.

```python
def hello_python():
    return "Hello Python"

print(hello_python())   # Hello Python
```

## Mission 2

> Crée une fonction qui prend 2 nombres en paramètres et retourne un booléen qui indique s'ils sont égaux ou non.

```python
def are_equal(a, b):
    return a == b

print(are_equal(2, 3))   # False
print(are_equal(5, 5))   # True
```

L'expression `a == b` vaut déjà `True` ou `False` : inutile d'écrire un `if`, on peut la retourner directement.

## Mission 3

> Crée une fonction qui prend un nombre en paramètre et retourne les 10 premiers multiples de ce nombre, sous forme de liste.
>
> Par exemple : `2` → `[2, 4, 6, 8, 10, 12, 14, 16, 18, 20]`

```python
def first_ten_multiples(number):
    multiples = []
    for i in range(1, 11):
        multiples.append(number * i)
    return multiples

print(first_ten_multiples(2))   # [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
print(first_ten_multiples(7))   # [7, 14, 21, 28, 35, 42, 49, 56, 63, 70]
```

On part d'une liste vide et on y ajoute chaque multiple avec `append()`. La fonction **retourne** la liste au lieu de l'afficher : on pourra donc la réutiliser ailleurs dans le programme.

## Mission 4

> Crée une fonction qui prend une chaîne de caractères en entrée et ne retourne que ses voyelles, en conservant les majuscules et les minuscules. On considère ici que `y` est une voyelle.
>
> Par exemple :
> - `"Antidisestablishmentarianism"` → `"Aiieaieaiai"`
> - `"TO BE OR NOT TO BE"` → `"OEOOOE"`

```python
def vowels_only(text):
    vowels = ""
    for letter in text:
        if letter.lower() in "aeiouy":
            vowels += letter
    return vowels

print(vowels_only("Antidisestablishmentarianism"))   # Aiieaieaiai
print(vowels_only("TO BE OR NOT TO BE"))             # OEOOOE
```

`letter.lower()` sert seulement au test : on compare la lettre en minuscule à la liste des voyelles, mais on ajoute la lettre d'origine au résultat, ce qui conserve sa casse.

## Mission 5

> Crée une fonction qui prend 2 nombres en paramètres et retourne le résultat de la division du premier par le second.  
> Teste si le dénominateur est égal à 0 : dans ce cas, affiche le message `"You can't divide by zero"`.

```python
def division(numerator, denominator):
    if denominator == 0:
        print("You can't divide by zero")
    else:
        return numerator / denominator

print(division(6, 3))   # 2.0
division(6, 0)          # affiche : You can't divide by zero
```

Quand le dénominateur vaut 0, la fonction affiche le message et ne retourne rien : son résultat vaut alors `None`.

## Mission 6

> Choisis d'abord deux opérations arithmétiques (comme `+`, `-`, `*` ou `/`).  
> Crée ensuite une fonction qui prend 3 nombres en paramètres et qui :
> - effectue ces deux opérations ;
> - affiche un message qui indique si le résultat est positif, négatif ou nul ;
> - retourne le résultat.
>
> Si une division par zéro est tentée, affiche un message d'erreur.

```python
# Opérations choisies : une division puis une addition -> (a / b) + c
def divide_then_add(a, b, c):
    if b == 0:
        print("Divide-by-zero error")
    else:
        result = a / b + c
        if result > 0:
            print("Positive result")
        elif result < 0:
            print("Negative result")
        else:
            print("Zero result")
        return result

print(divide_then_add(0, 32, 2))    # affiche Positive result, puis 2.0
print(divide_then_add(10, 2, -5))   # affiche Zero result, puis 0.0
print(divide_then_add(-9, 3, 1))    # affiche Negative result, puis -2.0
divide_then_add(21, 0, 3)           # affiche : Divide-by-zero error
```

On teste le dénominateur **avant** de calculer : `a / b` avec `b` égal à 0 provoquerait une erreur `ZeroDivisionError`. Avec une multiplication puis une addition, il n'y aurait pas de division, donc pas de cas d'erreur à gérer.

## Mission 7

> Crée une fonction qui prend en paramètre un nombre correspondant à un salaire brut et retourne le salaire net d'un cadre.  
> Tu peux choisir le montant des cotisations à déduire, ou t'appuyer sur l'exemple de ton pays.

```python
def net_salary_executive(gross_salary):
    deduction_rate = 0.25   # 25 % de cotisations salariales
    return gross_salary * (1 - deduction_rate)

print(net_salary_executive(4000))   # 3000.0
print(net_salary_executive(2500))   # 1875.0
```

Le taux de 25 % est un choix : en France, on estime souvent que les cotisations salariales d'un cadre représentent environ 25 % du brut. Tu peux utiliser un autre taux.

## Mission 8

> Crée une fonction qui permet d'échanger les valeurs de deux variables : par exemple, si la variable `A` vaut 1 et la variable `B` vaut 2, après avoir appliqué la fonction, `A` vaut 2 et `B` vaut 1.

```python
def swap(a, b):
    return b, a

A = 1
B = 2
A, B = swap(A, B)
print(A, B)   # 2 1
```

Les paramètres `a` et `b` sont des variables locales : les échanger à l'intérieur de la fonction ne change pas `A` et `B`. La fonction retourne donc les deux valeurs dans l'ordre inverse, et c'est l'affectation `A, B = swap(A, B)` qui modifie les variables.
