# 🧠 LeetCode – Jump Game & Greedy de Portée

## 🎯 Objectif

Apprendre à **reconnaître et résoudre** les exercices LeetCode de type :

* Jump Game
* portée maximale
* reachability
* optimisation du nombre de sauts

Ces problèmes reposent presque toujours sur un **raisonnement glouton (greedy)**.

---

## 🔑 Idée centrale (À RETENIR ABSOLUMENT)

> **On ne choisit pas des sauts précis, on étend une portée atteignable.**

Le problème n’est **pas** :

> « Où dois-je sauter ? »

Mais :

> **« Jusqu’où puis-je garantir que je peux aller ? »**

---

## 🧠 Modèle mental correct

* Le tableau représente un **chemin**
* À chaque instant, tu contrôles une **zone atteignable** `[0 … portée]`
* Tant que tu restes dans cette zone, tout va bien
* Si tu arrives sur un index **hors de la zone → échec immédiat**

---

## 🚨 Réflexe LeetCode (très important)

> Dès que tu vois :

* `nums[i] = distance maximale`
* "peut-on atteindre la fin ?"
* "nombre minimum de sauts"

➡️ **Pense immédiatement : portée maximale (greedy)**

---

## 📐 Invariant fondamental

> **À l’index `i`, tous les indices ≤ `farthest` sont atteignables.**

Règle critique :

```python
if i > farthest:
    échec
```

Si cette condition arrive → aucune solution possible.

---

## 🔁 Jump Game I – Astuce clé

Objectif : **savoir si on peut atteindre la fin**.

Logique :

* On parcourt le tableau
* On met à jour la portée maximale
* On vérifie qu’on ne sort jamais de la portée

Phrase clé :

> **Si je peux toujours rester dans la portée, alors je peux atteindre la fin.**

---

## 🔢 Jump Game II – Astuce clé

Objectif : **nombre minimum de sauts**.

Logique :

* Chaque saut correspond à une **couche (layer)**
* On explore toute la portée actuelle
* On choisit le saut qui étend la portée le plus loin

Phrase clé :

> **Je retarde le saut jusqu’à avoir exploré toute la portée actuelle.**

---

## 🧭 Image mentale à utiliser

Imagine une **lampe torche** :

* La lumière éclaire jusqu’à `farthest`
* Chaque case éclairée peut étendre la lumière
* Si tu avances dans le noir → impossible

---

## ❌ Erreurs classiques à éviter

* ❌ Simuler des sauts exacts
* ❌ Choisir un chemin précis
* ❌ Revenir en arrière
* ❌ Gérer des cas pair / impair
* ❌ Utiliser DP ou BFS inutilement

---

## 🧩 Cas limites à toujours vérifier

* Tableau de taille 1
* `nums[0] == 0`
* Zéros au milieu du tableau
* Très grands sauts

---

## 🧠 Phrase clé finale à mémoriser

> **Je ne saute pas, j’étends une portée.**

---

## 🧪 Checklist mentale avant de coder

* Est-ce un problème de reachability ?
* Puis-je raisonner en portée maximale ?
* Est-ce qu’un invariant global suffit ?
* Puis-je résoudre en un seul passage ?

👉 Si oui → **Greedy de portée**

---

## 📌 Problèmes LeetCode similaires

* Jump Game I / II
* Interval Coverage
* Scheduling glouton
* Reach end problems
* Greedy range expansion

---

## ✅ Résumé express

```text
Ne choisis pas un saut
Étends une portée
Vérifie l’invariant
Résous en O(n)
```

---

**À relire avant chaque exercice de type Jump Game.**
