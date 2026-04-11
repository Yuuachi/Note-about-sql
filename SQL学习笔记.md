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

## 1. JOIN 的五种类型

| JOIN 类型 | 说明 |
|-----------|------|
| `INNER JOIN` | 只返回两表都匹配的行 |
| `LEFT JOIN` | 返回左表所有行 + 右表匹配的行（不匹配则为 NULL） |
| `RIGHT JOIN` | 返回右表所有行 + 左表匹配的行（不匹配则为 NULL） |
| `FULL OUTER JOIN` | 返回两表所有行，不匹配的一侧为 NULL |
| `CROSS JOIN` | 返回两表的笛卡尔积（每行 × 每行） |

> MySQL 不支持 `FULL OUTER JOIN`，需要用 `LEFT JOIN UNION RIGHT JOIN` 模拟。

---

## 2. COALESCE

从左到右扫，返回第一个不是 NULL 的值，全是 NULL 才返回 NULL。
```sql
COALESCE(值1, 值2, 值3, ...)
```

### 常见用法
```sql
-- 替换 NULL 为默认值
SELECT COALESCE(salary, 0) FROM Employees

-- 链式兜底
SELECT COALESCE(nickname, first_name, '未知用户')

-- FULL JOIN 后两列合并取非 NULL 的那个
SELECT COALESCE(e.employee_id, s.employee_id)

-- 计算时防止 NULL 传染（NULL + 任何数 = NULL）
SELECT price * COALESCE(quantity, 0)
```

### 与其他函数对比

| 函数 | 参数个数 | 支持数据库 |
|------|---------|-----------|
| `COALESCE(a, b, c...)` | 多个 | 所有 SQL 标准 ✅ |
| `IFNULL(a, b)` | 只有2个 | MySQL / SQLite |
| `ISNULL(a, b)` | 只有2个 | SQL Server |

> 推荐用 COALESCE，SQL 标准，哪个数据库都能用。

---

## 3. 子查询别名与 ORDER BY

`COALESCE` 等处理后的列要起别名，`ORDER BY` 用别名排序，否则排的是原列（可能含 NULL）。
```sql
SELECT COALESCE(e.employee_id, s.employee_id) AS employee_id
FROM ...
ORDER BY employee_id ASC  -- 排的是处理后的值，正确
```

---

## 4. NOT IN 子查询

语义比 LEFT JOIN 更直白，适合"不在某个集合里"的场景。
```sql
SELECT employee_id
FROM Employees
WHERE salary < 30000
  AND manager_id IS NOT NULL
  AND manager_id NOT IN (SELECT employee_id FROM Employees)
```

> 注意：NOT IN 子查询结果含 NULL 时会出问题，确保子查询字段是主键或非空列。

---

## 5. 正则表达式（PostgreSQL 用 `~`）

### 常用符号

| 符号 | 含义 |
|------|------|
| `^` | 字符串开头 |
| `$` | 字符串结尾 |
| `*` | 0个或多个 |
| `+` | 1个或多个 |
| `?` | 0个或1个 |
| `{n}` | 恰好n个 |
| `{n,}` | n个或更多 |
| `{n,m}` | n到m个 |
| `[abc]` | 字符集合 |
| `[^abc]` | 排除字符集合 |
| `\.` | 转义点号（字面量） |
| `\y` | 单词边界 |

### 使用场景
```sql
-- 验证整个字段（如邮箱）：用 ^ 和 $
WHERE email ~ '^[a-zA-Z0-9_]+@[a-zA-Z]+\.com$'

-- 字段里包含某模式：不加 ^ $
WHERE description ~ 'SN[0-9]{4}-[0-9]{4}'

-- 精确边界截断（防止前后多出字符）：用 \y
WHERE description ~ '\ySN[0-9]{4}-[0-9]{4}\y'
```

### 常见坑

- `*` 允许零个，字段不能为空时要用 `+`
- `{4}` 只保证匹配4个，不阻止前后还有更多数字，要用 `\y` 截断
- `^` `$` 是整串匹配，用于"整个字段就是要验证的内容"，不能用于"包含某模式"

---

## 6. COUNT 的注意事项

- `COUNT(列名)`：不计 NULL，列全为 NULL 时结果为 0
- `COUNT(*)`：数行数，不受 NULL 影响
```sql
-- 错误：WHERE 已过滤成 NULL，COUNT(列名) 结果全为 0
WHERE return_date IS NULL
HAVING COUNT(return_date) = ...

-- 正确：用 COUNT(*) 数行
HAVING COUNT(*) = ...
```

---

## 7. WITH（CTE，公共表表达式）

给子查询起名字，方便复用，让代码更清晰。
```sql
WITH user_stats AS (
    SELECT user_id,
           COUNT(*) AS prompt_count,
           ROUND(AVG(tokens), 2) AS avg_tokens
    FROM prompts
    GROUP BY user_id
    HAVING COUNT(*) >= 3
)
SELECT * FROM user_stats WHERE ...
```

> `WITH xxx AS (...)` = 先建一张临时表，后面直接用表名引用。

---

## 8. DISTINCT JOIN vs EXISTS

两种写法都能实现"至少存在一个满足条件的记录"：
```sql
-- DISTINCT JOIN（更直观）
SELECT DISTINCT u.user_id, u.prompt_count, u.avg_tokens
FROM user_stats u JOIN prompts p ON p.user_id = u.user_id
WHERE p.tokens > u.avg_tokens
ORDER BY avg_tokens DESC, user_id ASC

-- EXISTS（语义化）
SELECT u.user_id, u.prompt_count, u.avg_tokens
FROM user_stats u
WHERE EXISTS (
    SELECT 1 FROM prompts p
    WHERE p.user_id = u.user_id
    AND p.tokens > u.avg_tokens
)
ORDER BY avg_tokens DESC, user_id ASC
```

> DISTINCT JOIN 更直观，EXISTS 更语义化，结果一样，按喜好选。

## 1. 窗口函数基础

### 基本结构
函数() OVER (PARTITION BY 分组列 ORDER BY 排序列 DESC)

### PARTITION BY vs GROUP BY
- GROUP BY = 压缩分类，多行变一行，关心每组的汇总结果
- PARTITION BY = 划区分类，行数不变，每行贴上组内计算结果

### 三种排名函数
| 函数 | 示例（100,100,90,80） | 特点 |
|------|----------------------|------|
| RANK() | 1,1,3,4 | 并列后跳号 |
| DENSE_RANK() | 1,1,2,3 | 并列后不跳号 |
| ROW_NUMBER() | 1,2,3,4 | 强制唯一，并列随机分 |

> 有并列且要全取 → DENSE_RANK；需要严格唯一序号 → ROW_NUMBER

### 窗口聚合函数
- COUNT(*) OVER (PARTITION BY col)  -- 组内行数
- SUM(col) OVER (PARTITION BY col)  -- 组内总和
- AVG(col) OVER (PARTITION BY col)  -- 组内平均
- MAX/MIN() OVER (PARTITION BY col) -- 组内最大/最小
- LAG/LEAD() OVER (PARTITION BY col ORDER BY col) -- 上/下一行的值

> 任何聚合 + OVER = 不压缩行的组内计算，不只是排名

---

## 2. CTE 子表

WITH cte AS (
    SELECT ...
)
SELECT * FROM cte WHERE ...

-- 多个CTE，后面可以引用前面
WITH a AS (...),
b AS (SELECT ... FROM a)
SELECT * FROM b

---

## 3. 常见坑

### 整数除法截断
- 1 / 3 = 0              ❌
- 1::numeric / 3 = 0.33  ✅

### COUNT 去重
- COUNT(player_id)          -- 数行数，有重复
- COUNT(DISTINCT player_id) -- 数不同值

### GROUP BY 用 id 而非 name
- GROUP BY e2.id, e2.name  ✅ 同名不同人不会被合并
- GROUP BY e2.name         ❌ 同名合并成一行

### ROUND 类型（PostgreSQL）
- ROUND(SUM(col)::numeric, 2)  ✅
- ROUND(SUM(col), 2)           ❌ double precision报错

---

## 4. LEFT JOIN 利用 NULL

FROM first_login f
LEFT JOIN Activity a
    ON f.player_id = a.player_id
    AND a.event_date = f.first_date + 1

-- COUNT(右表列) 自动跳过NULL
SELECT COUNT(a.player_id) / COUNT(f.player_id)

> 判断"有没有"类的题，LEFT JOIN + COUNT(右表列) 比多层嵌套干净

---

## 5. 双向关系用 UNION ALL

触发条件：同一列有两种角色（好友/转账/比赛）

WITH cte AS (
    SELECT requester_id AS id FROM RequestAccepted
    UNION ALL
    SELECT accepter_id AS id FROM RequestAccepted
)
SELECT id, COUNT(*) AS num
FROM cte
GROUP BY id
ORDER BY num DESC
LIMIT 1

- UNION    去重，计数题会漏数据
- UNION ALL 保留重复行，计数题用这个

---

## 6. 筛选重复/唯一值

-- 至少跟一个人相同
WHERE col IN (SELECT col FROM t GROUP BY col HAVING COUNT(*) > 1)

-- 跟所有人都不同
WHERE col IN (SELECT col FROM t GROUP BY col HAVING COUNT(*) = 1)

> 优化：用 COUNT(*) OVER (PARTITION BY col) 一次扫表贴标签，再 WHERE 过滤，避免多次扫表

## 7. 日期处理

```sql
-- 格式化为年月
TO_CHAR(trans_date, 'YYYY-MM') AS month

-- 日期加减
visited_on - INTERVAL '6 day'
visited_on + INTERVAL '1 month'
```

| 需求 | PostgreSQL | Pandas |
|------|-----------|--------|
| 格式化年月 | `TO_CHAR(date, 'YYYY-MM')` | `.dt.to_period('M')` |
| 取年/月 | `EXTRACT(YEAR/MONTH FROM date)` | `.dt.year / .dt.month` |
| 取星期 | `EXTRACT(DOW FROM date)` 0=周日 6=周六 | `.dt.dayofweek` |

---

## 8. CTE

多个 CTE 用逗号连接，不能写两个 WITH：

```sql
WITH cte1 AS (...),
cte2 AS (...)
SELECT ...
```

---

## 9. GROUP BY 补充

- GROUP BY 里可以直接塞函数：`GROUP BY TO_CHAR(trans_date, 'YYYY-MM')`
- 支持序号写法 `GROUP BY 1, 2`（PostgreSQL/MySQL 支持，Oracle/SQL Server 不支持）
- ⚠️ 生产环境慎用序号，列顺序变了语义悄悄变

SQL 执行顺序：`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY`
- GROUP BY 执行时 SELECT 还没执行，别名不能用在 GROUP BY
- ORDER BY 在 SELECT 之后，别名可以用

---

## 10. CASE WHEN 塞进聚合函数

```sql
-- 一次查询同时算全部和条件统计，避免多 CTE + JOIN
SUM(CASE WHEN state = 'approved' THEN amount ELSE 0 END) AS approved_total
COUNT(CASE WHEN state = 'approved' THEN 1 END) AS approved_count
```

---

## 11. 窗口函数滑动窗口

```sql
-- 累计求和，等价于 Pandas .cumsum()
SUM(amount) OVER (ORDER BY turn)

-- 滑动窗口（当前行往前6行共7行），等价于 Pandas .rolling(7).sum()
SUM(amount) OVER (ORDER BY visited_on ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)
```

- `ROWS BETWEEN` 只能连续数行，不能跳行
- 想只取工作日等特殊行，先 WHERE 过滤再套窗口函数

### 滑动窗口两种实现方式

**窗口函数**：定一个框沿数据滑动，数据库内部处理

**自连接**：每个日期用 BETWEEN 把窗口内的行 JOIN 进来，展开再聚合

```sql
JOIN Customer c
ON c.visited_on BETWEEN t1.visited_on - INTERVAL '6 day' AND t1.visited_on
GROUP BY t1.visited_on
```

- 两者结果等价，数据量大时自连接性能差
- ⚠️ 自连接只保证"6天前那天有数据"，不保证窗口内满7天，有边界漏洞
- 有重复日期数据时，要先按天 GROUP BY 聚合再做滑动窗口，否则窗口按行数不按天数


## 12. 没有记录也要报 0 的问题

**本质：LEFT JOIN + CASE/COALESCE 处理 NULL**

- `LEFT JOIN` 保留主表所有行，没有记录的用户列为 NULL
- `CASE WHEN` 在行级别把 NULL 消灭成 0
- `COALESCE` 在聚合结果级别兜底

```sql
SELECT s.user_id,
    ROUND(
        SUM(CASE WHEN c.action = 'confirmed' THEN 1 ELSE 0 END) / COUNT(s.user_id),
        2
    ) AS confirmation_rate
FROM Signups s
LEFT JOIN Confirmations c ON s.user_id = c.user_id
GROUP BY s.user_id
```

**NULL 出现在哪层，就在哪层消灭：**
- 行级别 NULL → `CASE` 在聚合内部处理
- 聚合结果 NULL → `COALESCE` 包在外面

---

## 13. CASE WHEN 直接嵌在聚合函数里

不需要 CTE 预处理，`SUM(CASE WHEN ... END)` 就是最终形态：

```sql
SELECT
    transaction_date,
    SUM(CASE WHEN amount % 2 = 1 THEN amount ELSE 0 END) AS odd_sum,
    SUM(CASE WHEN amount % 2 = 0 THEN amount ELSE 0 END) AS even_sum
FROM transactions
GROUP BY transaction_date
ORDER BY transaction_date
```

---

## 14. 相关子查询（Correlated Subquery）

子查询引用外层表别名，隐式做关联，**每行执行一次**，性能差：

```sql
SELECT s.user_id,
    COALESCE((
        SELECT ROUND(AVG(score), 2)
        FROM Confirmations c
        WHERE c.user_id = s.user_id
    ), 0) AS confirmation_rate
FROM Signups s
```

---

## 15. 窗口函数取首尾值

### LAST_VALUE 的坑

默认框架 `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`，框架随当前行动态扩张，`LAST_VALUE` 每行返回的都是自己。

**推荐方案：倒序 FIRST_VALUE，完全绕开问题**
```sql
FIRST_VALUE(score) OVER (PARTITION BY student_id, subject ORDER BY exam_date DESC)
```

`FIRST_VALUE` = 排序 + 取值一步完成，比 ROW_NUMBER 还要 JOIN 回去取值更简洁。

### 窗口概念区分

| 概念 | 作用 |
|------|------|
| `PARTITION BY` | 静态划分分组边界 |
| `ORDER BY`（窗口内） | 决定组内排序 |
| 窗口框架 | 动态决定每行参与计算的行范围，默认第一行到当前行 |