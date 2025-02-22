Certains comportements sont parfois partagés par des objets de nature différente. Par exemple la capacité de voler, contrairement au ronronnement, n'est pas spécifique à une unique branche du règne animal : elle est en effet partagée par un grand nombre d'espèces d'oiseaux et d'insectes qui n'ont aucun lien de parenté entre eux, mais également par les avions, les dirigeables et les hélicoptères. Lorsqu'une fonctionnalité est ainsi susceptible d'être partagée par une variété d'objets, elle est généralement spécifiée dans une interface. Une interface est un contrat de service entre une classe et ses utilisateurs, spécifiant les modalités d'utilisation dudit service (nombre et signature des méthodes, éventuels types de retour. . . ). Les
interfaces jouent un rôle fondamental dans la programmation orientée
objet en définissant un *contrat* que les classes doivent respecter.
Elles permettent de garantir qu'un ensemble de classes partage certaines
fonctionnalités, tout en laissant à chacune la liberté d'implémenter ces
fonctionnalités de manière spécifique.

## Notion de contrat

Une interface définit un ensemble de méthodes, sans préciser comment ces
méthodes sont implémentées. On peut voir cela comme un contrat : toute
classe qui implémente une interface s'engage à fournir des
implémentations concrètes pour chacune des méthodes déclarées dans cette
interface.

Par exemple, considérons l'interface suivante :

``` {.java language="Java" caption="Exemple d'interface définissant un contrat"}
public interface Deplacable {
 // 1
    void seDeplacer();
}
```

-   1 - Toute classe implémentant cette interface doit définir la
    méthode seDeplacer

Ici, l'interface `Deplacable` stipule que toute classe qui l'implémente
devra fournir une méthode `seDeplacer`. Cela permet de s'assurer que,
quel que soit le type concret de l'objet, on peut toujours lui demander
de se déplacer, sans se soucier de la façon dont ce déplacement est
réalisé. C'est différent des classes abstraites dans le sens ou le
comportement est commun même si les classes n'ont aucun rapprochement
entre elles. Par exemple dans le cas de *seDeplacer* on pourrait avoir
des véhicules, des animaux ou encore une planète. Ces objets n'ont aucun
rapprochement sémantique mais ils se déplacent tous. L'interface ne
présuppose pas de relation de parenté entre les classes, contrairement à
une classe abstraite qui est généralement utilisée pour modéliser une
hiérarchie ayant un lien sémantique fort.

::: exemple
une `Voiture` et un `Chat` implémentent la même interface `Deplacable`.
Ce qui est polymorphe, c'est la méthode `seDeplacer()` : bien que les
objets soient de nature complètement différente, ils répondent tous au
même \"contrat\" et exécutent leur version spécifique de la méthode.

``` {.java language="Java" caption="Exemple d'utilisation d'une interface avec des classes éloignées sémantiquement"}
import java.util.ArrayList;

 // 1
public interface Deplacable {
    void seDeplacer();
}

 // 2
class Voiture implements Deplacable {
    private String marque;

    public Voiture(String marque) {
        this.marque = marque;
    }

    @Override
    public void seDeplacer() {
        System.out.println("La voiture " + marque + " roule sur la route.");
    }
}

 // 3
class Chat implements Deplacable {
    private String nom;

    public Chat(String nom) {
        this.nom = nom;
    }

    @Override
    public void seDeplacer() {
        System.out.println("Le chat " + nom + " marche sur la terre");
    }
}

 // 4
public class TestDeplacable {
    public static void main(String[] args) {
 // 5
        ArrayList<Deplacable> deplacables = new ArrayList<>();
        deplacables.add(new Voiture("Peugeot"));
        deplacables.add(new Chat("Felix"));

 // 6
        for (Deplacable d : deplacables) {
            d.seDeplacer();
        }
    }
}
```

-   1 - Définition de l'interface qui constitue le contrat

-   2 - La classe Voiture implémente l'interface Deplacable

-   3 - La classe Chat implémente également l'interface Deplacable

-   4 - Classe principale pour tester le polymorphisme

-   5 - Création d'une ArrayList de type Deplacable

-   6 - Pour chaque objet dans la liste, la méthode seDeplacer()
    spécifique est appelée
:::

-   **L'interface `Deplacable`** définit un contrat en imposant la
    méthode `seDeplacer()`.

-   **Les classes `Voiture` et `Chat`** implémentent cette interface,
    c'est-à-dire qu'elles fournissent chacune leur propre version de la
    méthode `seDeplacer()`.

-   Même si une voiture et un chat n'ont aucun lien sémantique, ils
    partagent la capacité de \"se déplacer\". C'est cette capacité
    commune qui est définie par l'interface.

-   Dans la classe `TestDeplacable`, une `ArrayList` de type
    `Deplacable` permet de regrouper ces objets.

-   Grâce au polymorphisme, l'appel à `seDeplacer()` sur chaque objet de
    la liste exécute la méthode correspondant réellement à l'objet (la
    voiture roule, le chat se faufile), même si la référence est de type
    `Deplacable`.

## Notion de services

Dans le développement d'applications, il est souvent judicieux de
séparer les données et la logique métier. C'est ici qu'interviennent
deux types de classes très répandus :

-   **Les POJO (Plain Old Java Objects)** : Ce sont des classes simples
    dont le rôle principal est de contenir des données. Elles sont
    généralement constituées d'attributs privés accompagnés de méthodes
    d'accès (getters) et de modification (setters). Ces classes
    n'incluent aucun comportement métier complexe.Il n'y a que des
    attributs et des getters/setters.

-   **Les Services** : Ce sont des classes qui concentrent toute la
    logique métier de l'application. Leur responsabilité est de
    manipuler les données contenues dans les POJO et de réaliser les
    opérations nécessaires (calculs, validations, traitements, etc.).
    Pour réaliser un service nous avons besoin d'une interface et son
    implémentation

Par exemple, dans une application de gestion commerciale, vous pourriez
avoir :

-   Un `ProduitService` ou un `ClientService` : Chaque service est
    responsable de la gestion d'un type de donnée (produits, clients,
    etc.).

-   Un `VenteService` ou un `FacturationService` : Ici, le découpage se
    fait par fonctionnalité, regroupant toutes les opérations liées à la
    vente ou à la facturation.

Cette organisation permet de structurer l'application en plusieurs
couches. L'idée est simplement de séparer les responsabilités :

-   Les classes POJO servent à représenter des *données* (avec leurs
    attributs, getters et setters).

-   Les services contiennent *le comportement* et la logique métier.

Ainsi, chaque partie de l'application est clairement définie et peut
évoluer de manière indépendante. Par exemple, si la logique de
facturation change, il suffira de modifier le `FacturationService` sans
toucher aux classes de données.