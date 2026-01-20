# 🧠 LeetCode – Hash Map & Frequency Cheat Sheet

## 🎯 Objectif

Identifier quand utiliser une **Hash Map (dict)** pour résoudre :

* comptage
* recherche rapide
* relations valeur → index

---

## 🔑 Principe fondamental

> **Échanger de la mémoire contre du temps.**

* Recherche O(1)
* Comptage instantané
* Évite les doubles boucles

---

## 📦 Cas d’utilisation typiques

Utilise un dictionnaire quand tu vois :

* "combien de fois"
* "déjà vu"
* "première occurrence"
* "fréquence"
* "pair / complément"

---

## 🧮 Comptage de fréquence

```python
freq = {}
for x in nums:
    freq[x] = freq.get(x, 0) + 1
```

Ou plus court :

```python
from collections import Counter
freq = Counter(nums)
```

---

## 🎯 Recherche de complément (Two Sum)

```python
seen = {}
for i, x in enumerate(nums):
    if target - x in seen:
        return [seen[target - x], i]
    seen[x] = i
```

---

## 🚨 Réflexe LeetCode

> Dès que tu vois :

* lookup rapide
* éviter O(n²)
* relation élément → info

➡️ **Hash Map immédiat**

---

## ❌ Erreurs classiques

* ❌ Réinitialiser le dictionnaire dans la boucle
* ❌ Oublier `.get(key, 0)`
* ❌ Utiliser une liste à la place
* ❌ Modifier le dict pendant l’itération

---

## 🧩 Cas limites

* Élément unique
* Tous identiques
* Aucun match
* Valeurs négatives

---

## 🧠 Phrase clé à mémoriser

> **Si tu comptes ou cherches vite → Hash Map.**

---

## 📌 Problèmes LeetCode typiques

* Two Sum
* Majority Element
* First Unique Character
* Valid Anagram
* Subarray Sum Equals K

---

## ✅ Résumé express

```text
Recherche rapide → dict
Comptage → dict / Counter
O(n²) → O(n)
```

