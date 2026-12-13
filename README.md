# Звіт з лабораторної роботи №5

## Загальна інформація
- ПІБ студента: Шавирін Ярослав Олексійович
- Група: ІПЗ-31
- Рівень виконання: 1

### Аналіз продуктивності трьох складних запитів (EXPLAIN ANALYZE)

Запит 1: Позиції меню з їхніми інгредієнтами, нормами витрат та поточними залишками на складі

![alt text](5/image-91.png)

Запит 2: Виторг та кількість чеків по кожному офіціанту і залу за оплаченими замовленнями

![alt text](5/image-92.png)

Запит 3: Сума продажів кожної позиції меню в оплачених замовленнях із порівнянням із середньою ціною меню

![alt text](5/image-93.png)

### Створення трьох індексів та перевірка покращення продуктивності

```sql
-- Індекс 1: прискорює фільтрацію замовлень за статусом і датою створення
CREATE INDEX idx_customer_orders_status_created
ON customer_orders (order_status, created_at);

-- Індекс 2: прискорює вибірку інгредієнтів рецепту за стравою та приєднання інгредієнтів
CREATE INDEX idx_recipe_lines_item_ingredient
ON recipe_lines (item_id, ingredient_id);

-- Індекс 3: прискорює з'єднання позицій чека із замовленнями та стравами
CREATE INDEX idx_order_lines_order_item
ON order_lines (order_id, item_id);
```

![alt text](5/image-94.png)

![alt text](5/image-95.png)

![alt text](5/image-96.png)

### Створення двох представлень

- Представлення 1: v_paid_orders_summary (деталізований звіт по оплачених замовленнях)

```sql
CREATE OR REPLACE VIEW v_paid_orders_summary AS
SELECT co.order_id,
       co.bill_number,
       co.created_at,
       co.pay_type,
       co.total_sum,
       w.full_name AS waiter_name,
       COALESCE(ts.table_code, 'TAKEAWAY') AS table_code,
       COALESCE(h.hall_name, 'Без залу') AS hall_name
FROM customer_orders co
JOIN waiters w ON co.waiter_id = w.waiter_id
LEFT JOIN table_spots ts ON co.table_id = ts.table_id
LEFT JOIN halls h ON ts.hall_id = h.hall_id
WHERE co.order_status = 'paid';
```

- Представлення 2: v_menu_recipes_stock (технологічні карти страв та залишки інгредієнтів)

```sql
CREATE OR REPLACE VIEW v_menu_recipes_stock AS
SELECT mi.item_id,
       mi.title AS dish_title,
       mi.dish_type,
       mi.unit_price,
       mi.available,
       i.ingredient_id,
       i.name AS ingredient_name,
       rl.needed_qty,
       i.measure_unit,
       i.stock_qty,
       i.min_qty
FROM menu_items mi
JOIN recipe_lines rl ON mi.item_id = rl.item_id
JOIN ingredients i ON rl.ingredient_id = i.ingredient_id;
```
Перевірка представлень


![alt text](5/image-97.png)

### Тригер автоматичного логування

- Крок 1. Таблиця логів

![alt text](5/image-98.png)

- Крок 2. Тригерна функція та сам тригер

![alt text](5/image-99.png)

- Перевірка роботи тригера

![alt text](5/image-100.png)

### Створення нового користувача з обмеженими правами доступу

![alt text](5/image-101.png)


- Перевірка прав нового користувача

![alt text](5/image-102.png)

## Висновки
# Що було реалізовано
У ході виконаної роботи для предметної області «База даних ресторану» було реалізовано повний цикл проєктування, фізичного створення та початкової оптимізації й адміністрування реляційної бази даних у PostgreSQL (restoran_db):

Концептуальна модель (ER-діаграма): розроблено модель із 8 сутностей (HALL, TABLE_SPOT, WAITER, MENU_ITEM, INGREDIENT, RECIPE_LINE, CUSTOMER_ORDER, ORDER_LINE) у нотації Mermaid з визначенням первинних ключів, типів зв'язків (1:N та розкритих M:N через проміжні таблиці) і кардинальності.

Логічна схема у 3НФ: перетворено концептуальну модель у нормалізовані таблиці з дотриманням вимог 1НФ, 2НФ та 3НФ (усунення зайвого дублювання даних, збереження історичної ціни позиції у чеку).

Фізична реалізація в PostgreSQL: створено 8 зв'язаних таблиць (halls, table_spots, waiters, menu_items, ingredients, recipe_lines, customer_orders, order_lines) із відповідними типами даних (SERIAL, VARCHAR, INT, NUMERIC, BOOLEAN, TIMESTAMP), обмеженнями цілісності (PRIMARY KEY, NOT NULL, UNIQUE, CHECK) та зовнішніми ключами (FOREIGN KEY з правилами ON DELETE RESTRICT, ON DELETE CASCADE, ON DELETE SET NULL).

Аналіз продуктивності та оптимізація (Лаб. 5, Рівень 1): підготовлено та виконано аналіз трьох складних запитів через EXPLAIN ANALYZE (зокрема з фіксацією планів виконання та метрик Planning Time і Execution Time), сформовано три індекси (idx_customer_orders_status_created, idx_recipe_lines_item_ingredient, idx_order_lines_order_item), два представлення (v_paid_orders_summary, v_menu_recipes_stock), таблицю аудиту menu_audit_log із тригером trg_menu_items_audit для автоматичного логування операцій INSERT і UPDATE, а також сценарій створення обмеженого користувача restaurant_waiter_app.
