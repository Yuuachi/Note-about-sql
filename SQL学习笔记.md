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