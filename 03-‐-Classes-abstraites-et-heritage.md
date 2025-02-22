La programmation orientée objet repose sur plusieurs concepts clés qui
permettent de structurer les objets ou d'organiser les classes
elles-mêmes. Parmi ceux-ci, l'*héritage* et les *classes abstraites*.

## Héritage

Lorsqu'une classe est une sous-catégorie d'un ensemble plus large
(correspondant généralement à un concept plus abstrait), cette relation
d'inclusion entre la classe mère (la plus générique) et la classe fille
(la plus spécifque) est nommée héritage. Par exemple les chats font
partie de la catégorie plus large des félins ; à ce titre ils possèdent
des griffes aux quatre pattes, une langue râpeuse et des oreilles
mobiles. Ils exhibent également tous les comportements d'un félin :
instinct de chasse, régime carnivore, ronronnement. . . On dit alors que
la classe des chats hérite de celle des félins.

L'**héritage** permet à une classe *fille* (ou *sous-classe*) d'hériter
des attributs et des méthodes d'une classe *mère* (ou *superclasse*).
Cela offre plusieurs avantages :

-   **Réutilisation du code** : les fonctionnalités communes sont
    définies une seule fois dans la superclasse (classe mère) et sont
    héritées par toutes les sous-classes (classes filles).

-   **Organisation hiérarchique** : on peut créer une hiérarchie de
    classes qui reflète la réalité du domaine traité.

Exemple:

``` {.java language="Java" caption="Exemple d'héritage avec les classes \\texttt{Animal} et \\texttt{Chien}"}
public class Animal {
 // 1
    protected String nom;

 // 2
    public Animal(String nom) {
        this.nom = nom;
    }

 // 3
    public void seDeplacer() {
        System.out.println(nom + " est en mouvement");
    }
}

public class Chien extends Animal {
 // 4
    public Chien(String nom) {
        super(nom); // 5
    }

 // 6
    @Override
    public void seDeplacer() {
        System.out.println(nom + " court rapidement.");
    }
}
```

-   1 - Attribut protégé accessible aux sous-classes

-   2 - Constructeur de la superclasse

-   3 - Méthode pouvant être redéfinie par les sous-classes

-   4 - Constructeur de la sous-classe qui appelle celui de la
    superclasse via 'super'

-   5 - Appelle le constructeur de Animal

-   6 - Redéfinition de la méthode seDeplacer (polymorphisme)

Dans cet exemple :

Les classes abstraites sont particulièrement utiles lorsqu'une notion
est trop générale pour définir un comportement précis. Par exemple,
considérons une classe `Animal` : il est difficile de donner une logique
unique à la méthode `seDeplacer` car la manière de se déplacer varie
énormément d'un animal à l'autre (un chien court, un oiseau vole, un
poisson nage, etc.). On définit donc cette méthode comme abstraite dans
la classe `Animal`.

``` {.java language="Java" caption="Exemple de classe abstraite avec une méthode abstraite"}
public abstract class Animal {
    protected String nom;

 // 1
    public Animal(String nom) {
        this.nom = nom;
    }

 // 2
    public abstract void seDeplacer();

 // 3
    public void manger() {
        System.out.println(nom + " mange.");
    }
}

public class Oiseau extends Animal {
    public Oiseau(String nom) {
        super(nom);
    }

 // 4
    @Override
    public void seDeplacer() {
        System.out.println(nom + " vole dans le ciel.");
    }
}
```

-   1 - Constructeur de la superclasse abstraite

-   2 - Méthode abstraite : pas de code ici

-   3 - Méthode concrète possible dans une classe abstraite

-   4 - Code obligatoire de la méthode abstraite seDeplacer

Dans cet exemple :

-   La classe `Animal` est déclarée abstraite à l'aide du mot-clé
    `abstract`.

-   La méthode `seDeplacer` est déclarée abstraite :
    `public abstract void seDeplacer();`.

-   La classe `Oiseau` étend `Animal` et doit impérativement fournir une
    implémentation concrète de `seDeplacer`.

-   Le mot-clé `super` est utilisé dans le constructeur de `Oiseau` pour
    initialiser l'attribut `nom` défini dans `Animal`.

#### Polymorphisme et utilisation concrète :

Grâce à l'héritage et aux classes abstraites, il est possible d'utiliser
le polymorphisme. Par exemple, on peut déclarer un tableau d'`Animal` et
y stocker différents types d'animaux, puis invoquer la méthode
`seDeplacer` sur chacun d'eux. Chaque appel exécutera la version
spécifique à l'instance (chien, oiseau, etc.) :

``` {.java language="Java" caption="Exemple de polymorphisme avec ArrayList et une classe abstraite"}
import java.util.ArrayList;

public class Zoo {
    public static void main(String[] args) {
 // 1
        ArrayList<Animal> animaux = new ArrayList<>();
        animaux.add(new Chien("Rex"));
        animaux.add(new Oiseau("birdy"));

 // 2
        for (Animal a : animaux) {
            a.seDeplacer();
        }
    }
}
```

-   1 - Création d'une ArrayList qui va contenir des objets de type
    Animal

-   2 - Boucle sur la liste et appel de la méthode seDeplacer pour
    chaque animal

Dans cet exemple, le polymorphisme se manifeste par les points suivants
:

-   **Type de référence général** : La liste `animaux` est déclarée avec
    le type `Animal`. Cela signifie qu'elle peut contenir des références
    vers n'importe quel objet dont le type hérite de `Animal` (par
    exemple, `Chien`, `Oiseau`, etc.).

-   **Méthode polymorphe** : La méthode `seDeplacer()` est déclarée dans
    la classe `Animal` et redéfinie (overridden) dans chacune des
    sous-classes (`Chien`, `Oiseau`, etc.). Ainsi, même si la variable
    `a` est de type `Animal`, l'appel à `a.seDeplacer()` exécutera la
    version de la méthode correspondant au type réel de l'objet
    référencé. Par exemple :

    -   Pour un objet de type `Chien`, la méthode `seDeplacer()`
        redéfinie dans `Chien` sera exécutée.

    -   Pour un objet de type `Oiseau`, c'est la méthode `seDeplacer()`
        implémentée dans `Oiseau` qui sera appelée.

-   **Ce qui change de forme** : C'est bien la *méthode* `seDeplacer()`
    qui change de comportement (ou de \"forme\") selon l'objet sur
    lequel elle est invoquée. Ce phénomène, où une même méthode peut
    avoir des implémentations différentes selon le contexte (le type
    réel de l'objet), est ce que l'on appelle le polymorphisme.
