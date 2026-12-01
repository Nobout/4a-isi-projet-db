##### **1. Utilisateurs (users)**

###### **Créer un compte standard :**

```sql
INSERT INTO users (username, password) VALUES (?, ?);
```

###### **Créer un compte administrateur (CLI uniquement) :**

```sql
INSERT INTO users (username, password, is_admin) VALUES (?, ?, 1);
```

###### **Récupérer un utilisateur à la connexion :**

```sql
SELECT id, username, password, is_admin, is_blocked FROM users WHERE username = ?;
```

###### **Changer son mot de passe :**

```sql
UPDATE users SET password = ? WHERE id = ?;
```

###### **Bloquer ou débloquer un utilisateur (admin) :**

```sql
UPDATE users SET is_blocked = ? WHERE id = ?;
```

###### **Lister tous les utilisateurs (admin) :**

```sql
SELECT id, username, is_admin, is_blocked FROM users;
```

##### **2. Produits (products)**

###### **Ajouter un produit (admin) :**

```sql
INSERT INTO products (name, price, stock, is_available) VALUES (?, ?, ?, ?);
```

###### **Afficher les produits disponibles (visiteurs / utilisateurs) :**

```sql
SELECT id, name, price, stock FROM products WHERE is_available = 1 AND stock > 0;
```

###### **Lister tous les produits (admin) :**

```sql
SELECT * FROM products;
```

###### **Modifier un produit ou son stock (admin) :**

```sql
UPDATE products SET name = ?, price = ?, stock = ?, is_available = ? WHERE id = ?;
```

###### **Décrémenter le stock lors d'une commande :**

```sql
UPDATE products SET stock = stock - ? WHERE id = ? AND stock >= ?;
```

###### **Supprimer un produit (admin) :**

```sql
DELETE FROM products WHERE id = ?;
```

##### **3. Menus (menus et menu_products)**

###### **Créer un menu (admin) :**

```sql
INSERT INTO menus (name, price, available_from, available_to) VALUES (?, ?, ?, ?);
```

###### **Associer un produit à un menu (admin) :**

```sql
INSERT INTO menu_products (menu_id, product_id, quantity) VALUES (?, ?, ?);
```

###### **Afficher les menus valides à une date donnée :**

```sql
SELECT * FROM menus WHERE (available_from IS NULL OR available_from <= ?) AND (available_to IS NULL OR available_to >= ?);
```

###### **Récupérer la composition d'un menu :**

```sql
SELECT p.id, p.name, p.stock, p.is_available, mp.quantity FROM products p JOIN menu_products mp ON p.id = mp.product_id WHERE mp.menu_id = ?;
```

###### **Supprimer un menu (admin) :**

```sql
DELETE FROM menus WHERE id = ?;
```

##### **4. Jours de fermeture (closing_days)**

###### **Ajouter un jour de fermeture (admin) :**

```sql
INSERT INTO closing_days (date) VALUES (?);
```

###### **Vérifier si une date de retrait est fermée :**

```sql
SELECT 1 FROM closing_days WHERE date = ?;
```

###### **Lister tous les jours de fermeture :**

```sql
SELECT * FROM closing_days ORDER BY date ASC;
```

###### **Supprimer un jour de fermeture (admin) :**

```sql
DELETE FROM closing_days WHERE id = ?;
```

##### **5. Commandes (orders et order_items)**

###### **Créer l'en-tête de commande :**

```sql
INSERT INTO orders (user_id, pickup_date) VALUES (?, ?);
```

###### **Ajouter un produit unitaire à la commande :**

```sql
INSERT INTO order_items (order_id, product_id, quantity) VALUES (?, ?, ?);
```

###### **Ajouter un menu à la commande :**

```sql
INSERT INTO order_items (order_id, menu_id, quantity) VALUES (?, ?, ?);
```

###### **Voir les commandes d'un utilisateur :**

```sql
SELECT * FROM orders WHERE user_id = ? ORDER BY pickup_date DESC;
```

###### **Voir toutes les commandes avec le nom du client (admin) :**

```sql
SELECT o.id, u.username, o.pickup_date, o.status FROM orders o JOIN users u ON o.user_id = u.id ORDER BY o.pickup_date ASC;
```

###### **Voir le détail des articles d'une commande :**

```sql
SELECT oi.id, oi.quantity, p.name AS product_name, m.name AS menu_name FROM order_items oi LEFT JOIN products p ON oi.product_id = p.id LEFT JOIN menus m ON oi.menu_id = m.id WHERE oi.order_id = ?;
```

###### **Changer le statut d'une commande (admin) :**

```sql
UPDATE orders SET status = ? WHERE id = ?;
```