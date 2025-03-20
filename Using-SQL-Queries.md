# 🥔 **Using SQL Queries in C#** 🥔

---

## 🎯 **What Are SQL Queries?**

**SQL (Structured Query Language)** is like a **magic language** used to talk to databases. Imagine you’re running a **potato farm** 🥔🏡, and you need to **ask** the warehouse manager questions like:

- **How many potatoes are there?**  
- **Add a new type of potato to the list.**  
- **Change the price of golden potatoes.**  
- **Remove the rotten potatoes.**  

SQL helps us do all that by giving us **special commands** to manage and manipulate data in the database.

---

## 🍴 **Types of SQL Queries**

There are **4 main types of SQL queries** that work just like kitchen tools in your potato warehouse:

| 🍴 **Type**        | 📝 **Description**                  | 🌟 **Example**                 |
|-------------------|-------------------------------------|-------------------------------|
| 🥔 **SELECT**       | Retrieve data from a table          | Show all potatoes             |
| 🥔 **INSERT**       | Add new data to a table             | Add a new potato variety      |
| 🥔 **UPDATE**       | Modify existing data                | Change the price of potatoes  |
| 🥔 **DELETE**       | Remove data from a table            | Remove expired potatoes       |

---

## 📡 **How SQL Works with C#?**

When you write a **C# program** that interacts with a database, you use **SQL commands** to talk to the database. These commands tell the database **what to do** with the data.

Here’s how the magic happens:

1. 🥔 **Connect to the database** using a `connection string`.  
2. 🥔 **Write SQL queries** to get or change the data.  
3. 🥔 **Execute** the SQL commands using C#.  
4. 🥔 **Process the results** if you’re reading data.  

---

## 🥔 **Step 1: Connecting to the Database**

Before you can send SQL queries, you need to **connect to the database**. We’ll use `SqlConnection` in C#.

---

### 🧠 **Example:**

```csharp
using System;
using System.Data.SqlClient;  // Import SQL namespace

class Program
{
    static void Main()
    {
        // Connection string to connect to the database
        string connectionString = @"Server=localhost;Database=PotatoDB;User Id=sa;Password=potato123;";

        // Create a connection to the database
        using (SqlConnection connection = new SqlConnection(connectionString))
        {
            try
            {
                // Open the connection
                connection.Open();
                Console.WriteLine("✅ Connected to the PotatoDB database!");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"⚠️ Error: {ex.Message}");
            }
        }
    }
}
```

---

### 🎁 **Output:**

```
✅ Connected to the PotatoDB database!
```

---

## 🥔 **Step 2: Writing SQL Queries**

Once connected, you can write SQL queries to **perform CRUD operations**. Each query performs a **specific task** in the database.

---

# 📚 **1. SELECT – Retrieving Data**

The **`SELECT`** statement helps you **read data** from the database. It’s like asking the warehouse, “Show me all the potatoes!”

---

### 🧠 **Example:**

```csharp
string query = "SELECT Name, Type, PricePerKg FROM Potatoes";
```

✅ **Explanation:**
- `SELECT Name, Type, PricePerKg` – Selects columns to display.
- `FROM Potatoes` – Specifies which table to get data from.

---

### 🥔 **C# Code:**

```csharp
using System;
using System.Data.SqlClient;

class Program
{
    static void Main()
    {
        string connectionString = @"Server=localhost;Database=PotatoDB;User Id=sa;Password=potato123;";

        using (SqlConnection connection = new SqlConnection(connectionString))
        {
            try
            {
                connection.Open();
                Console.WriteLine("✅ Connected to the database!");

                string query = "SELECT Name, Type, PricePerKg FROM Potatoes";

                // Create and execute the SQL command
                SqlCommand command = new SqlCommand(query, connection);

                // Read the data using SqlDataReader
                using (SqlDataReader reader = command.ExecuteReader())
                {
                    while (reader.Read())
                    {
                        Console.WriteLine($"🥔 Name: {reader["Name"]}, Type: {reader["Type"]}, Price: {reader["PricePerKg"]} per kg");
                    }
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine($"⚠️ Error: {ex.Message}");
            }
        }
    }
}
```

---

### 🎁 **Output:**

```
✅ Connected to the database!
🥔 Name: Golden Potato, Type: Yukon Gold, Price: 3.5 per kg
🥔 Name: Sweet Potato, Type: Beauregard, Price: 2.0 per kg
```

---

# 🥔 **2. INSERT – Adding New Data**

The **`INSERT`** statement adds **new potatoes** to the database. It’s like saying, “Add a new potato to my inventory!”

---

### 🧠 **Example:**

```csharp
string query = "INSERT INTO Potatoes (Name, Type, PricePerKg) VALUES (@Name, @Type, @Price)";
```

✅ **Explanation:**
- `INSERT INTO Potatoes` – Add data to the `Potatoes` table.
- `VALUES` – Insert specific values into the columns.

---

### 🥔 **C# Code:**

```csharp
string query = "INSERT INTO Potatoes (Name, Type, PricePerKg) VALUES (@Name, @Type, @Price)";

SqlCommand command = new SqlCommand(query, connection);
command.Parameters.AddWithValue("@Name", "Purple Potato");
command.Parameters.AddWithValue("@Type", "Vitelotte");
command.Parameters.AddWithValue("@Price", 4.5);

int rowsAffected = command.ExecuteNonQuery();
Console.WriteLine($"✅ {rowsAffected} row(s) added successfully!");
```

---

### 🎁 **Output:**

```
✅ 1 row(s) added successfully!
```

---

# 🥔 **3. UPDATE – Modifying Existing Data**

The **`UPDATE`** statement changes data in the database. It’s like saying, “Update the price of Golden Potatoes.”

---

### 🧠 **Example:**

```csharp
string query = "UPDATE Potatoes SET PricePerKg = @Price WHERE Name = @Name";
```

✅ **Explanation:**
- `UPDATE Potatoes` – Modify data in the `Potatoes` table.
- `SET` – Change the value of a column.

---

### 🥔 **C# Code:**

```csharp
string query = "UPDATE Potatoes SET PricePerKg = @Price WHERE Name = @Name";

SqlCommand command = new SqlCommand(query, connection);
command.Parameters.AddWithValue("@Price", 5.0);
command.Parameters.AddWithValue("@Name", "Golden Potato");

int rowsAffected = command.ExecuteNonQuery();
Console.WriteLine($"✅ {rowsAffected} row(s) updated successfully!");
```

---

### 🎁 **Output:**

```
✅ 1 row(s) updated successfully!
```

---

# ❌ **4. DELETE – Removing Data**

The **`DELETE`** statement removes data from the database. It’s like saying, “Remove rotten potatoes.”

---

### 🧠 **Example:**

```csharp
string query = "DELETE FROM Potatoes WHERE Name = @Name";
```

✅ **Explanation:**
- `DELETE FROM Potatoes` – Remove data from the `Potatoes` table.
- `WHERE` – Specify which data to delete.

---

### 🥔 **C# Code:**

```csharp
string query = "DELETE FROM Potatoes WHERE Name = @Name";

SqlCommand command = new SqlCommand(query, connection);
command.Parameters.AddWithValue("@Name", "Purple Potato");

int rowsAffected = command.ExecuteNonQuery();
Console.WriteLine($"✅ {rowsAffected} row(s) deleted successfully!");
```

---

### 🎁 **Output:**

```
✅ 1 row(s) deleted successfully!
```

---

## 🎉 **Summary of SQL Queries in C#**

| 🍴 **SQL Command** | 📝 **Purpose**                 | 🌟 **Example**                    |
|-------------------|------------------------------|---------------------------------|
| 🥔 `SELECT`        | Retrieve data                 | Show all potatoes               |
| 🥔 `INSERT`        | Add new data                  | Add a new type of potato        |
| 🥔 `UPDATE`        | Modify existing data          | Update potato prices            |
| 🥔 `DELETE`        | Remove data                   | Remove a specific potato        |

