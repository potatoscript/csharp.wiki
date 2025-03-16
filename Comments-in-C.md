# 💬 **Comments in C#** 💬

### 🧑‍💻 **What Are Comments?** 🧑‍💻

In **programming**, we use **comments** to write notes or explanations in the code. Think of them like **post-it notes** you stick on important parts of your homework or projects to remind yourself of something. These notes do **not** affect how the program works. They’re just there to help **you** (and other programmers) understand what the code does.

You can write comments anywhere in your code, and they will be **ignored** when the program runs. It’s like writing on paper but not showing it to the teacher. ✏️📝

---

### 📋 **Why Do We Need Comments?** 📋

Comments help programmers:
1. **Understand** the code.
2. **Remember** what they were thinking while writing it.
3. **Explain** the code to others.
4. **Troubleshoot** and **debug** if things go wrong.

Imagine you're building a LEGO castle and you leave comments like “This part is for the tower” to help you remember what each piece does when you come back to it later. 🏰

---

### 🏷️ **Types of Comments in C#** 🏷️

There are **two types of comments** you’ll use in C#:

1. **Single-line comments** 📝
2. **Multi-line comments** 📄

---

### 🖊️ **Single-line Comments** 🖊️

Single-line comments are used to explain one specific line of code. You can write a single comment at the end of a line of code or on its own line.

To create a **single-line comment**, you use two forward slashes `//` at the start of the comment.

#### 🧑‍💻 **Example:**

```csharp
// This is a single-line comment. It helps explain the code below.
int age = 10;  // This is where we store Cody's age.
```

- **What’s Happening?**
  - The comment starts with `//`.
  - **"This is a single-line comment. It helps explain the code below."** is ignored by the program but helps the programmer understand that the code below stores Cody’s age.
  - The program will **not** print this comment, only the code after it.

#### 🧑‍💻 **Code Example with Comments:**

```csharp
using System;

class Program
{
    static void Main()
    {
        // Cody's age
        int age = 10;  // Stores Cody's age
        Console.WriteLine("Cody's age is: " + age); // Displays Cody's age on screen
    }
}
```

**Explanation:**
- The comment **"Stores Cody's age"** is a reminder that the variable `age` is used to keep track of Cody’s age.
- The comment **"Displays Cody's age on screen"** explains what the next line of code does.

---

### 🖊️ **Multi-line Comments** 🖊️

If you want to explain a longer part of your code or make multiple notes, you can use multi-line comments. These comments are written over several lines.

To create a **multi-line comment**, you start with `/*` and end with `*/`.

#### 🧑‍💻 **Example:**

```csharp
/* 
   This is a multi-line comment.
   It can be used when you need to explain 
   a larger piece of code or write detailed notes.
*/
int age = 10;
```

**Explanation:**
- The text between `/*` and `*/` is treated as a comment.
- You can have as many lines as you want between the `/*` and `*/`.

#### 🧑‍💻 **Code Example with Multi-line Comment:**

```csharp
using System;

class Program
{
    static void Main()
    {
        /* 
            This program is about Cody.
            We're storing Cody's age and displaying it.
            The age is stored in the variable called 'age'.
            After that, we display Cody's age on the screen.
        */
        int age = 10;  // Cody's age
        Console.WriteLine("Cody's age is: " + age); // Outputs the age
    }
}
```

**Explanation:**
- The **multi-line comment** explains what the whole program does, including storing Cody’s age and printing it.

---

### 🧑‍💻 **Best Practices for Using Comments** 🧑‍💻

While comments are helpful, there are some things you should remember to make sure your comments are useful:

1. **Keep comments simple** 📝:
   - Don’t write too much. Just explain what the code is doing in a **simple** way.
2. **Don’t state the obvious** 🧐:
   - If the code is very clear, don’t add unnecessary comments. For example:
     ```csharp
     int age = 10;  // This stores Cody's age.
     ```
     This comment is **not needed** because it’s clear from the code that the variable **age** is storing a number.
3. **Use comments to explain why** 🏆:
   - Instead of just explaining what the code does, try to explain **why** it does it. For example:
     ```csharp
     // We are using 10 because Cody is 10 years old.
     int age = 10;
     ```

---

### ✨ **Let’s Add Some Comments to Code!** ✨

Here’s a little story to practice writing comments. Let's say you're creating a program about a **dog** named Max. Max has a name, an age, and a favorite toy. You will write comments to explain what each part of the program does.

```csharp
using System;

class Program
{
    static void Main()
    {
        // Max is a dog. Let's store some information about Max.

        string dogName = "Max";  // Max's name
        int dogAge = 5;  // Max is 5 years old
        string favoriteToy = "Ball";  // Max's favorite toy is a ball

        // Display Max's information
        Console.WriteLine("Dog's Name: " + dogName);
        Console.WriteLine("Dog's Age: " + dogAge + " years old");
        Console.WriteLine("Dog's Favorite Toy: " + favoriteToy);
    }
}
```

- **Single-line comments** are used to explain each line of code clearly.
- The **multi-line comment** would help explain the general idea of what the program does, like explaining that it stores information about the dog Max.

