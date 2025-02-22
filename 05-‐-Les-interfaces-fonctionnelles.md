Une interface fonctionnelle est une interface qui ne déclare qu'une seule méthode. Elle constitue la base des expressions lambda en Java à partir de la version 8.  
Pour indiquer qu'une interface est fonctionnelle, on peut utiliser l'annotation @FunctionalInterface, mais ce n'est pas obligatoire.  
Par exemple, l'interface Runnable est une interface fonctionnelle qui ne déclare qu'une méthode run().

## Lambda expression

Les expressions lambda permettent d'écrire du code plus concis et plus
lisible en passant des comportements (fonctions) comme arguments d'une
méthode. Elles remplacent avantageusement les classes anonymes pour des
implémentations simples. Par exemple :

```
Runnable r = () -> System.out.println("Bonjour !");
```

Ici, l'expression lambda `() -> System.out.println("Bonjour !")` définit
une implémentation de la méthode `run()`.

Il existe deux approches pour fournir une implémentation à une interface
fonctionnelle en Java 8 :

-   **Implémentation par expression lambda :** Cette approche permet
    d'écrire du code de manière concise et en ligne.

    -   **Flexibilité et rapidité :** L'implémentation peut être
        directement modifiée en fonction du besoin, ce qui facilite le
        changement de comportement sans avoir à créer une nouvelle
        classe.

    -   **Usage ponctuel :** Les expressions lambda sont
        particulièrement utiles pour des comportements simples ou des
        traitements uniques qui ne nécessitent pas de réutilisation
        extensive.

-   **Implémentation par une classe concrète :** Cette approche consiste
    à créer une classe qui implémente l'interface fonctionnelle.

    -   **Factorisation et réutilisabilité :** Une fois définie,
        l'implémentation est centralisée dans une classe, ce qui permet
        de la réutiliser dans plusieurs endroits du code sans avoir à
        dupliquer la logique.

    -   **Structure et maintenance :** Pour des comportements plus
        complexes ou susceptibles d'évoluer, une classe concrète offre
        une meilleure organisation du code et facilite la maintenance.