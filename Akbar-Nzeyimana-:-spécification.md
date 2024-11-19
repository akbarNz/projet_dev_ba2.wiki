# class Collection

### `creer_sous_collection`

**Description**  
Cette méthode permet de créer une sous-collection d'œuvres d'art en fonction des critères spécifiés.

**Signature**  
```python
def creer_sous_collection(self, nom, artiste=[], annee_oeuvre='', courant=''):
```

---

#### **Paramètres**

| Nom            | Type      | Description                                                                 |
|-----------------|-----------|-----------------------------------------------------------------------------|
| `nom`          | `str`     | Nom de la sous-collection.                                                  |
| `artiste`      | `list`    | Liste des noms d'artistes à inclure dans la sous-collection (par défaut : `[]`). |
| `annee_oeuvre` | `str`     | Année de création des œuvres à inclure dans la sous-collection (par défaut : `''`). |
| `courant`      | `str`     | Courant artistique des œuvres à inclure dans la sous-collection (par défaut : `''`). |

---

#### **Retour**

- **Type** : `Collection`  
  - Une instance représentant la sous-collection d'œuvres correspondant aux critères.
  - Si aucun critère n'est spécifié ou aucune œuvre ne correspond, la collection globale est retournée.

---

#### **Exemple d'utilisation**
```python
# Création d'une sous-collection basée sur le courant artistique "Impressionnisme"
sous_collection = collection.creer_sous_collection(
    nom="Impressionnisme",
    courant="Impressionnisme"
)

# Création d'une sous-collection pour les œuvres de 2021
sous_collection = collection.creer_sous_collection(
    nom="Œuvres 2021",
    annee_oeuvre="2021"
)
```

--- 

Voici une version formatée pour le wiki GitHub :  

---

### `chercher_oeuvre`

**Description**  
Cette méthode permet de rechercher une œuvre d'art dans la collection en fonction de son nom.

**Signature**  
```python
def chercher_oeuvre(self, nom):
```

---

#### **Paramètres**

| Nom   | Type  | Description                     |
|-------|-------|---------------------------------|
| `nom` | `str` | Le titre de l'œuvre à rechercher. |

---

#### **Retour**

- **Type** : `Oeuvre`  
  - Retourne l'œuvre correspondante si elle est trouvée dans la collection.
  - Retourne `None` si aucune œuvre ne correspond au nom spécifié.

---

#### **Exemple d'utilisation**
```python
# Rechercher une œuvre spécifique par son titre
oeuvre = collection.chercher_oeuvre(nom="La Nuit Étoilée")

if oeuvre:
    print("Œuvre trouvée :", oeuvre)
else:
    print("Œuvre introuvable.")
```

--- 
Voici une version mise à jour avec des exemples combinant plusieurs critères et une liste d'artistes contenant deux noms :  

---

### `_chercher_oeuvres`

**Description**  
Cette méthode permet de rechercher des œuvres d'art dans la collection en fonction de critères spécifiques : année, artiste(s), et/ou courant artistique.

**Signature**  
```python
def _chercher_oeuvres(self, annee='', artiste=[], courant=''):
```

---

#### **Paramètres**

| Nom       | Type    | Description                                                                 |
|-----------|---------|-----------------------------------------------------------------------------|
| `annee`   | `str`   | L'année d'apparition des œuvres à rechercher (par défaut : `''`).           |
| `artiste` | `list`  | Liste des artistes dont on cherche les œuvres (par défaut : `[]`).          |
| `courant` | `str`   | Le courant artistique auquel appartiennent les œuvres recherchées (par défaut : `''`). |

---

#### **Retour**

- **Type** : `list`  
  - Retourne une liste contenant les œuvres correspondant aux critères spécifiés.
  - Si aucun critère ne correspond, retourne une liste vide.

---

#### **Exemple d'utilisation**
```python
# Rechercher toutes les œuvres créées en 1889 par Claude Monet et Vincent van Gogh
oeuvres_1889 = collection._chercher_oeuvres(
    annee="1889",
    artiste=["Claude Monet", "Vincent van Gogh"]
)

# Rechercher les œuvres du courant "Cubisme" créées par Pablo Picasso et Georges Braque
oeuvres_cubisme = collection._chercher_oeuvres(
    courant="Cubisme",
    artiste=["Pablo Picasso", "Georges Braque"]
)

# Rechercher les œuvres impressionnistes de 1874 par deux artistes
oeuvres_impressionnistes_1874 = collection._chercher_oeuvres(
    annee="1874",
    courant="Impressionnisme",
    artiste=["Claude Monet", "Edgar Degas"]
)

# Afficher les résultats
print("Œuvres de 1889 :", oeuvres_1889)
print("Œuvres cubistes :", oeuvres_cubisme)
print("Œuvres impressionnistes de 1874 :", oeuvres_impressionnistes_1874)
```

---
Voici une version formatée et enrichie pour le wiki GitHub :  

---

### `trier_collection`

**Description**  
Cette méthode trie la collection d'œuvres selon un ou plusieurs critères : année, courant artistique et/ou nom de l'artiste. Les œuvres de la collection sont réorganisées en fonction des critères spécifiés.

**Signature**  
```python
def trier_collection(self, annee='', courant='', nom_artiste=''):
```

---

#### **Paramètres**

| Nom           | Type  | Description                                                         |
|---------------|-------|---------------------------------------------------------------------|
| `annee`       | `str` | L'année d'apparition des œuvres à utiliser pour le tri (par défaut : `''`). |
| `courant`     | `str` | Le courant artistique à utiliser pour le tri (par défaut : `''`).   |
| `nom_artiste` | `str` | Prénom et nom de l'artiste pour trier les œuvres associées (par défaut : `''`). |

---

#### **Retour**

- **Type** : `None`  
  - La méthode ne retourne rien. La collection est triée en place selon les critères spécifiés.

---

#### **Exemple d'utilisation**
```python
# Trier la collection par année d'apparition
collection.trier_collection(annee="1889")

# Trier la collection par courant artistique
collection.trier_collection(courant="Impressionnisme")

# Trier la collection par nom d'artiste
collection.trier_collection(nom_artiste="Claude Monet")

# Trier la collection par année et courant artistique
collection.trier_collection(annee="1920", courant="Surréalisme")

# Trier la collection par année, courant artistique et nom d'artiste
collection.trier_collection(annee="1907", courant="Cubisme", nom_artiste="Pablo Picasso")
```

---

# `ListArtistes`

**Description**  
Cette classe représente la liste de tous les artistes associés à une collection d'œuvres. Elle offre des méthodes pour gérer et interagir avec ces artistes.

---

#### **Méthodes**

#### `chercher_artiste`

**Description**  
Recherche un artiste dans la liste des artistes en fonction de son prénom et de son nom.

**Signature**  
```python
def chercher_artiste(self, nom, prenom):
```

---

##### **Paramètres**

| Nom      | Type  | Description                           |
|----------|-------|---------------------------------------|
| `nom`    | `str` | Le nom de famille de l'artiste.       |
| `prenom` | `str` | Le prénom de l'artiste.               |

---

##### **Retour**

- **Type** : `Artiste`  
  - Retourne l'instance de l'artiste si trouvée dans la liste.  
  - Retourne `None` si aucun artiste ne correspond aux critères.

---

##### **Exemple d'utilisation**
```python
# Créer une instance de ListArtistes
liste_artistes = ListArtistes()

# Rechercher un artiste spécifique
artiste = liste_artistes.chercher_artiste(nom="Van Gogh", prenom="Vincent")

if artiste:
    print(f"Artiste trouvé : {artiste}")
else:
    print("Artiste introuvable.")
```

---
mise en page généré par chatGPT
