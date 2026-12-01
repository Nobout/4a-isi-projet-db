# 4a-isi-projet-db

* TEST ZEBI
* Repo de la db : https://github.com/Nobout/4a-isi-projet-db
* Repo du back : https://github.com/merveilleKM/4a-isi-projet-back
* Repo du front : https://github.com/LDylanGit/4a-isi-projet-front

---

```mermaid
erDiagram
    users {
        int id PK
        string username UK
        string password
        boolean is_admin
        boolean is_blocked
    }

    products {
        int id PK
        string name
        float price
        int stock
        boolean is_available
    }

    menus {
        int id PK
        string name
        float price
        date available_from
        date available_to
    }

    menu_products {
        int menu_id PK, FK
        int product_id PK, FK
        int quantity
    }

    orders {
        int id PK
        int user_id FK
        date pickup_date
        string status
    }

    order_items {
        int id PK
        int order_id FK
        int product_id FK
        int menu_id FK
        int quantity
    }

    closing_days {
        int id PK
        date date UK
    }

    users ||--o{ orders : "passe"
    orders ||--|{ order_items : "contient"
    products ||--o{ order_items : "est commandé dans"
    menus ||--o{ order_items : "est commandé dans"
    menus ||--o{ menu_products : "est composé de"
    products ||--o{ menu_products : "appartient à"
```
