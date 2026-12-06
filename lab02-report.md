# Лабораторна робота 2. Створення складних SQL запитів

## Загальна інформація

**Здобувач освіти:** Морозюк Микола Вікторович  
**Група:** ІПЗ-32  
**Обраний рівень складності:** 3

## Виконання завдань


### 2. З'єднання таблиць

#### 1. INNER JOIN: товари з категоріями та постачальниками

```sql
SELECT p.product_name, c.category_name, s.company_name, p.unit_price
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY c.category_name, p.product_name;
```

Пояснення: Складність O(n·log n) через сортування; з'єднання за первинними ключами використовують індекси.

![Результат запиту 1](q01.png)

#### 2. LEFT JOIN: усі клієнти, включно з тими, хто без замовлень

```sql
SELECT c.contact_name, c.customer_type, r.region_name, COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN regions r ON c.region_id = r.region_id
GROUP BY c.customer_id, c.contact_name, c.customer_type, r.region_name
ORDER BY order_count DESC;
```

![Результат запиту 2](q02.png)

#### 3. Множинне з'єднання: деталі замовлень (6 таблиць)

```sql
SELECT o.order_id, o.order_date, cu.contact_name AS customer,
       e.last_name AS manager, p.product_name, cat.category_name,
       oi.quantity, oi.unit_price, oi.discount,
       ROUND(oi.quantity * oi.unit_price * (1 - oi.discount), 2) AS line_total
FROM orders o
JOIN customers cu ON o.customer_id = cu.customer_id
JOIN employees e ON o.employee_id = e.employee_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
JOIN categories cat ON p.category_id = cat.category_id
ORDER BY o.order_id, p.product_name;
```

Пояснення: Повна картина кожного рядка замовлення: клієнт, менеджер, товар, категорія, сума з урахуванням знижки.

![Результат запиту 3](q03.png)


### 3. Агрегатні функції

#### 4. Кількість товарів і ціни за категоріями

```sql
SELECT c.category_name, COUNT(p.product_id) AS product_count,
       ROUND(AVG(p.unit_price),2) AS avg_price, MIN(p.unit_price) AS min_price, MAX(p.unit_price) AS max_price
FROM categories c
LEFT JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY product_count DESC;
```

![Результат запиту 4](q04.png)

#### 5. Загальні продажі за регіонами (SUM, GROUP BY, HAVING)

```sql
SELECT r.region_name, ROUND(SUM(oi.quantity * oi.unit_price * (1 - oi.discount)),2) AS total_sales,
       COUNT(DISTINCT o.order_id) AS orders_count
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN customers cu ON o.customer_id = cu.customer_id
JOIN regions r ON cu.region_id = r.region_id
GROUP BY r.region_name
HAVING SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) > 100000
ORDER BY total_sales DESC;
```

Пояснення: HAVING відсікає регіони з продажами менше 100 000 грн.

![Результат запиту 5](q05.png)

#### 6. Постачальники з кількістю товарів більше 2

```sql
SELECT s.company_name, COUNT(p.product_id) AS products_count
FROM suppliers s
JOIN products p ON s.supplier_id = p.supplier_id
GROUP BY s.supplier_id, s.company_name
HAVING COUNT(p.product_id) > 2
ORDER BY products_count DESC;
```

![Результат запиту 6](q06.png)


### 4. Базові підзапити

#### 7. Товари дорожчі за середню ціну своєї категорії

```sql
SELECT p.product_name, p.unit_price, c.category_name
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
WHERE p.unit_price > (SELECT AVG(p2.unit_price) FROM products p2 WHERE p2.category_id = p.category_id)
ORDER BY c.category_name, p.unit_price DESC;
```

Пояснення: Корельований підзапит: виконується для кожного рядка зовнішнього запиту.

![Результат запиту 7](q07.png)

#### 8. Клієнти із замовленнями у 2024 році (підзапит з IN)

```sql
SELECT contact_name, city FROM customers
WHERE customer_id IN (SELECT customer_id FROM orders WHERE EXTRACT(YEAR FROM order_date) = 2024)
ORDER BY contact_name;
```

![Результат запиту 8](q08.png)

#### 9. Підзапит у SELECT: кількість проданих одиниць товару

```sql
SELECT p.product_name, p.unit_price,
       (SELECT COALESCE(SUM(oi.quantity),0) FROM order_items oi WHERE oi.product_id = p.product_id) AS total_sold
FROM products p ORDER BY total_sold DESC, p.product_name;
```

![Результат запиту 9](q09.png)

#### 10. EXISTS: товари, які ніколи не замовляли

```sql
SELECT p.product_name FROM products p
WHERE NOT EXISTS (SELECT 1 FROM order_items oi WHERE oi.product_id = p.product_id);
```

![Результат запиту 10](q10.png)


### 5. Рівень 2

#### 11. RIGHT JOIN: категорії та наявність товарів

```sql
SELECT c.category_name, COUNT(p.product_id) AS products_count, COALESCE(ROUND(AVG(p.unit_price),2),0) AS avg_price
FROM products p
RIGHT JOIN categories c ON p.category_id = c.category_id
GROUP BY c.category_id, c.category_name
ORDER BY products_count DESC;
```

Пояснення: Категорії без товарів теж потрапляють у результат.

![Результат запиту 11](q11.png)

#### 12. FULL OUTER JOIN: товари та позиції замовлень

```sql
SELECT p.product_name, oi.order_id
FROM products p FULL OUTER JOIN order_items oi ON p.product_id = oi.product_id
WHERE p.product_id IS NULL OR oi.order_id IS NULL;
```

Пояснення: Показує розбіжності між довідником товарів і продажами.

![Результат запиту 12](q12.png)

#### 13. Self-join: співробітники та їхні керівники

```sql
SELECT e1.first_name || ' ' || e1.last_name AS employee, e1.title AS employee_title,
       e2.first_name || ' ' || e2.last_name AS manager, e2.title AS manager_title
FROM employees e1 LEFT JOIN employees e2 ON e1.reports_to = e2.employee_id
ORDER BY e2.last_name, e1.last_name;
```

![Результат запиту 13](q13.png)

#### 14. Умовне з'єднання: тільки доставлені замовлення в ON

```sql
SELECT c.contact_name, COUNT(o.order_id) AS delivered_orders
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id AND o.order_status = 'delivered'
GROUP BY c.customer_id, c.contact_name ORDER BY delivered_orders DESC, c.contact_name;
```

Пояснення: Умова в ON (а не в WHERE) зберігає клієнтів без доставлених замовлень.

![Результат запиту 14](q14.png)

#### 15. Ранжування: RANK, DENSE_RANK, ROW_NUMBER

```sql
SELECT p.product_name, c.category_name, p.unit_price,
       RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS price_rank,
       DENSE_RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS price_dense_rank,
       ROW_NUMBER() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS row_num
FROM products p JOIN categories c ON p.category_id = c.category_id
ORDER BY c.category_name, p.unit_price DESC;
```

![Результат запиту 15](q15.png)

#### 16. LAG/LEAD: порівняння замовлень клієнта з попереднім

```sql
SELECT o.customer_id, o.order_id, o.order_date,
       LAG(o.order_date) OVER w AS prev_order_date,
       o.order_date - LAG(o.order_date) OVER w AS days_since_prev,
       LEAD(o.order_date) OVER w AS next_order_date
FROM orders o
WINDOW w AS (PARTITION BY o.customer_id ORDER BY o.order_date)
ORDER BY o.customer_id, o.order_date;
```

![Результат запиту 16](q16.png)


### 6. Рівень 3

#### 17. Матеріалізоване представлення mv_monthly_sales

```sql
CREATE MATERIALIZED VIEW mv_monthly_sales AS
SELECT EXTRACT(YEAR FROM o.order_date) AS year, EXTRACT(MONTH FROM o.order_date) AS month,
       c.category_name, r.region_name,
       SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) AS total_revenue,
       COUNT(DISTINCT o.order_id) AS orders_count,
       AVG(oi.quantity * oi.unit_price * (1 - oi.discount)) AS avg_order_value
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
JOIN categories c ON p.category_id = c.category_id
JOIN customers cu ON o.customer_id = cu.customer_id
LEFT JOIN regions r ON cu.region_id = r.region_id
WHERE o.order_status = 'delivered'
GROUP BY year, month, c.category_name, r.region_name;
```

![Результат запиту 17](q17.png)

#### 18. Індекс для матеріалізованого представлення

```sql
CREATE INDEX idx_mv_monthly_sales_date ON mv_monthly_sales(year, month);
```

![Результат запиту 18](q18.png)

#### 19. Вибірка з mv_monthly_sales

```sql
SELECT year, month, category_name, region_name, ROUND(total_revenue,2) AS revenue, orders_count FROM mv_monthly_sales ORDER BY year, month, revenue DESC;
```

Пояснення: Дані попередньо обраховані; оновлюються командою REFRESH MATERIALIZED VIEW.

![Результат запиту 19](q19.png)

#### 20. Рекурсивний CTE: ієрархія керівників

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT employee_id, first_name, last_name, title, reports_to, 0 AS level,
           CAST(last_name || ' ' || first_name AS VARCHAR(1000)) AS hierarchy_path
    FROM employees WHERE reports_to IS NULL
    UNION ALL
    SELECT e.employee_id, e.first_name, e.last_name, e.title, e.reports_to, eh.level + 1,
           CAST(eh.hierarchy_path || ' -> ' || e.last_name || ' ' || e.first_name AS VARCHAR(1000))
    FROM employees e JOIN employee_hierarchy eh ON e.reports_to = eh.employee_id
)
SELECT level, hierarchy_path FROM employee_hierarchy ORDER BY hierarchy_path;
```

![Результат запиту 20](q20.png)

#### 21. Збережена функція для параметризованої аналітики (створення)

```sql
CREATE OR REPLACE FUNCTION sales_by_category(p_category TEXT)
RETURNS TABLE(product_name TEXT, units_sold BIGINT, revenue NUMERIC) AS $$
  SELECT p.product_name::TEXT, SUM(oi.quantity), ROUND(SUM(oi.quantity*oi.unit_price*(1-oi.discount)),2)
  FROM products p
  JOIN categories c ON c.category_id = p.category_id
  JOIN order_items oi ON oi.product_id = p.product_id
  WHERE c.category_name = p_category
  GROUP BY p.product_name ORDER BY 3 DESC;
$$ LANGUAGE sql;
```

![Результат запиту 21](q21.png)

#### 22. Виклик функції для категорії «Смартфони та телефони»

```sql
SELECT * FROM sales_by_category('Смартфони та телефони');
```

![Результат запиту 22](q22.png)


### 7. Аналіз продуктивності

#### 23. EXPLAIN ANALYZE: запит з багатьма з'єднаннями

```sql
EXPLAIN ANALYZE
SELECT o.order_id, cu.contact_name, p.product_name
FROM orders o JOIN customers cu ON o.customer_id = cu.customer_id
JOIN order_items oi ON o.order_id = oi.order_id JOIN products p ON oi.product_id = p.product_id
WHERE o.order_status = 'delivered';
```

Пояснення: Для малого обсягу даних планувальник обирає Hash Join / Seq Scan — індекси вигідні лише на великих таблицях.

![Результат запиту 23](q23.png)

#### 24. Створення індексу для оптимізації

```sql
CREATE INDEX IF NOT EXISTS idx_orders_status_date ON orders(order_status, order_date);
```

Пояснення: Складений індекс прискорює фільтр за статусом із сортуванням за датою.

![Результат запиту 24](q24.png)

#### 25. EXPLAIN ANALYZE після додавання індексу

```sql
EXPLAIN ANALYZE SELECT order_id, order_date FROM orders WHERE order_status = 'delivered' ORDER BY order_date;
```

![Результат запиту 25](q25.png)


## Висновки

Опановано JOIN усіх типів, агрегатні функції, підзапити, віконні функції, CTE (у т.ч. рекурсивні), матеріалізовані представлення та збережені функції. За допомогою EXPLAIN ANALYZE проаналізовано плани виконання.

**Оцінка складності та оптимізація**: найдорожчі запити — багатотабличні JOIN з GROUP BY (хеш-з'єднання, сортування) та корельовані підзапити (вторинне сканування для кожного рядка). Їх можна оптимізувати індексами за зовнішніми ключами, заміною корельованих підзапитів віконними функціями та використанням матеріалізованих представлень.

**Самооцінка**: 5

**Обґрунтування**: виконано завдання всіх трьох рівнів.
