# 🧩 Set Implementation in C# (Generic)

This project contains a custom implementation of a **Set** data structure built from scratch using **C#**.

Unlike built-in collections, this Set is implemented using a custom **Doubly Linked List**, focusing on understanding core data structure concepts such as **uniqueness, equality comparison, and generic programming**.

---

## 📚 Features

* ✔ Generic implementation (`<T>`)
* ✔ No duplicate elements allowed
* ✔ Custom equality handling with `IEqualityComparer<T>`
* ✔ Capacity control
* ✔ Built from scratch (no built-in collections)

---

## 🧠 Key Concepts

* Set (unique elements only)
* Generics in C#
* Equality comparison (`EqualityComparer<T>`)
* Encapsulation
* Algorithm complexity

---

## ⚙️ How It Works

The Set uses a **Doubly Linked List** internally.

Before adding an element, the structure checks if it already exists:

* If it exists → it will NOT be added
* If it does not exist → it will be added

---

## 💻 Usage Example

```csharp
var set = new NewSet<int>();

set.Add(1); // true
set.Add(2); // true
set.Add(1); // false (duplicate)

Console.WriteLine(set.Count); // 2
Console.WriteLine(set.Contains(2)); // true

set.Remove(2);

Console.WriteLine(set.Contains(2)); // false
```

---

## 📊 Time Complexity

| Operation | Complexity |
| --------- | ---------- |
| Add       | O(n)       |
| Remove    | O(n)       |
| Contains  | O(n)       |

> ⚠️ Note: This implementation uses a linked list, so operations are linear.

---

## 🧪 Unit Tests

This project includes unit tests built with **NUnit**, covering:

* Element insertion
* Duplicate prevention
* Element removal
* Exception handling
* Generic type support

---

## 📁 Project Structure

```
Set/
│
├── src/
│   ├── DoublyLinkedList.cs
│   └── NewSet.cs
│
├── tests/
│   └── NewSetTests.cs
│
└── README.md
```

---

## 🎯 Purpose

This project was created to:

* Understand how a Set works internally
* Practice implementing data structures from scratch
* Improve knowledge of generics and equality comparison
* Build a strong foundation for more advanced structures like HashSet

---

## 🚀 Future Improvements

* Implement a **HashSet (O(1)) version**
* Add set operations:

  * Union
  * Intersection
  * Difference
* Improve performance using hashing

---

## 👨‍💻 Author

**Thiago Santiago Rodrigues**
Aspiring Full Stack Developer 🚀

---

## ⭐ If you like this project

Give it a star and feel free to explore or contribute!


