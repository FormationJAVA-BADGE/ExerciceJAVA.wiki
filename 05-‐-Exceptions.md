
## Introduction aux Exceptions

En Java, une exception est un événement qui interrompt le déroulement
normal d'un programme lorsqu'une erreur survient à l'exécution. Java
utilise un mécanisme robuste de gestion des exceptions permettant de
capturer ces erreurs et d'y réagir de manière contrôlée.

## Types d'Exceptions

Il existe deux grandes catégories d'exceptions en Java :

-   **Exceptions Vérifiées (Checked Exceptions)** : Elles doivent être
    capturées avec un bloc `try-catch` ou déclarées avec `throws`.
    Exemples :

    -   `IOException`

    -   `SQLException`

    -   `FileNotFoundException`

-   **Exceptions Non Vérifiées (Unchecked Exceptions)** : Elles héritent
    de `RuntimeException` et ne nécessitent pas de traitement
    obligatoire. Exemples :

    -   `NullPointerException`

    -   `ArrayIndexOutOfBoundsException`

    -   `ArithmeticException`

## Utilisation de `try-catch`

La gestion des exceptions se fait principalement avec le bloc
`try-catch`. Voici un exemple :

``` {.java language="Java" caption="Gestion des exceptions avec try-catch"}
public class ExceptionExample {
public static void main(String[] args) {
try {
int result = 10 / 0; // Provoque une ArithmeticException
} catch (ArithmeticException e) {
System.out.println("Erreur: Division par zéro!");
}
}
}
```

## Utilisation de `try-catch-finally`

Le bloc `finally` permet d'exécuter du code même en cas d'exception,
souvent utilisé pour fermer des ressources :

``` {.java language="Java" caption="Bloc try-catch-finally"}
public class FinallyExample {
public static void main(String[] args) {
try {
int[] numbers = {1, 2, 3};
System.out.println(numbers[5]); // Provoque ArrayIndexOutOfBoundsException
} catch (ArrayIndexOutOfBoundsException e) {
System.out.println("Erreur: Indice hors limites!");
} finally {
System.out.println("Ce message s'affichera toujours.");
}
}
}
```

## Propagation des Exceptions avec `throw` et `throws`

Une exception peut être propagée à l'appelant d'une méthode en utilisant
`throws`. Cela permet de déléguer la gestion de l'exception à une autre
partie du programme.

``` {.java language="Java" caption="Propagation d'une exception avec throws"}
public class ExceptionPropagation {
public static void methodA() throws IOException {
throw new IOException("Erreur d'entrée/sortie");
}

public static void main(String[] args) {
    try {
        methodA();
    } catch (IOException e) {
        System.out.println("Exception capturée : " + e.getMessage());
    }
}

}
```

Dans cet exemple, la méthode `methodA()` génère une exception, qui est
propagée et gérée dans `main()`.

## Déclenchement d'une Exception avec `throw`

On peut déclencher une exception manuellement en utilisant `throw` :

``` {.java language="Java" caption="Déclenchement manuel d'une exception"}
public class CustomThrowExample {
public static void checkAge(int age) {
if (age < 18) {
throw new IllegalArgumentException("Accès refusé - Vous devez être majeur.");
} else {
System.out.println("Accès autorisé.");
}
}

public static void main(String[] args) {
    checkAge(15); // Provoque une IllegalArgumentException
}

}
```

## Bonnes Pratiques pour la Gestion des Exceptions

-   Toujours capturer les exceptions spécifiques plutôt que `Exception`
    générique.

-   Ne pas cacher une exception avec un `catch` vide.

-   Utiliser `finally` pour libérer les ressources.

-   Créer des exceptions personnalisées pour des cas métiers
    spécifiques.

-   Propager les exceptions si la méthode ne peut pas les gérer
    directement.

## Conclusion

La gestion des exceptions est un élément clé en Java pour rendre les
programmes plus robustes et éviter les erreurs imprévues. Elle est
particulièrement importante dans les applications web, les bases de
données et les services REST où des erreurs peuvent survenir
fréquemment.
