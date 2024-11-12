Classe Artiste
Méthode : ajouter_oeuvre

Description : Cette méthode ajoute une œuvre à la liste des œuvres associée à l'artiste actuel. Elle vérifie si l'œuvre existe déjà dans la liste pour éviter les doublons.
Signature : def ajouter_oeuvre(self, oeuvre: Oeuvre) -> None
Paramètres :
oeuvre : Une instance de la classe Oeuvre à ajouter.
Exceptions :
ValueError si l'œuvre est déjà associée à cet artiste.
Retour : Aucun retour.
Méthode : retirer_oeuvre

Description : Cette méthode retire une œuvre de la liste des œuvres de l'artiste. Elle vérifie si l'œuvre est bien dans la liste avant de la retirer pour éviter des erreurs.
Signature : def retirer_oeuvre(self, oeuvre: Oeuvre) -> None
Paramètres :
oeuvre : Une instance de la classe Oeuvre à retirer.
Exceptions :
ValueError si l'œuvre n'est pas trouvée dans la liste des œuvres de l'artiste.
Retour : Aucun retour.
Méthode : nombre_oeuvres

Description : Cette méthode retourne le nombre total d'œuvres créées par cet artiste. Elle utilise un simple comptage sur la liste oeuvres.
Signature : def nombre_oeuvres(self) -> int
Exceptions : Aucune exception n’est attendue dans cette méthode.
Retour : Le nombre d'œuvres créées par l'artiste (entier).
Classe Collection
Méthode : rechercher_oeuvre

Description : Cette méthode cherche une œuvre par son titre dans la collection actuelle. Elle retourne l'œuvre si elle est trouvée, sinon, elle déclenche une exception.
Signature : def rechercher_oeuvre(self, titre: str) -> Oeuvre
Paramètres :
titre : Le titre de l'œuvre à rechercher dans la collection.
Exceptions :
LookupError si aucune œuvre avec le titre donné n'est trouvée.
Retour : Une instance de la classe Oeuvre correspondant au titre recherché.
Méthode : supprimer_oeuvre

Description : Cette méthode supprime une œuvre de la collection si elle est présente. Elle renvoie une exception si l'œuvre n'existe pas dans la collection, pour éviter les suppressions accidentelles.
Signature : def supprimer_oeuvre(self, oeuvre: Oeuvre) -> None
Paramètres :
oeuvre : Une instance de la classe Oeuvre à supprimer.
Exceptions :
ValueError si l'œuvre n'est pas trouvée dans la collection.
Retour : Aucun retour.