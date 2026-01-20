# 🧠 LeetCode – Two Pointers Cheat Sheet

## 🎯 Objectif

Maîtriser la logique **Two Pointers** pour résoudre efficacement des problèmes sur :

* tableaux
* strings
* sous-tableaux
* fenêtres

---

## 🔑 Principe fondamental

> **Utiliser deux indices qui se déplacent selon une règle claire pour réduire la complexité.**

Au lieu de tester toutes les paires (O(n²)) → **parcours linéaire O(n)**.

---

## 👆 Types de Two Pointers

### 1️⃣ Pointeurs opposés (gauche / droite)

Utilisé quand :

* tableau trié
* recherche de paire
* palindrome

```python
l, r = 0, len(nums) - 1
while l < r:
    if condition:
        l += 1
    else:
        r -= 1
```

---

### 2️⃣ Pointeurs même direction (lent / rapide)

Utilisé pour :

* suppression d’éléments
* doublons
* compression in-place

```python
slow = 0
for fast in range(len(nums)):
    if condition:
        nums[slow] = nums[fast]
        slow += 1
```

---

## 🚨 Réflexe LeetCode

> Dès que tu vois :

* tableau trié
* paire qui vérifie une condition
* suppression sans mémoire extra

➡️ **Pense immédiatement Two Pointers**

---

## ❌ Erreurs classiques

* ❌ Modifier les deux pointeurs sans condition claire
* ❌ Oublier que le tableau est trié
* ❌ Utiliser une structure inutile (set, map)
* ❌ Incrémenter les deux pointeurs systématiquement

---

## 🧩 Cas limites

* Tableau vide
* Taille 1
* Tous les éléments identiques
* Aucun match possible

---

## 🧠 Phrase clé à mémoriser

> **Un pointeur explore, l’autre corrige.**

---

## 📌 Problèmes LeetCode typiques

* Two Sum II
* Remove Duplicates
* Valid Palindrome
* Container With Most Water
* Move Zeroes

---

## ✅ Résumé express

```text
Tableau trié → Two Pointers
In-place → Slow / Fast
O(n²) évitable → Two Pointers
```

