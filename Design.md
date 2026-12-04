## UML Design

```mermaid
classDiagram
    direction TB

    class User {
        <<abstract>>
        +ObjectId _id
        +String username
        +String password
        +String email
        +String firstName
        +String lastName
        +Role role
        +Date createdAt
    }
    class Cook {
        +SkillLevel skillLevel
        +String favoriteCuisine
    }
    class Chef {
        +String bio
        +String specialty
        +String website
    }
    class Recipe {
        +ObjectId _id
        +RecipeSource source
        +String mealId
        +ObjectId author
        +String name
        +String thumbnail
        +String category
        +String area
        +String[] ingredients
        +String instructions
        +Date createdAt
    }
    class Review {
        +ObjectId _id
        +ObjectId author
        +ObjectId recipe
        +Number rating
        +String comment
        +Date createdAt
    }
    class Favorite {
        +ObjectId user
        +ObjectId recipe
        +Date createdAt
    }
    class Follow {
        +ObjectId follower
        +ObjectId chef
        +Date createdAt
    }

    class Role {
        <<enumeration>>
        COOK
        CHEF
    }
    class SkillLevel {
        <<enumeration>>
        BEGINNER
        INTERMEDIATE
        ADVANCED
    }
    class RecipeSource {
        <<enumeration>>
        MEALDB
        CHEF
    }

    User <|-- Cook
    User <|-- Chef

    Chef "1" --> "*" Recipe : authors
    Recipe "1" --> "*" Review : has
    User "1" --> "*" Review : writes

    User "1" --> "*" Favorite : saves
    Recipe "1" --> "*" Favorite : saved in

    User "1" --> "*" Follow : follower
    Chef "1" --> "*" Follow : followed

    User ..> Role
    Cook ..> SkillLevel
    Recipe ..> RecipeSource
```