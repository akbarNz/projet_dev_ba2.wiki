Classe Artiste
_convertir_date(date_str)
Description
Convertit une chaîne de caractères en un objet datetime.

Préconditions (PRE)

date_str : chaîne de caractères au format AAAA-MM-JJ.
Postconditions (POST)

Retourne un objet datetime si la chaîne est au format valide.
Retourne None si le format est invalide.
Exceptions (RAISES)

Affiche un message d'erreur si le format est incorrect.
__str__()
Description
Génère une représentation textuelle de l'artiste.

Préconditions (PRE)

Aucune condition préalable.
Postconditions (POST)

Retourne une chaîne contenant le nom de l'artiste et une brève biographie.

Classe Collection
ajouter_oeuvre(oeuvre)
Description
Ajoute une œuvre à la collection.

Préconditions (PRE)

oeuvre : instance de la classe Oeuvre.
Postconditions (POST)

Ajoute l'œuvre spécifiée à la liste des œuvres de la collection.

__str__()
Description
Génère une représentation textuelle de la collection.

Préconditions (PRE)

Aucune condition préalable.
Postconditions (POST)

Retourne une chaîne contenant le nom de la collection et les titres des œuvres qu'elle contient.

Fonction trouver_artiste_par_nom
trouver_artiste_par_nom(artistes, identite)
Description
Recherche un artiste dans une liste par son nom complet.

Préconditions (PRE)

artistes : liste d'instances de la classe Artiste.
identite : chaîne de caractères représentant le nom complet de l'artiste.
Postconditions (POST)

Retourne l'instance de l'artiste si trouvé.
Retourne None si aucun artiste correspondant n'est trouvé.
