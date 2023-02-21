# Lister par mots clés
## Récit utilisateur (spécification)
En tant que etc

### Critères d'acceptation
1. Je peux saisir les mots-clés dans une zone de saisie
1. Je dois valider ma saisie par la touche entrée ou par un clic sur un bouton
1. La liste des ouvrages correspondant aux mots clés est alors affichée
    1. Chaque élément affiche le titre, le prénom et le nom de l'auteur, et s'il est disponible
    1. (pour plus tard) La liste est paginée, à raison de 5 par pages
    1. Sont retournés les ouvrages dont le titre ou le prénom/nom de l'auteur contient un des mots recherchés
    1. La liste est triée selon le nombre de mots trouvés dans le titre ou le prénom/nom de l'auteur (du plus grand au plus petit)
1. Un clic sur le titre affiche la liste des exemplaires

## Conception
### Diagramme de séquence
![ouvragesParMotsClesSequence](https://user-images.githubusercontent.com/9960873/220306828-ebbb7900-add9-4178-ae9b-44810c906f7c.png)

Produit via PlantUML, avec le code :
<pre>
@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: GET /ouvrages?keyword=expression
Controleur -> Controleur: $mots = les mots de expression
Controleur -> Dao: Ouvrage::findByKeywords($mots)
Dao -> SGBD: SELECT ...
SGBD --> Dao: lignes ou erreur
Dao --> Controleur: array de lignes $ouvrages\nou exception
Controleur -> Controleur: exception ?
Controleur -> Vue: ouvragesV.php
Vue --> Navigateur: tableau html\ndes ouvrages
@enduml
</pre>
