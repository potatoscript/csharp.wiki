# 🥔 **LINQ (Language Integrated Query) in C#** 🥔

---

## 🎯 **What is LINQ?**

**LINQ (Language Integrated Query)** is a **magic wand** 🪄 in C# that allows you to **query, filter, sort, and manipulate data** in a very easy and clean way.

Imagine you have a **potato farm** 🥔🏡, and you want to:
- 🍂 **Find all the big potatoes.**
- 🔥 **Sort them by size.**
- 📦 **Pack only the best ones.**

Instead of manually checking each potato one by one, you use **LINQ** to **query and filter** the potatoes efficiently! 🚜✨

---

## 🧠 **Why Use LINQ?**

Without LINQ:
- You would have to **loop through data** manually.
- You need to write a lot of **if-else** conditions.
- It's **tedious** and makes the code look **messy**.

With LINQ:
- You can **filter, sort, and manipulate** data in just a few lines.
- It's **clean, fast, and easy to read**.

---

## 🥔 **How LINQ Works?**

LINQ works by applying **queries** on different types of **collections**, like:
- 🗂️ **Arrays**
- 📚 **Lists**
- 📖 **Dictionaries**
- 🗃️ **Databases**
- 📊 **XML, JSON, and more**

---

## 📚 **Basic LINQ Syntax**

```csharp
var result = from item in collection
             where condition
             select item;
```

✅ **Explanation:**
- `from item in collection` – Take each `item` from the `collection`.
- `where condition` – Apply a **filter** or **condition**.
- `select item` – Select the item(s) that match the condition.

---

## 🥔 **Setting Up Potatoes with LINQ**

Let’s set up our **potato farm** first!

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class Program
{
    static void Main()
    {
        List<string> potatoes = new List<string>
        {
            "Golden Potato",
            "Purple Potato",
            "Small Potato",
            "Big Potato",
            "Sweet Potato"
        };

        // Let's start querying! 🚜
    }
}
```

---

## 🥔 **1. Basic LINQ Query: Filtering Data**

### 🎯 **Goal:** Find all potatoes with “Potato” in the name.

```csharp
var result = from p in potatoes
             where p.Contains("Potato")
             select p;

Console.WriteLine("🥔 All Potatoes:");
foreach (var item in result)
{
    Console.WriteLine(item);
}
```

✅ **Explanation:**
- `from p in potatoes` – Take each `p` from the `potatoes` list.
- `where p.Contains("Potato")` – Check if the name contains the word **"Potato"**.
- `select p` – Select those matching items.

---

### 🎁 **Output:**

```
🥔 All Potatoes:
Golden Potato
Purple Potato
Small Potato
Big Potato
Sweet Potato
```

---

## 🥔 **2. Using LINQ to Filter Data**

### 🎯 **Goal:** Find only the **"Golden"** and **"Big"** potatoes.

```csharp
var result = from p in potatoes
             where p.Contains("Golden") || p.Contains("Big")
             select p;

Console.WriteLine("🏆 Best Potatoes:");
foreach (var item in result)
{
    Console.WriteLine(item);
}
```

✅ **Explanation:**
- `where p.Contains("Golden") || p.Contains("Big")` – Check if the name contains either **"Golden"** or **"Big"**.

---

### 🎁 **Output:**

```
🏆 Best Potatoes:
Golden Potato
Big Potato
```

---

## 🥔 **3. Sorting with LINQ**

### 🎯 **Goal:** Sort the potatoes in alphabetical order.

```csharp
var sortedPotatoes = from p in potatoes
                     orderby p ascending
                     select p;

Console.WriteLine("🔢 Sorted Potatoes:");
foreach (var item in sortedPotatoes)
{
    Console.WriteLine(item);
}
```

✅ **Explanation:**
- `orderby p ascending` – Sorts the list in **ascending** (A-Z) order.

---

### 🎁 **Output:**

```
🔢 Sorted Potatoes:
Big Potato
Golden Potato
Purple Potato
Small Potato
Sweet Potato
```

---

## 🥔 **4. Using LINQ with Lambda Expressions**

You can also use **lambda expressions** to make LINQ queries shorter and cleaner.

```csharp
var sweetPotatoes = potatoes.Where(p => p.Contains("Sweet"));

Console.WriteLine("🍠 Sweet Potatoes:");
foreach (var item in sweetPotatoes)
{
    Console.WriteLine(item);
}
```

✅ **Explanation:**
- `potatoes.Where(p => p.Contains("Sweet"))` – Lambda version of filtering with **Where**.

---

### 🎁 **Output:**

```
🍠 Sweet Potatoes:
Sweet Potato
```

---

## 🥔 **5. Selecting Specific Parts with LINQ**

Sometimes you don’t want the whole potato, just the **name** or **size**.

```csharp
var shortNames = from p in potatoes
                 where p.Length < 12
                 select p;

Console.WriteLine("✨ Short Named Potatoes:");
foreach (var item in shortNames)
{
    Console.WriteLine(item);
}
```

✅ **Explanation:**
- `p.Length < 12` – Only selects potato names with fewer than 12 characters.

---

### 🎁 **Output:**

```
✨ Short Named Potatoes:
Big Potato
Small Potato
```

---

## 🥔 **6. LINQ with Numeric Data**

You can also use LINQ with **numbers** to filter and process data.

```csharp
int[] potatoWeights = { 100, 200, 300, 400, 500 };

var heavyPotatoes = from w in potatoWeights
                    where w > 250
                    select w;

Console.WriteLine("⚖️ Heavy Potatoes:");
foreach (var weight in heavyPotatoes)
{
    Console.WriteLine(weight + " grams");
}
```

✅ **Explanation:**
- `where w > 250` – Select only potatoes heavier than **250 grams**.

---

### 🎁 **Output:**

```
⚖️ Heavy Potatoes:
300 grams
400 grams
500 grams
```

---

## 🥔 **7. Grouping Data with LINQ**

Imagine you have **different types of potatoes** and want to group them based on size.

```csharp
var groupedPotatoes = from p in potatoes
                      group p by p.Length into potatoGroup
                      select potatoGroup;

Console.WriteLine("📚 Grouped Potatoes by Name Length:");
foreach (var group in groupedPotatoes)
{
    Console.WriteLine($"Group {group.Key} characters long:");
    foreach (var item in group)
    {
        Console.WriteLine("🥔 " + item);
    }
}
```

✅ **Explanation:**
- `group p by p.Length` – Groups potatoes based on name length.
- `potatoGroup.Key` – Represents the **length** of the names.

---

### 🎁 **Output:**

```
📚 Grouped Potatoes by Name Length:
Group 12 characters long:
🥔 Small Potato
🥔 Big Potato
Group 13 characters long:
🥔 Golden Potato
🥔 Purple Potato
Group 14 characters long:
🥔 Sweet Potato
```

---

## 🥔 **8. Using LINQ to Find Maximum and Minimum Values**

You can easily find the **largest and smallest potato weights** with LINQ.

```csharp
int[] potatoWeights = { 100, 200, 300, 400, 500 };

int maxWeight = potatoWeights.Max();
int minWeight = potatoWeights.Min();

Console.WriteLine($"🏆 Heaviest Potato: {maxWeight} grams");
Console.WriteLine($"🥉 Lightest Potato: {minWeight} grams");
```

✅ **Explanation:**
- `Max()` – Finds the **largest** number.
- `Min()` – Finds the **smallest** number.

---

### 🎁 **Output:**

```
🏆 Heaviest Potato: 500 grams
🥉 Lightest Potato: 100 grams
```

---

## 🎯 **Advanced LINQ Operations**

You can also perform:
- **Join** – Combine data from multiple sources.
- **Aggregate** – Apply aggregate functions like `Sum()`, `Count()`, and `Average()`.
- **Distinct** – Remove duplicates.

---

## 🥔 **Summary of LINQ in C#**

| 🌟 **Feature**       | 📝 **Description**                           |
|---------------------|----------------------------------------------|
| 📚 **Query Data**    | Easily filter and sort data using LINQ.      |
| 🔢 **Sorting**        | Order results ascending or descending.      |
| 🎮 **Lambda Expressions** | Shorter version of LINQ queries.      |
| 🏷️ **Group Data**    | Group data by certain conditions.            |
| ⚖️ **Aggregate Data** | Calculate sum, count, or average of data.  |
| 🧠 **Select Data**    | Choose specific parts from the data.        |

