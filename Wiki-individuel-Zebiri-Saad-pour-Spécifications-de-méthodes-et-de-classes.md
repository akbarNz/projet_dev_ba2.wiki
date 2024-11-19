class Collection:

    def __init__(self, nom):
    """
        Initialise une collection avec un nom et une liste vide d'œuvres.

        Parametres:
        nom (str): Le nom de la collection.

        Return:
        None

        Raises:
        ValueError: Si le nom est vide ou non valide.
    """

class Exposition:

    def __str__(self):
    """
        Présente l'exposition avec une phrase claire 

        Return:
        str: Une chaîne de caractères contenant le nom de l'exposition, les dates de début et de fin, 
             et le nom de la collection associée.
    """

class Oeuvre:
    
    def __str__(self):
    """
        Présente l'œuvre pour qu'on sache de quoi il s'agit.

        Return:
        str: Une chaîne de caractères contenant le titre, l'artiste associé (ou "Inconnu" si aucun artiste), 
             et la description de l'œuvre.
    """

creer_ou_trouver_artiste dans main_interface.py :

    
    def creer_ou_trouver_artiste(artistes):
    """
        Recherche un artiste dans une liste existante ou propose de le créer.

        Parametres:
        artistes (list): La liste des instances existantes d'Artiste.

        Return:
        Artiste or None: L'instance de l'artiste trouvée ou créée, sinon None si l'utilisateur annule.

        Raises:
        None
    """

trouver_oeuvre_par_titre fonction global dans art_management.py : 

    def trouver_oeuvre_par_titre(oeuvres, titre):
    """
        Recherche une œuvre dans une liste par son titre.

        Parametres:
        oeuvres (list): La liste des instances d'Oeuvre.
        titre (str): Le titre de l'œuvre recherchée.

        Return:
        Oeuvre or None: L'œuvre trouvée ou None si aucune œuvre ne correspond.

        Raises:
        None
    """

