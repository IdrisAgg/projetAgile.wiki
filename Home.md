# Fonctionnalités
Il s'agit de développer une mini application pour les bibliothèques d'une ville.

## Cas d'utilisation
![cas-utilisation-i2](https://user-images.githubusercontent.com/9960873/221152348-a7c212ee-d822-4ecf-b8b5-090fa141c966.png)

### Code du diagramme produit avec [plantuml](http://www.plantuml.com/plantuml/)
<pre>
@startuml
Visiteur --> (lister des ouvrages)
(lister des ouvrages) <.. (lister des ouvrages\npar mots clés): includes
(lister des ouvrages) <.. (lister les ouvrages\nd'un auteur): includes
(lister les exemplaires\nd'un ouvrage) <- Visiteur

Visiteur <|-- Abonné
Abonné --> (gérer mes emprunts)
(gérer mes emprunts) <.. (lister mes emprunts): includes
(gérer mes emprunts) <.. (prolonger un emprunt): includes
Abonné --> (réserver un ouvrage)

Visiteur <|-- Bibliothécaire
Bibliothécaire --> (gérer les ouvrages)
Bibliothécaire --> (gérer les exemplaires\nd'un ouvrage)
(gérer les ouvrages) <.. (ajouter un ouvrage): includes
(gérer les exemplaires\nd'un ouvrage) <.. (ajouter un exemplaire): includes
@enduml
</pre>

## 1ère itération
1. [Lister les ouvrages par mots clés](ListerParMotsCles)
1. [Lister mes emprunts](ListerMesEmprunts)
1. [Lister les exemplaires d'un ouvrage](ListerExemplaires)
1. [Lister les ouvrages d'un auteur](ListerParAuteur)