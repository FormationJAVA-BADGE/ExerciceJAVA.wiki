En programmation orientée objet, une *classe* est une abstraction qui
définit un ensemble d'objets partageant des caractéristiques communes.
On peut la concevoir comme un modèle ou un moule. Ce moule ne représente
pas un objet particulier, mais il sert de plan pour créer plusieurs
objets, chacun étant une instance concrète de ce modèle.Le plan définit
ce qu'est une voiture :

-   Elle possède des caractéristiques (couleur, marque, vitesse
    maximale...).

-   Elle peut effectuer des actions (démarrer, freiner, accélérer...).
    Ce plan, en programmation, s'appelle une classe, et chaque voiture
    créée à partir de ce plan est un objet.

#### Analogies possibles

-   **Le moule à gâteau :** Le moule définit la forme générale du
    gâteau, mais ce n'est qu'en y versant la pâte et en le cuisant que
    vous obtenez un gâteau précis. De même, une classe définit la
    structure commune (la forme) d'un ensemble d'objets, mais chaque
    objet créé (chaque gâteau) possède ses propres caractéristiques.

-   **Le mot dans la langue française :** Considérez le mot Table . Ce
    mot ne désigne pas une table en particulier, il représente l'idée
    générale de ce qu'est une table. Chaque table que vous voyez dans la
    vie réelle est une instance concrète de cette idée abstraite. Ainsi,
    la classe `Table` définit ce qu'est une table, tandis que chaque
    table réelle (en bois, en verre, etc.) est un objet issu de cette
    classe.

``` {.java language="Java" caption="Exemple de classe avec des attributs"}
public class Table {
    
}
```

Une classe définit un objet par ses caractéristiques ou propréiétés ce
que l'on va appelé *Attributs* et par ses comportements que l'on va
appeler *Méthodes*

# Les attributs

Un attribut permet de stocker des informations. Cette information est
stockée dans une case mémoire. Afin de déterminer la taille de cette
case, il faut préciser la nature de la donnée stockée. On parle alors de
type. Par exemple, cette donnée peut être du texte, un nombre ou
d'autres types. Un attribut a donc deux caractéristiques essentielles :
un nom et un type.

-   Nom de l'attribut : doit commencer par une lettre minuscule et doit
    être explicite (par exemple : age, prixTTC, nomUtilisateur).

-   Type de l'attribut : permet de définir la nature des données qui
    peuvent être :

    -   du texte (String)

    -   des nombres entiers (byte, short, int, long)

    -   des nombres à virgule (float, double)

    -   des valeurs logiques (boolean : vrai/faux)

    -   des caractères simples (char)

## La notion de types

Java présente deux catégories de types :

::: points
Les types simples (ou primitifs) qui ne peuvent contenir qu'une seule
valeur

Les types structurés qui peuvent contenir plusieurs valeurs (tableaux,
listes, classes)
:::

::: Remarque
Un cas particulier important est le type `String`, qui permet de stocker
des chaînes de caractères. Bien que couramment utilisé comme un type de
base, `String` n'est techniquement pas un type primitif mais une classe
fournie par Java. Sa valeur par défaut est `null`.

Contrairement aux types primitifs qui stockent directement leur valeur,
un `String` est un objet qui peut contenir une séquence de caractères au
format Unicode. C'est pourquoi on l'initialise avec des guillemets
doubles :

    String nom = "Dupont"; // 1
    char lettre = 'A'; // 2

-   1 - Utilise des guillemets doubles

-   2 - Utilise des guillemets simples
:::

::: Remarque
Un octet est un regroupement de 8 bits, sachant qu'un bit ne peut être
qu'un 0 ou un 1. Lorsqu'une donnée est codée sur 1 octet, elle peut
prendre les valeurs 00000000 (8 zéros), ou encore 11111111 (8 un) et
toutes les valeurs intermédiaires entre ces deux extrêmes (par exemple
10101010, 11110000 ou 10010110). En fait, une donnée codée sur 8 bits
peut, par le jeu des combinaisons de 0 et de 1, prendre $2^8$ valeurs
différentes, soit 256 valeurs possibles comprises entre -128 et 127.

Pour représenter la valeur numérique 120, un codage sur 1 octet suffit,
mais pour représenter la valeur 250, 1 octet ne suffit pas, et il est
nécessaire d'utiliser un codage sur 2 octets.
:::

## Déclaration et initialisation

En Java, il faut distinguer deux étapes importantes :

::: points
La déclaration de la variable qui consiste à préparer la case mémoire.
Java lui attribue alors une valeur par défaut.

L'initialisation qui consiste à donner une première valeur explicite à
la variable.
:::

### Déclaration de variable

Syntaxe : `type nomVariable;`

``` {.JAVA language="JAVA"}
int age; // 1
String nom; // 2
boolean estMajeur; // 3
```

-   1 - age vaut 0 par défaut

-   2 - nom vaut null par défaut

-   3 - estMajeur vaut false par défaut

### Initialisation de variable

On peut initialiser une variable de deux façons :

::: points
En deux étapes (déclaration puis initialisation) :

``` {.JAVA language="JAVA"}
int age; // 1
age = 18; // 2
```

-   1 - Déclaration

-   2 - Initialisation

En une seule étape (déclaration et initialisation combinées) :

    int age = 18; // 1

-   1 - Déclaration et initialisation
:::

::: exemple
``` {.JAVA language="JAVA"}
public class ExempleVariables {
    public static void main(String[] args) {
 // 1
        int age; // 2
        age = 25; // 3

 // 4
        String nom = "Dupont"; // 5

 // 6
        double taille = 1.75; // 7
        boolean estEtudiant = true; // 8
        char premiereLettre = 'A'; // 9

 // 10
        System.out.println("Age : " + age);
        System.out.println("Nom : " + nom);
        System.out.println("Taille : " + taille + " m");
        System.out.println("Est étudiant : " + estEtudiant);
        System.out.println("Première lettre : " + premiereLettre);
    }
}
```

-   1 - Déclaration et initialisation en deux étapes

-   2 - Déclaration : age vaut 0

-   3 - Initialisation : age vaut maintenant 25

-   4 - Déclaration et initialisation en une étape

-   5 - Tout est fait en une seule fois

-   6 - Exemples avec différents types

-   7 - nombre à virgule

-   8 - valeur logique

-   9 - un caractère

-   10 - Affichage des valeurs
:::

# Méthodes

::: exemple
``` {.JAVA language="JAVA"}
public class Main {
    public static void main(String[] args) {
 // 1
        int notePierre = 15;
        System.out.println("Analyse pour Pierre :");
        if(notePierre >= 10) {
            System.out.println("Bravo !");
            System.out.println("Tu as " + (notePierre - 10) + " points au-dessus de la moyenne");
            System.out.println("Continue comme ça !");
        } else {
            System.out.println("Il faut faire plus d'efforts");
            System.out.println("Il te manque " + (10 - notePierre) + " points pour atteindre la moyenne");
            System.out.println("demander de l'aide");
         }
       }
    }
```

-   1 - Analyse de la note de Pierre
:::

Dans le code ci-dessus on remarque que la variable *notePierre* est un
int, c'est à dire un chiffre sans virgule. Pour une note on aurait pu
prendre le type short ou même byte afin d'économiser de la taille
mémoire. Le programme permet de vérifier si la note est supérieur à 10,
si c'est le cas alors on affiche \"Bravo\" ainsi que le nombre de point
au dessus de la moyenne. Si ce n'est pas le cas on affiche \"Il faut
faire plus d'effort\" et le nombre de points en dessous de la moyenne.
Ici la note de Pierre est 15. Cependant que se passe t-il si le
programme doit traiter plusieurs élèves Marie et Paul par exemple:

``` {.JAVA language="JAVA"}
public class AnalyseNotesSansMethode {
    public static void main(String[] args) {
 // 1
        int notePierre = 15;
        System.out.println("Analyse pour Pierre :");
        if(notePierre >= 10) {
            System.out.println("Bravo !");
            System.out.println("Tu as " + (notePierre - 10) + " points au-dessus de la moyenne");
            System.out.println("Continue comme ça !");
        } else {
            System.out.println("Il faut faire plus d'efforts");
            System.out.println("Il te manque " + (10 - notePierre) + " points pour atteindre la moyenne");
            System.out.println("demander de l'aide");
        }

 // 2
        int noteMarie = 8;
        System.out.println("\nAnalyse pour Marie :");
        if(noteMarie >= 10) {
            System.out.println("Bravo !");
            System.out.println("Tu as " + (noteMarie - 10) + " points au-dessus de la moyenne");
            System.out.println("Continue comme ça !");
        } else {
            System.out.println("Il faut faire plus d'efforts");
            System.out.println("Il te manque " + (10 - noteMarie) + " points pour atteindre la moyenne");
            System.out.println("demander de l'aide");
        }

 // 3
        int notePaul = 12;
        System.out.println("\nAnalyse pour Paul :");
        if(notePaul >= 10) {
            System.out.println("Bravo !");
            System.out.println("Tu as " + (notePaul - 10) + " points au-dessus de la moyenne");
            System.out.println("Continue comme ça !");
        } else {
            System.out.println("Il faut faire plus d'efforts");
            System.out.println("Il te manque " + (10 - notePaul) + " points pour atteindre la moyenne");
            System.out.println("demander de l'aide");
        }
    }
}
```

-   1 - Analyse de la note de Pierre

-   2 - Même analyse pour Marie

-   3 - Et pour Paul

le même traitement est répété pour chaque élève, si on ajoute un nouvel
élève on refera le même traitement, on constate qu'il y a trop de
duplication de code ce qui complique la mise à jours. Si on ne souhaite
plus afficher les messages d'encouragement et que l'on conserve
uniquement le nombre de points au dessus ou au dessous de la moyenne. Il
va falloir changer le code dupliqué à plusieurs endroits. L'idée est
alors de factoriser ce code à un seul endroit. On lui donne une note et
le traitement affiche le message souhaité. S'il y a une modification à
faire c'est plus qu'à un seul *endroit*. Cet *endroit* s'appelle une
méthode. Deux étapes sont alors nécessaire :

1.  **La déclaration de la méthode :** Lors de la déclaration, on
    définit :

    -   **Le type de retour** : c'est le type de donnée que la méthode
        renvoie après son exécution (par exemple, `int`, `String`,
        `boolean`, etc.). Si la méthode ne renvoie aucune donnée, on
        utilise le mot-clé `void`.

    -   **Le nom de la méthode** : il doit être explicite et respecter
        la convention (commencer par une minuscule).

    -   **La liste des paramètres** : ce sont les données d'entrée
        nécessaires à l'exécution de la méthode. Chaque paramètre est
        défini par un type et un nom.

        -   Une méthode peut prendre plusieurs paramètres, par exemple :
            `(int note, String nom)`.

        -   Si la méthode n'a pas besoin de paramètre, on laisse la
            liste vide.

    La syntaxe générale d'une déclaration de méthode est :

    ``` {.java language="Java"}
    <typeRetour> nomDeLaMethode(<typeParam1> param1, <typeParam2> param2, ...) {
     // 1
        ...
        return <valeur>; // 2
    }
    ```

    -   1 - Corps de la méthode : ensemble d'instructions

    -   2 - Obligatoire si le type de retour n'est pas void

    **Exemples de déclaration de méthodes :**

    -   **Méthode sans paramètre et sans valeur de retour :**

        ``` {.java language="Java"}
        public void afficherMessage() {
            System.out.println("Bonjour !");
        }
        ```

    -   **Méthode avec paramètre et avec valeur de retour :**

        ``` {.java language="Java"}
        public int carre(int nombre) {
            return nombre * nombre;
        }
        ```

    -   **Méthode sans paramètre mais avec valeur de retour :**

        ``` {.java language="Java"}
        public String saluer() {
            return "Bienvenue!";
        }
        ```

2.  **L'exécution de la méthode :** Une fois la méthode déclarée, on
    peut l'appeler (l'invoquer) depuis une autre partie du programme,
    par exemple dans la méthode `main`. L'appel consiste à utiliser le
    nom de la méthode en fournissant, si nécessaire, les valeurs des
    paramètres. **Exemples d'appels de méthodes :**

    -   Appel d'une méthode sans paramètre et sans valeur de retour :

        ``` {.java language="Java"}
        afficherMessage();
        ```

    -   Appel d'une méthode qui renvoie une valeur :

        ``` {.java language="Java"}
        int resultat = carre(5);
        System.out.println("5x5 = " + resultat);
        ```

    -   Appel d'une méthode sans paramètre qui renvoie une valeur :

        ``` {.java language="Java"}
        String message = saluer();
        System.out.println(message);
        ```

Cette approche permet d'éviter la duplication de code : si une
modification doit être apportée au traitement, il suffit de la réaliser
dans la méthode, et tous les appels à cette méthode bénéficieront de
cette modification. Cela améliore la lisibilité, la maintenabilité et la
ré-utilisabilité du code. Le programme avec une méthode devient :

        public class AnalyseNotesAvecMethode {
        public  void analyserNote(int note, String nom) {
            System.out.println("Analyse pour " + nom + " :");
            if(note >= 10) {
                System.out.println("Bravo !");
                System.out.println("Tu as " + (note - 10) + " points au-dessus de la moyenne");
                System.out.println("Continue comme ça !");
            } else {
                System.out.println("Il faut faire plus d'efforts");
                System.out.println("Il te manque " + (10 - note) + " points pour atteindre la moyenne");
                System.out.println("demander de l'aide");
            }
            System.out.println();
        }

        public static void main(String[] args) {
        AnalyseNotesAvecMethode analyse=new AnalyseNotesAvecMethode();
            analyse.analyserNote(15, "Pierre");
            analyse.analyserNote(8, "Marie");
            analyse.analyserNote(12, "Paul");
        }
    }