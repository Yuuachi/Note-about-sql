# SQL 学习笔记

---

## 一、SQL 执行顺序

```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

- `ORDER BY` 在 `SELECT` **之后**执行，所以 SELECT 里定义的别名，ORDER BY 可以直接用。

---

## 二、增删改

### INSERT 插入
```sql
-- 插入一行
INSERT INTO Users (id, name) VALUES (1, 'Alice');

-- 插入多行
INSERT INTO Users (id, name) VALUES (1, 'Alice'), (2, 'Bob');
```

### DELETE 删除
```sql
-- 删除指定行
DELETE FROM Users WHERE id = 1;

-- 删除所有行（慎用！）
DELETE FROM Users;
```

### UPDATE 修改
```sql
-- 修改一个字段
UPDATE Users SET name = 'Alice2' WHERE id = 1;

-- 修改多个字段
UPDATE Users SET name = 'Alice2', age = 25 WHERE id = 1;
```

> ⚠️ DELETE 和 UPDATE **忘写 WHERE** 会影响整张表！

---

## 三、COALESCE

处理 NULL 值，NULL 替换为指定默认值。

```sql
COALESCE(字段, 默认值)

-- 例：distance 为 NULL 时返回 0
COALESCE(distance, 0)
```

> ⚠️ 常见错误：写成 `COALESCE=(distance,0)`，多了等号。

---

## 四、NULL 排序问题

PostgreSQL 中 `ORDER BY ... DESC` 时，**NULL 默认排在最前面**。

解决方法：用 COALESCE 处理后的别名来排序：

```sql
-- ❌ 错误：total_distance 可能是 NULL，会排到最前
ORDER BY total_distance DESC

-- ✅ 正确：travelled_distance 已经 COALESCE 处理为 0
ORDER BY travelled_distance DESC
```

---

## 五、STRING_AGG 字符串聚合

把同一组的多行字符串用分隔符拼成一行，类似 SUM 之于数字。

```sql
STRING_AGG(字段, '分隔符' ORDER BY 排序字段)

-- 例：同一日期的产品名按字母序拼在一起
STRING_AGG(DISTINCT product, ',' ORDER BY product)
```

**配合 GROUP BY 使用：**
```sql
SELECT
    sell_date,
    COUNT(DISTINCT product) AS num_sold,
    STRING_AGG(DISTINCT product, ',' ORDER BY product) AS products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date;
```

---

## 六、正则表达式（Regex）

PostgreSQL 用 `~` 匹配正则，`!~` 表示不匹配。

```sql
WHERE mail ~ '^[A-Za-z][A-Za-z0-9._-]*@leetcode\.com$'
WHERE mail !~ '正则表达式'
```

### 常用符号速查

| 符号 | 含义 |
|------|------|
| `^` | 字符串开头 |
| `$` | 字符串结尾 |
| `[A-Z]` | 大写字母 |
| `[a-z]` | 小写字母 |
| `[0-9]` | 数字 |
| `[A-Za-z0-9]` | 字母或数字 |
| `[._-]` | `.` 或 `_` 或 `-` |
| `*` | 0 个或多个 |
| `+` | 1 个或多个 |
| `?` | 0 个或 1 个 |
| `\.` | 转义，匹配字面量 `.` |

### 邮箱校验例子拆解

```
^[A-Za-z][A-Za-z0-9._-]*@leetcode\.com$
```

| 片段 | 含义 |
|------|------|
| `^` | 开头 |
| `[A-Za-z]` | 第一个字符必须是字母 |
| `[A-Za-z0-9._-]*` | 后面可以是字母/数字/下划线/点/破折号，零个或多个 |
| `@leetcode\.com` | 固定域名，`.` 要转义 |
| `$` | 结尾 |

## INITCAP
相当于Python的 .title()
首字母大写，其余全小写

aLice → Alice
bOB   → Bob

用法：
SELECT user_id, INITCAP(name) FROM Users ORDER BY user_id

## 字符串函数对照

| SQL | Python | 作用 |
|-----|--------|------|
| INITCAP(name) | .title() | 每个单词首字母大写 |
| UPPER(str) | .upper() | 全部大写 |
| LOWER(str) | .lower() | 全部小写 |
| CONCAT(a,b) | a + b | 拼接多个字段 |
Python:  "M" + "arry ann"
SQL:     "M" || "arry ann"

## 只让第一个字母大写（不用INITCAP）
INITCAP会让每个单词首字母都大写，遇到空格就失效
要用：
UPPER(LEFT(name,1)) || LOWER(SUBSTRING(name,2))
→ 第一个字母大写 + 剩下全小写

## INITCAP适用场景
名字里没有空格时用，有空格慎用

# SQL 字符串长度函数

| 数据库 | 函数 |
|---|---|
| PostgreSQL | `LENGTH()` |
| MySQL | `LENGTH()` |
| SQL Server | `LEN()` |
| Oracle | `LENGTH()` |

## COUNT DISTINCT（计算唯一值数量）

-- 错误写法（PostgreSQL 不支持）
unique(column)

-- 正确写法
COUNT(DISTINCT column)

## INNER JOIN 的 NULL 行为

INNER JOIN 只看 ON 条件里的字段，其他字段有没有 null 无所谓。

- ON 条件能匹配 → 保留整行
- ON 条件匹配不上 → 整行丢弃

## 窗口函数

### 基本语法
函数名() OVER (PARTITION BY 列 ORDER BY 列 DESC)

- PARTITION BY — 分组（相当于窗口版的 GROUP BY，但保留所有行）
- ORDER BY — 组内排序
- OVER — 固定搭配，定义窗口范围

### GROUP BY vs PARTITION BY
| | GROUP BY | PARTITION BY |
|---|---|---|
| 作用 | 分组并折叠行 | 分组但保留所有行 |
| 结果行数 | 每组只剩一行 | 原表行数不变 |
| 理解 | 聚合压缩 | 算完贴回每一行 |

### 常见窗口函数
| 函数 | 括号 | 说明 |
|---|---|---|
| RANK() | 空 | 排名（并列跳号） |
| DENSE_RANK() | 空 | 排名（并列不跳号） |
| ROW_NUMBER() | 空 | 行号 |
| SUM(col) | 有参数 | 分组求和 |
| LAG(col, n) | 有参数 | 取前n行的值 |

---

## 宽表转长表（Unpivot）

### PostgreSQL — UNNEST 双数组
SELECT product_id, store, price
FROM Products,
UNNEST(
    ARRAY['store1', 'store2', 'store3'],
    ARRAY[store1, store2, store3]
) AS t(store, price)
WHERE price IS NOT NULL

### SQL Server / Oracle / BigQuery — 原生 UNPIVOT
SELECT product_id, store, price
FROM Products
UNPIVOT (price FOR store IN (store1, store2, store3))

### MySQL — 只能 UNION ALL
SELECT product_id, 'store1' AS store, store1 AS price FROM Products WHERE store1 IS NOT NULL
UNION ALL
SELECT product_id, 'store2' AS store, store2 AS price FROM Products WHERE store2 IS NOT NULL

### pandas 对应
df.melt(id_vars='product_id', var_name='store', value_name='price').dropna()
# melt = 宽→长，pivot = 长→宽

---

## CASE WHEN
SELECT employee_id,
    CASE WHEN 条件1 THEN 值1
         WHEN 条件2 THEN 值2
         ELSE 默认值
    END AS 列别名
FROM 表

---

## 运算符
### 算术
+  -  *  /  %（取模）
# Oracle 取模用 MOD(n, 2) 函数

### 比较
=  !=  <>  >  >=  <  <=
BETWEEN a AND b
IN (...)
IS NULL / IS NOT NULL
LIKE 'M%'   -- % 多个字符，_ 单个字符

### 逻辑
AND  OR  NOT

### 注意
- 判断 NULL 只能用 IS NULL，不能用 = NULL

---

## 日期处理

### 提取年份（推荐，比 BETWEEN 简洁）
WHERE EXTRACT(YEAR FROM time_stamp) = 2020
-- 或
WHERE DATE_PART('year', time_stamp) = 2020

### BETWEEN 写法（容易写错边界）
WHERE time_stamp BETWEEN '2020-01-01 00:00:00' AND '2020-12-31 23:59:59'