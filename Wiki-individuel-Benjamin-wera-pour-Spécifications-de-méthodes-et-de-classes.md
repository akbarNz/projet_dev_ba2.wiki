
    def _convertir_date(self, date_str):
...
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
        - Return L'instance de l'artiste si trouvé, sinon None.

        RAISES:
        - Ne lève aucune exception explicitement.
        """


def charger_donnees(fichier):
    """
    Charge les données à partir d'un fichier JSON et retourne des objets Artiste, Oeuvre, et Collection.

    PRE :
    - `fichier` doit être une chaîne de caractères représentant un chemin valide vers un fichier JSON.
    - Le fichier doit contenir les clés suivantes : "artistes", "oeuvres", "collections".

    POST : Retourne un tuple contenant trois listes :
        - Une liste d'objets Artiste.
        - Une liste d'objets Oeuvre, liés aux artistes.
        - Une liste d'objets Collection, liées aux œuvres.

    RAISES :
    - FileNotFoundError : Si le fichier n'est pas trouvé, retourne `([], [], [])`.
    - json.JSONDecodeError : Si le fichier n'est pas un JSON valide, une exception peut être levée.
    - KeyError : Si des clés attendues manquent dans le fichier JSON, une exception peut être levée.
    - AttributeError : Si les méthodes `from_dict` des classes concernées ne sont pas définies correctement.
    """
