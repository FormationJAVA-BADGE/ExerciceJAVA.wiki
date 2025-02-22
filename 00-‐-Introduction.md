Welcome to the E## Qu'est-ce que Java ?

Java est un langage de programmation orienté objet et une plateforme conçue pour développer et exécuter des logiciels. Créé par Sun Microsystems (maintenant une filiale d'Oracle Corporation) en 1995, Java est largement utilisé pour ses caractéristiques de portabilité, de robustesse et de sécurité.

Java est un langage dit "compilé-interprété" en raison de son processus unique de compilation et d'exécution, qui combine des aspects des deux paradigmes : 

1. Le code source Java (`.java`) est d'abord compilé par le compilateur Java (`javac`) en bytecode (`.class`). Le bytecode est un format de code intermédiaire qui n'est pas spécifique à une plateforme matérielle ou un système d'exploitation particulier. Cette phase de compilation transforme le code lisible par l'humain en un format optimisé pour l'exécution par une machine virtuelle. C'est dans ce format que le programme est distribué pour être installé sur la machine cible.
2. Au moment de l'exécution du programme, le bytecode est interprété par la Java Virtual Machine (JVM) et traduit en instructions machine spécifiques à la plateforme sur laquelle il s'exécute. Ce processus d'interprétation permet au même bytecode de fonctionner sur n'importe quelle machine équipée d'une JVM, ce qui donne à Java sa grande portabilité.

## Premiers pas avec Java

Pour commencer à développer en Java sur votre ordinateur, vous aurez besoin des outils de développement suivants :

### Java Development Kit (JDK)

Le JDK est essentiel pour développer en Java. Il contient le compilateur (`javac`), la JVM, et d'autres outils de développement.

1. Téléchargez le JDK depuis le site officiel d'Oracle, ou adoptez une distribution open source comme Eclipse Temurin.
2. Exécutez le fichier d'installation téléchargé et suivez les instructions à l'écran.
3. Dans le cas de Temurin, il faut configurer manuellement les variables d'environnement `PATH` et `JAVA_HOME` :
    
    - Ouvrez le "Panneau de configuration".
    - Allez dans "Système et sécurité" > "Système".
    - Cliquez sur "Paramètres système avancés".
    - Cliquez sur le bouton "Variables d'environnement".
    - Dans la section "Variables système", créez ou modifiez la variable **JAVA_HOME** pour lui donner comme valeur le chemin du dossier d'installation de Java (par exemple, **C:\Program Files\Java\jdk-xx**).
    - Trouvez la variable **Path**, et ajoutez le chemin du sous-dossier **bin** du répertoire d'installation du JDK (`$JAVA_HOME\bin`).

### Environnement de Développement Intégré (IDE)

Un IDE rend le développement plus facile en fournissant des fonctionnalités comme l'auto-complétion du code, le débogage, et un accès simplifié au système de gestion de versions (git, svn...).

Parmi les IDE populaires auprès des développeurs Java, on compte : 

- **IntelliJ IDEA**, développé par JetBrains, est disponible en deux versions : une édition communautaire gratuite et une édition Ultimate payante avec des fonctionnalités avancées. Connu pour ses puissantes fonctionnalités d'auto-complétion, de refactoring et de détection d'erreurs en temps réel, il est également apprécié pour son excellente intégration avec les outils de build (comme Maven et Gradle), les systèmes de contrôle de version (comme Git), et les frameworks populaires (comme Spring et Hibernate).
- **Eclipse**, un projet open source, gratuit et maintenu par la communauté. C'est un IDE extrêmement modulaire qui offre une vaste gamme de plugins via le Eclipse Marketplace, permettant d'ajouter des fonctionnalités pour de nombreux langages et frameworks. Écrit lui-même en Java, c'est un éditeur particulièrement adapté à ce langage.
- **Visual Studio Code**, éditeur de code open source, léger et extensible, conçu pour être performant même sur des machines moins puissantes. Bien qu'il ne soit pas un IDE complet par défaut, VS Code peut être transformé en un puissant IDE grâce à son vaste écosystème de plugins disponibles dans le Visual Studio Code Marketplace. Édité par Microsoft, il jouit d'une grande communauté et d'une fréquence élevée de mises à jour et de nouvelles extensions.

xerciceJAVA wiki!
