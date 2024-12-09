### Méthodes de gestion des données et des objets

#### _convertir_date(self, date_str)
Convertit une chaîne de caractères en un objet datetime.

- **Préconditions :**
  - `date_str` (str) : La date au format `"AAAA-MM-JJ"`.

- **Postconditions :**
  - Retourne un objet `datetime` si le format est correct.
  - Retourne `None` si le format est invalide.

- **Exceptions :**
  - Affiche un message d'erreur si le format est incorrect.

---

#### ajouter_oeuvre(self, oeuvre)
Ajoute une œuvre à la collection.

- **Préconditions :**
  - `oeuvre` (Oeuvre) : L'instance de l'œuvre à ajouter.

- **Postconditions :**
  - Ajoute l'œuvre à la liste des œuvres de la collection.

- **Exceptions :**
  - Ne lève aucune exception explicitement.

---

#### trouver_artiste_par_nom(artistes, identite)
Recherche un artiste dans une liste par son nom complet.

- **Préconditions :**
  - `artistes` (list) : La liste des instances d'`Artiste`.
  - `identite` (str) : Le nom complet de l'artiste recherché.

- **Postconditions :**
  - Retourne l'instance de l'artiste si trouvé, sinon `None`.

- **Exceptions :**
  - Ne lève aucune exception explicitement.

---

#### charger_donnees(fichier)
Charge les données à partir d'un fichier JSON et retourne des objets `Artiste`, `Oeuvre`, et `Collection`.

- **Préconditions :**
  - `fichier` : Doit être une chaîne de caractères représentant un chemin valide vers un fichier JSON.
  - Le fichier doit contenir les clés suivantes : `"artistes"`, `"oeuvres"`, `"collections"`.

- **Postconditions :**
  - Retourne un tuple contenant trois listes :
    - Une liste d'objets `Artiste`.
    - Une liste d'objets `Oeuvre`, liés aux artistes.
    - Une liste d'objets `Collection`, liées aux œuvres.

- **Exceptions :**
  - `FileNotFoundError` : Si le fichier n'est pas trouvé, retourne `([], [], [])`.

---

#### gerer_collection(artistes, oeuvres, collections)
Gère une collection existante ou en crée une nouvelle, puis permet l’ajout interactif d’œuvres à cette collection.

- **Préconditions :**
  - `artistes` (list) : Liste des instances d'`Artiste`.
  - `oeuvres` (list) : Liste des instances d'`Oeuvre`.
  - `collections` (list) : Liste des instances de `Collection`.

- **Postconditions :**
  - Si une collection portant le nom donné existe, elle est affichée et peut être modifiée.
  - Si une collection portant le nom donné n'existe pas, elle est créée et ajoutée à la liste des collections.
  - Les œuvres sélectionnées sont ajoutées à la collection.

- **Exceptions :**
  - `AttributeError` : Peut être levée si la méthode `ajouter_oeuvre` n’est pas définie correctement sur l’objet `Collection`.
  - `ValueError` : Levée si une entrée utilisateur est invalide.
