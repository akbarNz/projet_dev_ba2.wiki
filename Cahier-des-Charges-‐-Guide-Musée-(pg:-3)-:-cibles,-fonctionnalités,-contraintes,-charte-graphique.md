# 5. Cible / Utilisateurs
Madame Artéphile est l'unique utilisatrice directe du programme. Ses invités bénéficieront indirectement du système lors des visites privées organisées par la cliente.
# 6. Demandes fonctionnelles

## Collections

Une **collection** est un ensemble d'œuvres. On distingue deux types de collections :

1. **Collection globale** :  
   Représente l’ensemble des œuvres possédées par Madame Artéphile. Cette collection est créée à partir d'un fichier contenant les informations sur les œuvres et leurs artistes.

2. **Collection temporaire** :  
   Une collection dédiée à une exposition limitée dans le temps. Elle est dérivée de la collection globale à partir des critères définis par le thème de l'exposition.

### Caractéristiques des Œuvres

- Une œuvre n'existe qu'une seule fois dans la collection.  
- Chaque œuvre est associée à un artiste, qui doit exister ou être créé avant l’ajout de l’œuvre.

---

## Expositions

Une **exposition** est définie par :

- Un **nom**.
- Un **thème**, basé sur des critères comme les artistes ou les courants artistiques.
- Une **durée**, qui limite la période de présentation.
- Une **collection temporaire**, composée des œuvres sélectionnées de la collection globale en fonction du thème.

---
Voici la section ajoutée :

---

## Gestionnaire

La **gestionnaire**, Madame Artéphile, est responsable de :

- La **gestion de la collection globale**, comprenant toutes les œuvres de sa collection personnelle.  
- La **gestion de la liste des artistes**, en veillant à ce que chaque artiste ait une identité unique et soit associé à ses œuvres.  
- La **gestion des expositions**, incluant la création et l’organisation des collections temporaires liées aux thèmes définis.

Madame Artéphile joue un rôle central dans la supervision et l’organisation de toutes les activités liées à sa collection et à ses événements artistiques.
## Gestion des Artistes

- La liste des artistes comprend tous les artistes ayant une ou plusieurs œuvres dans la collection globale.
- Un artiste est unique dans cette liste ; lors de l’ajout d'une œuvre, l’identité de l’artiste est vérifiée. Si l’artiste n'existe pas, il est créé.

---

## Règles de Gestion

1. Une œuvre n'existe pas en dehors d’une collection.  
   La suppression d’une collection entraîne la suppression de toutes les œuvres qu’elle contient.

2. Un artiste n'existe pas en dehors de la liste des artistes.  
   La suppression de cette liste supprime tous les artistes.

3. Un artiste ne peut être supprimé que s'il ne possède plus d'œuvres dans la collection (toutes ses œuvres doivent avoir été supprimées au préalable).

# 7. Contraintes
- Simplicité d'utilisation avec une interface intuitive.- Fonctionnement hors ligne sans dépendance à Internet.- Compatibilité multiplateforme (Windows et macOS).- Performance optimale pour une grande collection d’œuvres.
# 8. Charte graphique / ergonomie
Uniquement en python pas d'interface graphique extérieure utilisable par n'importe qui qui ne sait pas coder
