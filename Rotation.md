# 🧠 LeetCode – Rotation & Modulo Cheat Sheet

## 🎯 Objectif

Mémoriser la **logique clé** derrière les problèmes LeetCode impliquant :

* rotations
* tableaux circulaires
* index qui « bouclent »
* déplacements répétés

---

## 🔑 Principe fondamental (À RETENIR ABSOLUMENT)

> **Une opération répétée `n` fois sur une structure de taille `n` ne change rien.**

Donc :

```python
k = k % n
```

👉 On supprime les **tours complets**
👉 On garde uniquement le **déplacement utile**

---

## 🔄 Intuition mentale (obligatoire)

### Image mentale : le cercle

* Le tableau est un **cercle**
* Avancer de `n` pas = revenir au point de départ
* Avancer de `k` pas = avancer de `k % n` pas

Exemple :

```
n = 7, k = 10
10 = 7 + 3
→ k % n = 3
```

---

## 🚨 Réflexe LeetCode (règle universelle)

> Dès que tu vois :

* rotation
* circular array
* wrap-around
* cycle
* déplacement répété
* index après k pas

➡️ **Écris immédiatement :**

```python
k %= n
```

---

## 📍 Gestion des index (très fréquent)

### Calcul d’un nouvel index

```python
new_index = (i + k) % n
```

Garantit :

* index valide
* aucun dépassement
* logique circulaire correcte

---

## 🔁 Rotation de tableau – Méthode standard

### Triple reverse (O(n) temps, O(1) mémoire)

```python
def rotate(nums, k):
    n = len(nums)
    k %= n

    def reverse(l, r):
        while l < r:
            nums[l], nums[r] = nums[r], nums[l]
            l += 1
            r -= 1

    reverse(0, n - 1)
    reverse(0, k - 1)
    reverse(k, n - 1)
```

---

## ❌ Erreurs classiques à éviter

* ❌ Convertir le tableau en nombre (`sum = sum*10 + nums[i]`)
* ❌ Gérer séparément les cas pair / impair
* ❌ Oublier `k % n`
* ❌ Penser que `k` grand = problème compliqué
* ❌ Modifier le tableau avant d’avoir réduit `k`

---

## 🧩 Cas limites à toujours vérifier

* `k == 0`
* `k % n == 0`
* `n == 1`
* `k > n`
* `k` très grand (`10^9`)

---

## 🧠 Phrase clé à mémoriser

> **Le modulo élimine les tours complets et conserve uniquement le déplacement utile.**

---

## 🧪 Mini check mental (avant de coder)

* Ai-je une structure finie ?
* Puis-je revenir au point de départ ?
* Y a-t-il une répétition cyclique ?
* Est-ce que `k` peut être > `n` ?

👉 Si OUI → **modulo obligatoire**

---

## 📌 Problèmes LeetCode typiques concernés

* Rotate Array
* Circular Array Loop
* Jump Game (variantes)
* Cyclic Replacement
* Buffer circulaire
* Scheduling / Time slots
* Hashing par buckets

---

## ✅ Résumé express

```text
Rotation = cycle
Cycle = répétition
Répétition = modulo
```

---

**À relire avant chaque problème de rotation.**

