# 🥔 **Encapsulation in C#** 🥔

### 🥔 **What is Encapsulation?** 🥔

**Encapsulation** is one of the key principles of **Object-Oriented Programming (OOP)**. It refers to the bundling of data (variables) and methods (functions) that operate on the data into a single unit, or class. 

In simpler terms, **encapsulation** is like putting your toys inside a box with a lid. You can play with the toys (the data) by opening the lid and using the toys. But you don't have to open the box every time to see or change the toys. The toys are hidden inside, and you interact with them only through the box’s (class's) controlled interface (methods).

### 🥔 **Why is Encapsulation Important?** 🥔

- **Data Protection**: Encapsulation helps protect the data from unwanted changes. The data inside a class is hidden (private) and can only be accessed or modified in a controlled way through methods (getters and setters).
- **Code Organization**: It helps in keeping the code neat and organized by grouping related data and behaviors together.
- **Security**: Encapsulation allows you to control how data is accessed or modified, ensuring that no unwanted changes happen.

### 🥔 **How Does Encapsulation Work?** 🥔

In C#, you achieve encapsulation by using **access modifiers** like `public`, `private`, and `protected`. These control how the data inside a class can be accessed from outside the class.

- **Private**: Data can only be accessed within the same class.
- **Public**: Data can be accessed from anywhere in the program.
- **Protected**: Data can be accessed within the class and its derived classes.

### 🥔 **Example of Encapsulation** 🥔

Let’s say we have a class `BankAccount` that stores the balance of an account. We want to make sure no one can directly change the balance; they should only be able to do it through certain methods.

```csharp
public class BankAccount
{
    // Private field - balance can only be accessed inside this class
    private double balance;

    // Public method to deposit money into the account
    public void Deposit(double amount)
    {
        if (amount > 0)
        {
            balance += amount;
        }
    }

    // Public method to withdraw money from the account
    public void Withdraw(double amount)
    {
        if (amount > 0 && amount <= balance)
        {
            balance -= amount;
        }
    }

    // Public method to get the current balance
    public double GetBalance()
    {
        return balance;
    }
}
```

### 🥔 **Explanation of the Example** 🥔

- The `balance` variable is marked as **private**, so it can't be accessed directly from outside the class.
- The `Deposit()` and `Withdraw()` methods are **public**, allowing users to deposit or withdraw money, but only in a controlled manner.
- The `GetBalance()` method is **public** and allows users to check the current balance without being able to modify it directly.

---

### 🥔 **Using Encapsulation** 🥔

Now, let’s create a `BankAccount` object and interact with it using encapsulation.

```csharp
class Program
{
    static void Main()
    {
        // Create a new BankAccount object
        BankAccount myAccount = new BankAccount();

        // Deposit money into the account
        myAccount.Deposit(1000);

        // Withdraw money from the account
        myAccount.Withdraw(500);

        // Print the current balance
        Console.WriteLine("Current Balance: " + myAccount.GetBalance()); // Output: 500
    }
}
```

### 🥔 **Explanation of the Example** 🥔

- We created a `BankAccount` object called `myAccount`.
- We deposited `1000` into the account and withdrew `500`.
- Finally, we printed the balance using the `GetBalance()` method, which shows the updated balance.

### 🥔 **What Happens If We Try to Access `balance` Directly?** 🥔

If we try to access or change the `balance` directly, we will get an error because the `balance` field is private:

```csharp
// This will cause an error because balance is private
myAccount.balance = 1000; // Error: 'BankAccount' does not contain a definition for 'balance'
```

This is a good thing! It prevents the balance from being changed inappropriately or from unexpected places in the program.

---

### 🥔 **Getters and Setters** 🥔

In C#, instead of directly accessing private variables, we use **getter** and **setter** methods to get and set values. These methods give us more control over how the data is accessed or modified.

Here’s an example where we use a getter and setter to control access to the `balance` variable:

```csharp
public class BankAccount
{
    // Private field
    private double balance;

    // Public property to access the balance
    public double Balance
    {
        get { return balance; } // Getter to return the balance
        set { if (value >= 0) balance = value; } // Setter to set the balance (only if it's >= 0)
    }
}
```

### 🥔 **Using Getters and Setters** 🥔

```csharp
class Program
{
    static void Main()
    {
        // Create a new BankAccount object
        BankAccount myAccount = new BankAccount();

        // Set the balance using the setter
        myAccount.Balance = 1000;

        // Get the balance using the getter
        Console.WriteLine("Current Balance: " + myAccount.Balance); // Output: 1000
    }
}
```

### 🥔 **Explanation of Getters and Setters** 🥔

- The `Balance` property is used to access and set the `balance` field.
- The `get` keyword allows us to retrieve the balance.
- The `set` keyword allows us to change the balance, but only if the new balance is non-negative.

---

### 🥔 **Summary of Encapsulation** 🥔

- **Encapsulation** allows us to bundle data and methods together, and protect the data from unwanted changes.
- We use **access modifiers** like `private` to hide data and `public` to allow controlled access through methods or properties.
- **Getters** and **setters** provide a way to access and modify private data safely.
- Encapsulation helps keep code organized and protects data integrity.

### 🥔 **When to Use Encapsulation?** 🥔

- When you need to protect sensitive data from being directly accessed or modified.
- When you want to control how data is accessed and changed through methods or properties.
- When you want to keep your code organized by grouping related data and behaviors together.

