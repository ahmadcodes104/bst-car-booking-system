# 🚗 BST Car Booking System

A console-based car rental booking system in **Java**, built on **custom Binary Search Trees** written from scratch, with no Java collections used for storage.

Both trees (cars and customers) are implemented **twice**: once **array-based** and once **linked-node**. The user can switch between them at runtime, so the same operations can be compared directly on both implementations.

*Semester group project (Data Structures & Algorithms, Barani Institute of IT), built with [Abdullah Bin Kamran](https://github.com/abdullahbinkamran).*

---

## ✨ Features

**🚙 Car management** (BST keyed by car model)
- Add cars with registration number, model, name and cost per km
- Search by model, or by model and registration number together
- Count how many cars exist for a given model
- Delete cars by model
- Display all cars in sorted order (in-order traversal)

**👤 Customer management** (BST keyed by CNIC)
- Register customers with name, age, phone, CNIC, province and gender
- Search customers by CNIC or by name
- Delete customers by CNIC
- Display all customers in sorted order (in-order traversal)

**🔀 Switchable implementations**
- Choose between the **array-based** and **linked-node** BST at runtime
- A single `TreeSelector` class sends every operation to the selected implementation, so the rest of the program doesn't need to know which one is active

---

## 🧠 Data Structures

| | Array-based BST | Linked-node BST |
|---|---|---|
| **Storage** | Fixed array: children of index `i` are at `2i+1` and `2i+2` | Nodes connected by `left` and `right` references |
| **Memory** | Can waste space when the tree is unbalanced | Uses memory only for nodes that exist |
| **Size limit** | Limited by array capacity | Grows dynamically |
| **Access** | Child and parent found by index arithmetic | Child found by following pointers |

Implementing both makes the trade-offs concrete. A skewed tree, such as one built from cars inserted in increasing model order, quickly runs out of array space, while the linked version handles it without problems.

---

## 🏗️ Project Structure

```
src/
├── module-info.java
└── Binary Search Tree Implementation/
    └── semesterfinalproj/
        ├── Main.java               # Entry point
        ├── BookingSystem.java      # Console menu and user interaction
        ├── TreeSelector.java       # Switches between the array and linked implementations
        ├── CarNode.java            # Car record
        ├── CustomerNode.java       # Customer record
        ├── ArrayCarBST.java        # Array-based BST for cars
        ├── LinkedCarBST.java       # Linked-node BST for cars
        ├── ArrayCustomerBST.java   # Array-based BST for customers
        └── LinkedCustomerBST.java  # Linked-node BST for customers
```

---

## 🚀 How to Run

**Requirements:** Java 9 or higher (the project uses a `module-info.java`)

**Option 1: IDE**
- **Eclipse:** File → Import → *Existing Projects into Workspace*, then select this folder
- **VS Code:** open the folder with the *Extension Pack for Java* installed, then run `Main.java`

**Option 2: Command line**
```bash
git clone https://github.com/ahmadcodes104/bst-car-booking-system.git
cd bst-car-booking-system
javac -d out "src/Binary Search Tree Implementation/semesterfinalproj/"*.java
java -cp out semesterfinalproj.Main
```

---

## 🛠️ Concepts Demonstrated

- Binary Search Tree insertion, search, deletion (including nodes with two children) and in-order traversal
- Array representation of binary trees
- Pointer-based linked structures
- Comparing two implementations of the same abstract data type
- Separating the data structures from the user interface

---

## 👤 Author

**Ahmad Mustafa Kiani**, BS Artificial Intelligence, Barani Institute of IT
[LinkedIn](https://www.linkedin.com/in/ahmad-mustafa-kiani-5787b9436) · [GitHub](https://github.com/ahmadcodes104)
