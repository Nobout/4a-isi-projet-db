##### **1. Utilisateurs (users)**

###### **Créer un compte standard :**

```python
user = User(username=username, password=hashed_password)
session.add(user)
session.commit()
```

###### **Créer un compte administrateur (CLI uniquement) :**

```python
admin = User(username=username, password=hashed_password, is_admin=True)
session.add(admin)
session.commit()
```

###### **Récupérer un utilisateur à la connexion :**

```python
user = session.exec(select(User).where(User.username == username)).first()
```

###### **Changer son mot de passe :**

```python
user = session.get(User, user_id)
user.password = new_hashed_password
session.add(user)
session.commit()
```

###### **Bloquer ou débloquer un utilisateur (admin) :**

```python
user = session.get(User, user_id)
user.is_blocked = is_blocked
session.add(user)
session.commit()
```

###### **Lister tous les utilisateurs (admin) :**

```python
users = session.exec(select(User)).all()
```

##### **2. Produits (products)**

###### **Ajouter un produit (admin) :**

```python
product = Product(name=name, price=price, stock=stock, is_available=is_available)
session.add(product)
session.commit()
```

###### **Afficher les produits disponibles (visiteurs / utilisateurs) :**

```python
products = session.exec(
    select(Product).where(Product.is_available == True, Product.stock > 0)
).all()
```

###### **Lister tous les produits (admin) :**

```python
products = session.exec(select(Product)).all()
```

###### **Modifier un produit ou son stock (admin) :**

```python
product = session.get(Product, product_id)
product.name = name
product.price = price
product.stock = stock
product.is_available = is_available
session.add(product)
session.commit()
```

###### **Décrémenter le stock lors d'une commande :**

```python
product = session.get(Product, product_id)
if product and product.stock >= quantity:
    product.stock -= quantity
    session.add(product)
    session.commit()
```

###### **Supprimer un produit (admin) :**

```python
product = session.get(Product, product_id)
session.delete(product)
session.commit()
```

##### **3. Menus (menus et menu_products)**

###### **Créer un menu (admin) :**

```python
menu = Menu(name=name, price=price, available_from=available_from, available_to=available_to)
session.add(menu)
session.commit()
```

###### **Associer un produit à un menu (admin) :**

```python
menu_product = MenuProduct(menu_id=menu_id, product_id=product_id, quantity=quantity)
session.add(menu_product)
session.commit()
```

###### **Afficher les menus valides à une date donnée :**

```python
menus = session.exec(
    select(Menu).where(
        (Menu.available_from == None) | (Menu.available_from <= target_date),
        (Menu.available_to == None) | (Menu.available_to >= target_date)
    )
).all()
```

###### **Récupérer la composition d'un menu :**

```python
results = session.exec(
    select(Product, MenuProduct.quantity)
    .join(MenuProduct, Product.id == MenuProduct.product_id)
    .where(MenuProduct.menu_id == menu_id)
).all()
```

###### **Supprimer un menu (admin) :**

```python
menu = session.get(Menu, menu_id)
session.delete(menu)
session.commit()
```

##### **4. Jours de fermeture (closing_days)**

###### **Ajouter un jour de fermeture (admin) :**

```python
closing_day = ClosingDay(date=date)
session.add(closing_day)
session.commit()
```

###### **Vérifier si une date de retrait est fermée :**

```python
is_closed = session.exec(
    select(ClosingDay).where(ClosingDay.date == pickup_date)
).first() is not None
```

###### **Lister tous les jours de fermeture :**

```python
closing_days = session.exec(
    select(ClosingDay).order_by(ClosingDay.date.asc())
).all()
```

###### **Supprimer un jour de fermeture (admin) :**

```python
closing_day = session.get(ClosingDay, closing_day_id)
session.delete(closing_day)
session.commit()
```

##### **5. Commandes (orders et order_items)**

###### **Créer l'en-tête de commande :**

```python
order = Order(user_id=user_id, pickup_date=pickup_date)
session.add(order)
session.commit()
```

###### **Ajouter un produit unitaire à la commande :**

```python
item = OrderItem(order_id=order.id, product_id=product_id, quantity=quantity)
session.add(item)
session.commit()
```

###### **Ajouter un menu à la commande :**

```python
item = OrderItem(order_id=order.id, menu_id=menu_id, quantity=quantity)
session.add(item)
session.commit()
```

###### **Voir les commandes d'un utilisateur :**

```python
orders = session.exec(
    select(Order)
    .where(Order.user_id == user_id)
    .order_by(Order.pickup_date.desc())
).all()
```

###### **Voir toutes les commandes avec le nom du client (admin) :**

```python
orders = session.exec(
    select(Order.id, User.username, Order.pickup_date, Order.status)
    .join(User, Order.user_id == User.id)
    .order_by(Order.pickup_date.asc())
).all()
```

###### **Voir le détail des articles d'une commande :**

```python
items = session.exec(
    select(OrderItem.id, OrderItem.quantity, Product.name, Menu.name)
    .outerjoin(Product, OrderItem.product_id == Product.id)
    .outerjoin(Menu, OrderItem.menu_id == Menu.id)
    .where(OrderItem.order_id == order.id)
).all()
```

###### **Changer le statut d'une commande (admin) :**

```python
order = session.get(Order, order_id)
order.status = new_status
session.add(order)
session.commit()
```
