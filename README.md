# Application de vente de glace

Application Java/Maven de gestion d'une boutique de glaces. Le projet propose
une interface graphique Swing permettant de consulter les produits, composer
une MaxiGlace personnalisee, gerer un panier, appliquer des promotions et
simuler le paiement.

## Fonctionnalites

- Catalogue de glaces avec images et informations produit.
- Composition d'une MaxiGlace avec boules, nappage et toppings.
- Panier client avec ajout, suppression et calcul du total.
- Promotions integrees :
  - Happy Hour : reduction de 20% entre 8h et 22h.
  - Mystery Glace : glace offerte a partir de 40 euros d'achat.
- Interface graphique Java Swing avec FlatLaf.
- Tests unitaires JUnit sur la logique metier.

## Structure du projet

```text
.
|-- src/main/java/fr/ufrsciencestech
|   |-- Controler/                 # Controleurs MVC
|   `-- glaces/
|       |-- App/                    # Point d'entree de l'application
|       |-- Model/                  # Classes metier: Glace, Panier, Builder...
|       `-- View/                   # Interfaces Swing
|-- src/main/resources
|   |-- images/                     # Assets visuels de l'application
|   `-- beans.xml
|-- src/test/java                   # Tests unitaires
|-- pom.xml                         # Configuration Maven
|-- compte rendu.pdf                # Rapport du projet
`-- README.md
```

## Architecture

Le projet suit une organisation proche du modele MVC :

- `Model` contient les objets metier : `Glace`, `GlaceStock`, `MaxiGlace`,
  `PanierGlace` et les decorateurs de nappage/toppings.
- `View` contient les fenetres Swing et les formulaires NetBeans.
- `Controler` fait le lien entre les actions utilisateur, les vues et le modele.
- `App` initialise le theme FlatLaf, la vue principale, le panier et le
  controleur principal.

Deux patrons de conception apparaissent dans le code :

- `Builder` pour construire progressivement une `MaxiGlace` personnalisee.
- `Decorator` pour enrichir une glace avec nappage et toppings sans modifier la
  classe de base.

## Prerequis

- Java JDK 8 ou plus recent.
- Maven, ou le Maven Wrapper fourni avec le projet.

## Lancer les tests

Sous Windows :

```powershell
.\mvnw.cmd test
```

Sous Linux/macOS :

```bash
./mvnw test
```

## Lancer l'application

Avec Maven :

```powershell
.\mvnw.cmd exec:java -Dexec.mainClass="fr.ufrsciencestech.glaces.App.App"
```

Le point d'entree principal est :

```text
fr.ufrsciencestech.glaces.App.App
```

## Remarque

Le dossier `target/` contient les fichiers compiles generes par Maven et ne doit
pas etre versionne. Le rapport final du projet est fourni dans
`compte rendu.pdf`.
