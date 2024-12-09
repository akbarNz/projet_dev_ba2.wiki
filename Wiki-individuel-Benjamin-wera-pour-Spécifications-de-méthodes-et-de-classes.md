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
