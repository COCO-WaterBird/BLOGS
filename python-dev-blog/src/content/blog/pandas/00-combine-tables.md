---
title: "Pandas 数据合并与处理"
description: "详细介绍 Pandas 中表格合并（merge）、拼接（concat）、缺失值处理及条件筛选等常用操作"
pubDate: "2026-06-05"
category: "Pandas"
series: "Pandas 数据处理入门"
order: 1
tags: ["Python", "Pandas", "数据处理"]
cover: "https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=1200&h=400&fit=crop"
---

在数据分析工作中，我们经常需要将多个数据表合并在一起，或者对数据中的缺失值进行处理。本文将详细介绍 Pandas 中最常用的数据合并与处理方法。

## 环境准备

首先，安装 Pandas 库：

```bash
pip install pandas
```

然后导入 Pandas：

```python
import pandas as pd
```

## 一、创建数据表

让我们创建两个示例数据表来演示各种操作。

### 第一个数据表：基本信息

```python
data1 = {
    'ID': [1, 2, 3],
    'Name': ['Alice', 'Bob', 'Charlie'],
    'Age': [25, 30, 35]
}

df1 = pd.DataFrame(data1)
```

| ID | Name    | Age |
|----|---------|-----|
| 1  | Alice   | 25  |
| 2  | Bob     | 30  |
| 3  | Charlie | 35  |

### 第二个数据表：详细信息

```python
data2 = {
    'ID': [1, 2, 4],
    'Gender': ['F', 'M', 'M'],
    'Salary': [50000, 60000, 70000]
}

df2 = pd.DataFrame(data2)
```

| ID | Gender | Salary |
|----|--------|--------|
| 1  | F      | 50000  |
| 2  | M      | 60000  |
| 4  | M      | 70000  |

## 二、数据合并

### 1. 使用 merge 方法

`merge()` 方法类似于 SQL 中的 JOIN，用于基于共同列合并两个表。

#### 连接类型（how 参数）

| 类型   | 说明                           |
|--------|--------------------------------|
| `inner` | 内连接：只保留两边都有的行     |
| `left`  | 左连接：保留左表所有行          |
| `right` | 右连接：保留右表所有行          |
| `outer` | 外连接：保留所有行              |

#### 示例：内连接

基于 `ID` 列，只保留两个表都有的行：

```python
merged_df = pd.merge(df1, df2, on='ID', how='inner')
```

**输出结果：**

| ID   | Name  | Age | Gender | Salary |
|------|-------|-----|--------|--------|
| 1    | Alice | 25  | F      | 50000  |
| 2    | Bob   | 30  | M      | 60000  |

> 💡 **提示**：只有 ID 为 1 和 2 的行在两个表中都存在，所以结果只包含这两行。

### 2. 使用 concat 方法

`concat()` 方法用于沿指定轴拼接数据框。

#### 按行拼接（纵向追加）

添加新记录，表变长，依赖列名对齐：

```python
row_concat_df = pd.concat([df1, df2], axis=0, ignore_index=True)
```

#### 按列拼接（横向扩展）

添加新字段，表变宽，依赖行索引对齐：

```python
col_concat_df = pd.concat([df1, df2], axis=1)
```

## 三、缺失值处理

### 1. 填充特定值

用指定值（如 0）填充所有缺失值：

```python
merged_df['Age'] = merged_df['Age'].fillna(0)
```

### 2. 前向填充（Forward Fill）

用前一个有效值填充缺失值：

```python
merged_df['Age'] = merged_df['Age'].ffill()
```

**示例：**

假设 `Age` 列原数据：

| 行号 | Age |
|------|-----|
| 0    | 25  |
| 1    | NaN |
| 2    | NaN |
| 3    | 30  |

使用 `ffill()` 后：

| 行号 | Age |
|------|-----|
| 0    | 25  |
| 1    | 25  |
| 2    | 25  |
| 3    | 30  |

### 3. 后向填充（Backward Fill）

用后一个有效值填充缺失值：

```python
merged_df['Age'] = merged_df['Age'].bfill()
```

**示例：**

| 行号 | Age |
|------|-----|
| 0    | 25  |
| 1    | 30  |
| 2    | 30  |
| 3    | 30  |

> 💡 **提示**：前向填充适合时间序列数据，后向填充适合静态数据集。

## 四、删除缺失值

### 1. 删除包含缺失值的行

```python
merged_df = merged_df.dropna()
```

### 2. 删除包含缺失值的列

```python
merged_df = merged_df.dropna(axis=1)
```

## 五、条件筛选

### 1. 单条件筛选

只保留 `Salary` 大于 50000 的行：

```python
filtered_df = merged_df[merged_df['Salary'] > 50000]
```

### 2. 多条件筛选

组合多个条件（注意：每个条件要用括号括起来，用 `&` 表示 AND，用 `|` 表示 OR）：

```python
filtered_df = merged_df[(merged_df['Salary'] > 50000) & (merged_df['Age'] < 35)]
```

## 总结

本文介绍了 Pandas 中常用的数据处理操作：

| 操作 | 方法 | 用途 |
|------|------|------|
| 表合并 | `merge()` | 基于共同列合并两个表 |
| 表拼接 | `concat()` | 按行或列拼接多个表 |
| 填充缺失值 | `fillna()` | 用指定值或插值填充 |
| 删除缺失值 | `dropna()` | 删除包含缺失值的行/列 |
| 条件筛选 | 布尔索引 | 根据条件筛选数据行 |

掌握这些基础操作，能让你在数据分析工作中更加得心应手！
