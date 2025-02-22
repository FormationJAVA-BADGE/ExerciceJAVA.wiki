Le *constructeur* est une méthode spéciale dont le rôle principal est
d'assurer que l'objet est correctement initialisé dès sa création. Grâce
au constructeur, chaque objet garantit que ses attributs possèdent des
valeurs cohérentes et ayant du sens, ce qui contribue à l'intégrité de
l'objet. En d'autres termes, l'objet est responsable de sa propre
cohérence, et c'est le constructeur qui en assure la mise en place.

## Caractéristiques d'un constructeur en Java

-   **Nom identique à la classe :** Le constructeur porte le même nom
    que la classe.

-   **Pas de type de retour :** Il ne possède aucun type de retour, pas
    même `void`.

-   **Appel automatique :** Il est automatiquement exécuté lors de la
    création d'un objet avec l'opérateur `new`.

## Surcharge des constructeurs 
Il est fréquent de définir plusieurs constructeurs dans une même classe,
une pratique appelée *surcharge des constructeurs*. Cette technique
permet d'initialiser l'objet de différentes manières, selon les
informations disponibles au moment de la création.

-   **Constructeur par défaut :** S'il n'est pas défini explicitement,
    Java fournit un constructeur sans paramètre qui initialise les
    attributs aux valeurs par défaut (par exemple, `0` pour les types
    numériques, `false` pour les booléens, et `null` pour les
    références). Cependant, ces valeurs par défaut ne sont pas toujours
    significatives pour la logique de l'application.

-   **Constructeur avec paramètres :** Permet d'initialiser les
    attributs avec des valeurs spécifiques dès la création de l'objet.

-   **Choix du constructeur :** Lorsqu'un objet est créé avec `new`, le
    compilateur choisit le constructeur à appeler en fonction des
    arguments fournis. Cela permet de créer des objets de façon
    flexible.

## Exemple d'une classe avec plusieurs constructeurs 
``` {.java language="Java" caption="Exemple de classe avec des constructeurs multiples"}
public class Table {
 // 1
    private String couleur;
    private double longueur;
    private double largeur;
    
 // 2
    public Table() {
        this.couleur = "blanc";
        this.longueur = 1.0;
        this.largeur = 1.0;
    }
    
 // 3
    public Table(String couleur, double longueur, double largeur) {
        this.couleur = couleur;
        this.longueur = longueur;
        this.largeur = largeur;
    }
    
 // 4
    public Table(String couleur, double cote) {
        this(couleur, cote, cote); // 5
    }
}
```

-   1 - Attributs de la classe

-   2 - Constructeur par défaut : initialise avec des valeurs par défaut

-   3 - Constructeur avec paramètres : initialise avec des valeurs
    spécifiques

-   4 - Un autre constructeur pour une table carrée (longueur = largeur)

-   5 - Appel au constructeur précédent (chaînage de constructeurs)
