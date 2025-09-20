Ce dépôt contient **trois scripts Python** qui démontrent comment :
1. Ouvrir un fichier en différents modes (lecture, écriture, ajout),
2. Lire le contenu d’un fichier (entier, par ligne, avec boucle),
3. Vérifier les propriétés d’un fichier ouvert (état, mode, chemin).

---

## 🗂️ Contenu du dépôt

- `Ouvrir un fichier.py` : montre comment ouvrir un fichier en mode lecture (`'r'`), écriture (`'w'`) et ajout (`'a'`). fileciteturn0file2  
- `Lire un fichier.py` : illustre plusieurs méthodes de lecture (`read()`, `readlines()`, `readline()`) et comment boucler sur les lignes d’un fichier. fileciteturn0file1  
- `Vérifier les propriétés d'un fichier.py` : permet de vérifier les attributs d’un fichier ouvert (`closed`, `mode`, `name`). fileciteturn0file0

---

## 🔧 Pré-requis

- Python 3.7+
- Un fichier texte accessible (exemple : `C:\\Users\\Thibh\\Desktop\\Udemy.txt`).  
⚠️ Adapter le chemin en fonction de votre système.

---

## 🧩 Détails par script

### 1) Ouvrir un fichier
Fichier : **Ouvrir un fichier.py**  
Exemple :
```python
# Lecture
f = open(chemin, 'r')
# Écriture (écrase si existant)
f = open(chemin, 'w')
# Ajout (ajoute à la fin)
f = open(chemin, 'a')
