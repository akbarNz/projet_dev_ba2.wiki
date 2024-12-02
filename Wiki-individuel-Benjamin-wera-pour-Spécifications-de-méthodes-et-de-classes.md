class Artiste:
    ...

    def _convertir_date(self, date_str):
        """
        Convertit une chaîne de caractères en un objet datetime.

        PRE:
        - date_str (str): La date en format "AAAA-MM-JJ".

        POST:
        - datetime or None: La date convertie en objet datetime si le format est correct.
        - None si le format est invalide.

        RAISES:
        - Affiche un message d'erreur si le format est incorrect.
        """

    def __str__(self):
        """
        Génère une représentation textuelle de l'artiste.

        PRE:
        - Aucune condition préalable.

        POST:
        - str: Une chaîne de caractères avec le nom de l'artiste et une brève biographie.

        RAISES:
        - Ne lève aucune exception explicitement.
        """

class Collection:
    ...

    def ajouter_oeuvre(self, oeuvre):
        """
        Ajoute une œuvre à la collection.

        PRE:
        - oeuvre (Oeuvre): L'instance de l'œuvre à ajouter.

        POST:
        - None: Ajoute l'œuvre à la liste des œuvres de la collection.

        RAISES:
        - Ne lève aucune exception explicitement.
        """

    def __str__(self):
        """
        Génère une représentation textuelle de la collection et liste les œuvres contenues.

        PRE:
        - Aucune condition préalable.

        POST:
        - str: Une chaîne de caractères décrivant le nom de la collection et les titres des œuvres qu'elle contient.

        RAISES:
        - Ne lève aucune exception explicitement.
        """

    def trouver_artiste_par_nom(artistes, identite):
        """
        Recherche un artiste dans une liste par son nom complet.

        PRE:
        - artistes (list): La liste des instances d'Artiste.
        - identite (str): Le nom complet de l'artiste recherché.

        POST:
        - Artiste or None: L'instance de l'artiste si trouvé, sinon None.

        RAISES:
        - Ne lève aucune exception explicitement.
        """
